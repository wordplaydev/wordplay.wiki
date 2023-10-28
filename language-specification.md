# Wordplay
_Amy J. Ko_

Hello! You must be here looking for the Wordplay programming language's specification. That means you're probably a programmer or computer scientist, or you prefer to read a more formal explanation of the programming language instead of going through the tutorial to learn. Welcome! I'll try to make this somewhat painless.

This guide will be a complete overview of Wordplay's syntax and semantics. I'll eschew formal semantics for now, unless someone wants to contribute them. That does mean that I've yet to prove the program's semantics sound. (Perhaps that's a contribution you'd like to make to?). And in general, consider this a work in progress, so if you find sections missing, it means I'm still working on them.

## Overview

Here are a few key concepts about Wordplay's language design:

* It's **purely functional**, which means there are no side effects and no mutable values. All expressions and all functions evaluate to values that are purely computation on inputs.
* It's **reactive** in that some values are _streams_ of values that change to external events, which cause data dependent expressions to reevaluate with the stream's new values. This is what allows for interactivity.
* It's **strongly typed** with optional static typing and type inference, but it's type system is relatively basic, with support for unions and some constant type assertions, but not much more.
* It's **single-threaded**, in that a program starts and finishes evaluating, and all changes to stream values cause serial reevaluation, though stream value changes can pool causing a single reevaluation.
* It's **lexically scoped**, of course. I'm not an anarchist.
* It's **object oriented** in that values contain functions and conversions, and when creator-defined, can also contain named values.
* It's **localized**. This means that bindings and text values can have an arbitrary number of language-tagged aliases. Text values are selected based on selected locales in the environment.

These will all be clearer with examples, so let's start with the basics.

## Lexical design

Wordplay's lexical grammar contains no keywords, in order to avoid privileging any particular natural language. Instead, it uses a set of single glyph Unicode symbols, each associated with a particular kind of value or expression (and sometimes two, since we support a markup notation within comments and markup values).

Some tokens are associated with values:

* `ø` none values and types
* `⊤` true and `⊥` false
* `[`, `]` list delimiters
* `{`, `}` set delimiters
* `⎡` table open, `⎦` table close
* Decimal Arabic numerals `/-?[0-9]+([.,][0-9]+)?%?/`
* Non-decimal Arabic numberals with a base `/-?([2-9]|1[0-6]);[0-9A-F]+([.,][0-9A-F]+)?%?/`
* Roman numerals `/(ⅠⅡⅢⅣⅤⅥⅦⅧⅨⅩⅪⅫⅬⅭⅮⅯ)+/`
* Japanese numerals `/-?[0-9]*[一二三四五六七八九十百千万]+(・[一二三四五六七八九分厘毛糸忽]+)?/`,
* (Any future numeral systems we support)
* `π` pi
* `∞` infinity
* `"`, `“`, `”`, `„`, `'`, `‘`, `’`, `‹`, `›`, `«`, `»`, `「`, `」`, `『`, `』` text delimiters used globally
* `\` markup text value delimiter

Some are associated with reactive values:

* `…`, `...` reaction
* `◆` initial evaluation predicate
* `∆` change predicate for stream values
* `←` previous value operator
* `_` placeholder expression

Some tokens are associated with names:

* `,` name separators
* `:` value binding symbol

Some are associated with localization:

* `/` language tag and italic delimiters (in markup)
* `-` locale declaration
* `🌎`, `🌍`, `🌏` locale predicate

Some are associated with declarations:

* `ƒ` function declaration
* `•` type declaration

Some are associated with particular types of expressions:

* `(`, `)` function evaluation
* `?`, `¿` branch conditional
* `→`, `->`, `=>` value conversion
* `.` property access on structures
* `⎡?` table select, `⎡+` table insert, `⎡-` table delete, `⎡:` table update

Some are operators:

* `+`, `-`, `×`, `·`, `÷`, `%`, `^` arithmetic operators
* `<`, `≤`, `=`, `≠`, `≥`, `>` inequalities
* `~`, `&`, `|` boolean operators
* U+2200-U+22FF math operators
* U+2A00–U+2AFF supplemental operators
* U+2190–U+21FF, U+27F0–U+27FF, U+2900–U+297F arrows

Some are associated with type declarations
* `#` number type
* `?` boolean type
* `|` logical OR, union type
* `\`…\``, `\`...\`` markup type
* `!` constant type assertion
* `⸨`, `⸩` type variable declaration

Some are associated with importing and exporting values from source:

* `↓` source import
* `↑` source export

Wordplay has a secondary notation for markup, entered with `\`\``, in which these tokens are valid:

