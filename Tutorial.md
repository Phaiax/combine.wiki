
## Code Structure

For this quickstart tutorial, I assume that your input is `&str` and that you want extended error information. `combine` is much more flexible regarding its data source and error handling. See the chapter "Inner Machinery" for all the options.

Let's start by structuring your parsing code correctly from the beginning.
The above example works, but only because we do not use any of our parsers twice. It is idiomatic to put the main parser into it's own function and to add a wrapper function `decode()` for organizational stuff like transforming the error type.

This code does the same parsing as the code in listing A-1 from the first chapter. Errors are returned as String. The only real difference is, that I wrapped the input in State::new(). Through some magic, this adds line and column information to the parser errors.

```rust
# use combine::parser::range::{range, take_while1};
# use combine::parser::repeat::{sep_by};
# use combine::parser::Parser;
# use combine::stream::{RangeStream, state::State};
# use combine::error::ParseError;
# 
// Copy the fn header as is, only change ------------╮
//                                                   v
fn tools<'a, I>() -> impl Parser<Input = I, Output = Vec<&'a str>>
    where I: RangeStream<Item = char, Range=&'a str>,
          I::Error: ParseError<I::Item, I::Range, I::Position>,
{
    let tool = take_while1(|c : char| c.is_alphabetic());
    sep_by(tool, range(", "))
}

fn decode(input : &str) -> Result<Vec<&str>, String> {
    match tools().easy_parse(State::new(input)) {
        Ok((output, _remaining_input)) => Ok(output),
        Err(err) => Err(format!("{} in `{}`", err, input)),
    }
}

let input = "Hammer, Saw, Drill";
let output = decode(input).unwrap();
```
*Listing T-1 - 'Hello combine' example, extended*

Any parser that we want to use more than once must be defined in the form `fn xyz() -> impl Parser`, like `tools` in the above example. To use such a parser, you must call the function instead of using it like a variable: `tools()` in listing 1-2 vs `tools` in listing 1-1.

Whenever you create new `fn` parsers, just copy the whole `fn` header from this example, including the `where` clause. Change the function name and adapt the `Output` type. The `I::Error` line is noisy, but unfortunately necessary due to rust-lang/rust#24159. If that is too noisy for you, see chapter TODO.

## Parsing

Parsing starts at the beginning of the input. The parser then goes forward character by character, after every step deciding what to do next. It can go back a few steps and try something else if it hit a dead end in its logic. It can decide its decoding path on data it has seen previously.

Each parser returns some output which is assembled from the processed characters and/or the output of nested parsers. A parser can alternatively return an error condition if the input did not match its expectations.

For all primitive parsers like `digit()` applies: If a parser read and processed some bytes from the input stream, the bytes are consumed and subsequent parsers start where the previous one finished. There are special combinators which brake this rule.

## Understanding the Output type

To write parsers effectively, you must understand what happens with the `Output` type.

At the end, there is only a single output type/variable. This type/variable must contain all the information you wanted to extract.

During the parsing process, new outputs arise, some outputs are `map()`ped to different types, some are merged and some are dropped. Fortunately, there is an expressive toolset to manage this. 

Let's first look at a parser that has no nested parsers: `parser::char::digit()`. This parser has the output type `char` and consumes one character of the input stream. The output variable will be the consumed character. It errors if the consumed character is no digit (0-9).

The most basic combination of parsers is chaining. This can be done by putting them in a tuples. The output of that tuple parser is also a tuple.

```rust
let two_digits = (digit(), digit()); // Output = (char, char)
```

This adds up very quickly. Fortunately, we have several options:
 - Drop (unneeded) parts of the output type by mapping or processing it:
    `let first_digit = (digit(), digit()).map(|(digit1, _digit2)| digit1);`
    Note: There are often more expressive helpers like `skip` or `with`:
    `let first_digit = digit().skip(digit());`
 - Collect repeating elements into a `Vec` or similar.
 - Ignoring a compicated output type and instead taking a `&str` slice of what has been consumed: `let two_digits_str = recognize( (digit(), digit()) );`
 - Assemble your (complex) output type, for example `json::Value`.

