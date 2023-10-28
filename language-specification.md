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

Wordplay's lexical grammar contains no keywords, in order to avoid privileging any particular natural language. Instead, it uses a set of single glyph Unicode symbols, each associated with a particular kind of value or expression (and sometimes two or three):

* `[`, `]' list delimiters
* `{`, `}` set delimiters
* `⎡` table open, `⎦` table close
* `,` name separators
* `/` language tag and italic delimiters (in markup)
* `:` value binding symbol
* `ƒ` function declaration
* `↓` source import
* `↑` source export
* `→`, `->`, `=>` value conversion
* `ø` none literal
* `•` type declaration
* `!` constant type assertion
* `|` logical OR, union type
* `⸨`, `⸩` type variable declaration
* `…`, `...` reaction
* `◆` initial evaluation predicate
* `∆` change predicate for stream values
* `←` previous value operator
* `_` placeholder expression

Wordplay has a secondary notation for markup, entered with `\`\``, in which these tokens are valid:

* `<`, `>' link
* `/` italics
* `$` mentions of concepts in documentation
    // Roman numerals
    {
        pattern: /^-?[ⅠⅡⅢⅣⅤⅥⅦⅧⅨⅩⅪⅫⅬⅭⅮⅯ]+/,
        types: [Sym.Number, Sym.RomanNumeral],
    },
    // Japanese numbers
    {
        pattern:
            /^-?[0-9]*[一二三四五六七八九十百千万]+(・[一二三四五六七八九分厘毛糸忽]+)?/u,
        types: [Sym.Number, Sym.JapaneseNumeral],
    },
    // Numbers with bases between base 2 and 16
    {
        pattern: /^-?([2-9]|1[0-6]);[0-9A-F]+([.,][0-9A-F]+)?%?/,
        types: [Sym.Number, Sym.Base],
    },
    // Tokenize numbers before - gets slurped up, to allow for negative numbers.
    {
        pattern: /^-?[0-9]+([.,][0-9]+)?%?/,
        types: [Sym.Number, Sym.Decimal],
    },
    {
        pattern: /^-?[.,][0-9]+%?/,
        types: [Sym.Number, Sym.Decimal],
    },
    { pattern: /^-?π/, types: [Sym.Number, Sym.Pi] },
    { pattern: /^-?∞/, types: [Sym.Number, Sym.Infinity] },
    // Must be after numbers, which can have a leading period.
    { pattern: PROPERTY_SYMBOL, types: [Sym.Access, Sym.This] },
    { pattern: TRUE_SYMBOL, types: [Sym.Boolean] },
    { pattern: FALSE_SYMBOL, types: [Sym.Boolean] },
    // Match all possible text open and close tokens
    { pattern: '"', types: [Sym.Text] },
    { pattern: '“', types: [Sym.Text] },
    { pattern: '”', types: [Sym.Text] },
    { pattern: '„', types: [Sym.Text] },
    { pattern: "'", types: [Sym.Text] },
    { pattern: '‘', types: [Sym.Text] },
    { pattern: '’', types: [Sym.Text] },
    { pattern: '‹', types: [Sym.Text] },
    { pattern: '›', types: [Sym.Text] },
    { pattern: '«', types: [Sym.Text] },
    { pattern: '»', types: [Sym.Text] },
    { pattern: '「', types: [Sym.Text] },
    { pattern: '」', types: [Sym.Text] },
    { pattern: '『', types: [Sym.Text] },
    { pattern: '』', types: [Sym.Text] },
    // Match code open/close markers
    { pattern: CODE_SYMBOL, types: [Sym.Code] },
    // Finally, catch any leftover single open or close parentheses.
    { pattern: EVAL_OPEN_SYMBOL, types: [Sym.EvalOpen] },
    { pattern: EVAL_CLOSE_SYMBOL, types: [Sym.EvalClose] },
    // Match primtive types after strings since one is a standalone quote symbol.
    { pattern: MEASUREMENT_SYMBOL, types: [Sym.NumberType] },
    {
        pattern: QUESTION_SYMBOL,
        types: [Sym.BooleanType, Sym.Conditional],
    },
    { pattern: '¿', types: [Sym.BooleanType, Sym.Conditional] },
    // Tokenize formatting symbols before binary ops
    {
        pattern: LIGHT_SYMBOL,
        types: [Sym.Light, Sym.Operator],
    },
    {
        pattern: UNDERSCORE_SYMBOL,
        types: [Sym.Underline, Sym.Operator],
    },
    {
        pattern: BOLD_SYMBOL,
        types: [Sym.Bold, Sym.Operator],
    },
    {
        pattern: EXTRA_SYMBOL,
        types: [Sym.Extra, Sym.Operator],
    },
    { pattern: '-', types: [Sym.Operator, Sym.Region] },
    { pattern: GLOBE1_SYMBOL, types: [Sym.Locale] },
    { pattern: GLOBE2_SYMBOL, types: [Sym.Locale] },
    { pattern: GLOBE3_SYMBOL, types: [Sym.Locale] },
    // Prefix and infix operators are single Unicode glyphs that are surrounded by whitespace that are not one of the above
    // and one of the following:
    // - Mathematical operators: U+2200..U+22FF
    // - Supplementary operators: U+2A00–U+2AFF
    // - Arrows: U+2190–U+21FF, U+27F0–U+27FF, U+2900–U+297F
    // - Basic latin operators: +-×·÷%^<≤=≠≥>&|
    { pattern: OperatorRegEx, types: [Sym.Operator] },
    { pattern: FORMATTED_TYPE_SYMBOL, types: [Sym.FormattedType] },
    { pattern: '`...`', types: [Sym.FormattedType] },
    { pattern: DOCS_SYMBOL, types: [Sym.Doc] },
    // Must be after docs
    { pattern: FORMATTED_SYMBOL, types: [Sym.Formatted] },
    {
        pattern: new RegExp(`^${ConceptRegEx}`),
        types: [Sym.Concept],
    },
    { pattern: LINK_SYMBOL, types: [Sym.Link] },

    // All other tokens are names, which are sequences of Unicode glyphs that are not one of the reserved symbols above or whitespace.
    {
        pattern: NameRegEx,
        types: [Sym.Name],
    },

    { pattern: SELECT_SYMBOL, types: [Sym.Select] },
    { pattern: INSERT_SYMBOL, types: [Sym.Insert] },
    { pattern: DELETE_SYMBOL, types: [Sym.Delete] },
    { pattern: UPDATE_SYMBOL, types: [Sym.Update] },


## Values

Let's start with values. There are 

### None

### Booleans

### Numbers



### Text

### Markup

## 