* `<`, `>' link
* `/` italics delimiter
* `\\` code example delimiters
* `~` light font weight
* `_` underscore decoration
* `*` bold font weight
* `^` extra bold font weight
* `@` concept mentions and links

Every other possible sequence of Unicode glyphs is interpreted as a name, separated by space or one of the tokens above.

Space is not meaningful in tokenization. Spaces and newlines are the only two forms of space that are recognized as space; all other forms of Unicode spaces are interpreted as part of names. (Yeah, I know, maybe not a good idea).

## Basic Values

Okay! Now that we've got tokens out of the way, let's talk about values. Conceptually, all values are immutable, and each contain some number of built in functions from which to derive other values. All values contain some number of built in conversion functions as well, accessed with `→`. 

### None

None is declared with `ø`. It's only equal to itself. That's it! Here it is in a program, all by itself:

```
ø
```

Guess what that program evaluates to? Yep, `ø`.

But this program?

```
ø→''
```

You guessed it, `'ø'`.

### Booleans

Booleans are declared with `⊤` or `⊥`. The usual Boolean logic applies with operators such as `~` not, `&` and, and `|`. For example:

```
(⊤ & ⊥) | ~⊥ 
```

This evaluates to `⊤`.

### Numbers

Numbers are arbitrary precision decimals with optional units, where units are just products and quotients of names:

```
1
1m
1m/s
1m/s^2
17000kitties
```

Unit names have no inherent semantics, other than those specified by basic arithmetic, and the conversions built in. For example, this evaluates to `4m`, because the `s^2` cancel each other out:

```
2m/s^2 · 2s^2
```

But this is a type error, because the units aren't compatible:

```
2kitties + 12kitties/mi
```

The unit type system is not arbitrarily sophisticated: when mathematical operators go beyond the semantics of products, sums, and powers, units are dropped.

### Text

Text values, unlike in other programming languages, are not a single sequence of Unicode code points. Rather, they are unique in two ways:

* They are interpreted as a sequence of graphemes, using a grapheme segmentation algorithm. That means that emojis comprised of multiple Unicode code points are treated as a single symbol when indexing text.
* They can be language tagged, indicating what language and optional region they are written in 
* They can have multiple translations, allowing for one to be selected at runtime using the environment's list of preferred locales.

For example, these are all valid text values:

```
'hi'
'hi'/en
'hi'/en-US
'hi'/en-US'hola'/es-MX
'hi'/en-US'hola'/es-MX『こんにちは』/ja
```

If `en-US` were the preferred locale, they would all evaluate to `'hi'`. But in the latter case, if Spanish or Japanese were selected, they would evaluate to `'hola'` or `『こんにちは』`'

Two text values with different text delimiters are considered equivalent:

```
'hi' = 『hi』
```

Two text values with different language declarations, however, are not equivalent, even if they have the same graphemes:

```
'hi'/en = 『hi』/ja
```

It's possible to check whether an environment has a particular locale selected with the locale predicate:

```
🌎/en
```

This will return `⊤` if the locale is in the preferred list, and, `⊥` otherwise.

### Markup

The final basic value is markup, which behaves identically to text values aside from their delimiters, and the meaning of the delimiters internal to text:

```
`_hello_ /world/^!^`
```

This italices the word "world" and puts the exclamation point in extra bold. 

## Compound Values

Okay, those were the basic values. Now let's talk about the four built-in compound values (and how to get values out of them).

### List

Lists are sequences of values:

```
[]
[1]
[1 2 3]
[1 ø 'yo']
```

Lists can be constructed from other lists with `:` preceding a list value:

```
[:[1 2 3] :[4 5 6]]
```

This evaluates to `[1 2 3 4 5 6]`

Getting values out of lists is just a matter of indexing them. Lists are index from `1` to their length. So this list access produces `5`:

```
[1 2 3 4 5 6 7 8 9][5]
```

List indices wrap, so this is `1`

```
[1 2 3 4 5][6]
```

And this is also `1`:

```
[1 2 3 4 5][-5]
```

The only index that doesn't result in one of the list's values is 0; that evaluates to `ø`. (For convenience, however, this possibility isn't included in a list access's type, as it would require pervasive, and mostly unhelpful checking for `ø`).

### Set
### Set/Map Access


### Map


### Table
### Select
### Update
### Insert
### Delete


## Evaluations

### Unary Operator
### Binary Operators
### Evaluate
### Conditional
### Convert

## Named Values

### Bind
### Reference
### Block

### Definitions

There are two kinds of definitions that allow creators to define their own functions and data types: functions and structures.

### Functions

### Structures
### Property Bind
### Property Reference

### Conversions

## Reactions


### Initial
### Previous
### Reaction
### This

## Documentation

### Placeholder
### Documented

## Types

Boolean, Formatted, Text, Function, List, Map, Number, Name, None, Set, Stream, Table, Text, Placeholder, Union

### Is

## Evaluation