But there is no exact strategy, it all depends on your parsing problem.

## Understand your parsing problem

Research your parsing problem. Make sure you really understand what you want to parse. If, for example you want to parse a JPEG header:
 - Is there an official specification?
 - Does the real world follow the specification? (often not 100%)
 - Search for other resources like blog posts, they may contain important clues. 
 - Gather examples from different sources, and include them in you tests to catch problems early on.

## Sketch your desired output

Sketch the type structure that the parser should ideally return. Decide if the parser output needs to be owned (`String`, ...) or if you want to exercise zero-copy so the output references parts of the input (`&str`, ...).

## Learn by example

That was a lot of information, but you have not yet any clue on how to write parsers yet? Let's go step by step by showing little examples and explain what common problem they solve.

All parsers and combinators live in the `parser` module. Some of them are reexported to the main module. In the following chapters, we assume `use combine::parser::*;`

### Parse constant characters/slices

Often, a format contains some constant parts. You need to check for their existence, but they don't matter for the parsers output.

Use `char::char('x')` for characters and `range::range("abcde")` for slices. The output type of these parsers is `char` and `&str` respectively. You learn how to ignore output in a few sections.

### Parse character classes, for example whitespace

Many human readable formats ignore whitespace (spaces, tabs, newlines). `char::space()` parses all whitespace characters according to the unicode White_Space category. Look into the `parser::char` module for more predefined character classes.

Use `item::satisfy` to define your own character classes. For example `item::satisfy(|c| c != '\n')` parses everything except a newline.

The output of each of these parsers is the character they have matched.

### Parse consecutive whitespace or words

But all those parsers just match a single letter. Sometimes we want to parse words or consecutive whitespace. This can be done by using the parser combinators from `parser::repeat`.

If you want to ignore the matched characters, you can use `repeat::skip_*` functions:
 - `skip_many(space())` - 0 or more whitespace characters
 - `skip_many1(space())` - 1 or more whitespace characters
 - `skip_count(4, space())` - exactly 1 whitespace character
 - `skip_count_min_max(1, 4, space())` - 1 to 4 whitespace characters
 - `skip_until(item::satisfy(|c| c != '\n'))` - everything until the end of line

Note: The `skip_*` combinators have the output type `()`, but they nonetheless consume from the input stream.

On the other hand, if you want to have the consumed slice as output, things are more complicated. If you spotted `repeat::many()` I must disappoint you. `many` should be used on a higher level, but it is not very performant for characters.

These are your alternatives, depending on how you can describe the characters to consume.

 - `range::recognize(repeat::skip_many1(char::letter()))` - Use this if you want to describe the range of interest as a combination of other parsers. Because the output of the inner parsers doesn't matter, you can use the `skip_*` combinators. `recognize` will then look at what has been consumed by its inner parser(s) and use that range/slice as its output.
 - `range::take_while1(|c| c.is_alphabetic())` - Here you can inspect characters using a closure. Similar to `item::satisfy()` (but inverse logic).
 - `range::take_until_range(">>>")` - Wait for a constant.
 - `repeat::many1(char::letter()).map(|m : String| m)` - Do not do this! `many` and `many1` collect into a collection (e.g. `String` or `Vec`). During processing, these collections may resize a few times. Also, borrowing from the input is not possible. (The `map` is used to give a type hint.)







- Match a word made of `letters()` and set the output to that word
    + `many1(letter())`



## The most important parsers and combinators


The `parser::char` module contains parsers that match single or multiple characters or character classes: `char('x')`, `spaces()`, `letter()`, `newline()` and more. (Use `range::range("abcde")` instead of `string("abcde")`, it is faster.)

The `parser::repeat` module contains combinators that collect the outputs of nested parsers into a collection: 
 - `many(p)` : Parses p as often as possible, at minimum 0 times
 - `many1(p)` : Parses p as often as possible, at minimum 1 times

The `parser:range` module is a 


