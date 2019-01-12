
# What is combine?

`combine` is a parser combinator library. Let's explain that in two steps.

A parser is a thing that turns some input (for example a `&str`) into some output (for example `(i32, Vec<i32>)`) by applying an algorithm.

"combinator" refers to a special way of defining the exakt algorithm for a parser. If you write a parser from scratch, you usually end up with a big state machine and lots of slice handling. In constrast, a parser combinator defines the final parser by combining small building blocks. This is how it looks like:

```rust
# use combine::parser::range::{range, take_while1};
# use combine::parser::repeat::{sep_by};
# use combine::parser::Parser;

let input = "Hammer, Saw, Drill";

// a chain of alphabetic characters
let tool = take_while1(|c : char| c.is_alphabetic());

// many `tool`s, seperated by ", "
let mut tools = sep_by(tool, range(", "));

let output : Vec<&str> = tools.easy_parse(input).unwrap().0;
// vec!["Hammer", "Saw", "Drill"]
```
*Listing 1-1 - 'Hello combine' example*

`take_while1`, `range` and `sep_by` are building blocks from the `combine` library. `tool` and `tools` are self-made building blocks. The latter is also the final parser.

Note: From now on, I will no longer use the term 'building block', but instead call them 'parsers'.

# Quick start

For this quickstart tutorial, I assume that your input is `&str` and that you want extended error information. `combine` is much more flexible regarding its data source and error handling. See the chapter "Inner Machinery" for all the options.

Let's start by structuring your parsing code correctly from the beginning.
The above example works, but only because we do not use any of our parsers twice. It is idiomatic to put the main parser into it's own function and to add a wrapper function `decode()` for organizational stuff like transforming the error type.

This code does the same parsing as the code above. Errors are returned as String. The only real difference is, that I wrapped the input in State::new(). Through some magic, this adds line and column information to the parser errors.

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
*Listing 1-2 - 'Hello combine' example, extended*

Any parser that we want to use more than once must be defined in the form `fn xyz() -> impl Parser`, like `tools` in the above example. To use such a parser, you must call the function instead of using it like a variable: `tools()` in listing 1-2 vs `tools` in listing 1-1.

Whenever you create new `fn` parsers, just copy the whole `fn` header from this example, including the `where` clause. Change the function name and adapt the `Output` type. The `I::Error` line is noisy, but unfortunately necessary due to rust-lang/rust#24159. If that is too noisy for you, see chapter TODO.

## Parsing

Parsing starts at the beginning of the input. The parser can then go forward character by character, in every step deciding what to do next. It can go back a few steps and try something else if it hit a dead end. It can decide its decoding path on data it has seen previously.

Each parser returns some output which is assembled from the processed characters and/or the output of nested parsers. A parser can alternatively return an error condition if the input did not match its expectations.

For all primitive parsers like `digit()` applies: If a parser read and processed some bytes from the input stream, the bytes are consumed and subsequent parsers start where the previous one finished. There are special combinators which brake this rule.

## Understanding the Output type

To write parsers effectively, you must understand what happens with the `Output` type.

At the end, there is only a single output type/variable. This type/variable must contain all the information you wanted to extract.

During the parsing process, new outputs arise, some outputs are `map()`ped to different types, some are merged and some are dropped. Fortunately, there is an expressive toolset to manage this. 

Let's first look at a parser that has no nested parsers: `parser::char::digit()`. This parser has the output type `char` and consumes one character of the input stream. The output variable will be the consumed character. It errors if the consumed character is no digit (0-9).

The most basic combination of parsers is chaining them. This can be done by putting them in a tuples. The output of that tuple parser is also a tuple.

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

## The most important parsers and combinators

All parsers and combinators live in the `parser` module. Some of them are reexported to the main module.

The `parser::char` module contains parsers that match single or multiple characters or character classes: `char('x')`, `spaces()`, `letter()`, `newline()` and more. (Use `range::range("abcde")` instead of `string("abcde")`, it is faster.)

The `parser::repeat` module contains combinators that collect the outputs of nested parsers into a collection: 
 - `many(p)` : Parses p as often as possible, at minimum 0 times
 - `many1(p)` : Parses p as often as possible, at minimum 1 times

The `parser:range` module is a 






From the rust code viewpoint, a parser is a type that implements the `Parser` trait.




# Inner machinery

Every parser in every language needs roughly these four things to work:
 - [The data to parse or a way to obtain that data](Input-Machinery)
 - [A definition of the format to parse](Parser-Trait)
 - A way of gathering and returning the information it has found
 - [A way to notify about Errors during parsing](Error-Handling)

It may also support one or more of these extra functionalities
 - Resume parsing / streaming of input data
 - Giving location information of input data tokens (e.g. line, column for text input)

`combine` tries to be as generic as possible in these things which results in quite a few trait bounds all over the place.

The following chapters describe the `combine` way of these things and why they are the way they are. This helps a lot understanding error messages and dealing with sticks and stones.


## Output

# Combine parsers

## Matching

## Combining

## Collecting
