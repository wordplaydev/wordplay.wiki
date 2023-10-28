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
* (Future numeral support)
* `π` pi
* `∞` infinity
* `"`, `“`, `”`, `„`, `'`, `‘`, `’`, `‹`, `›`, `«`, `»`, `「`, `」`, `『`, `』` text delimiters used globally
* `\`` markup text value delimiter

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

## Values

Let's start with values. There are 

### None

### Booleans

### Numbers



### Text

### Markup

## 