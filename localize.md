Welcome! Our goal is to support **all of the world's written languages**, and that definitely isn't going to happen without your help. This guide will help you contribute.

First, let's discuss some key principles:

-   **We expect redesign** as part of localization.
    Every new language is going to surface new defects and new requirements for the platform, which might mean bug fixes, and changes to the interface, interaction design, even to the programming language.
    So if you're working on something and something seems off for the particular language that you're working on, that's a great time to [submit an issue](https://github.com/wordplaydev/wordplay/issues) so we can decide if something about the design or implementation needs to change.

-   **Localization is an art**.
    Contributing isn't just about translating sentences from other languages.
    It's about moving between cultural ideas, reinterpreting humor, connecting to concepts, and in many cases, rewriting text to reflect different values.
    That means that you're doing more than just punching words into Google Translate &mdash; you're taking on the role of writer, teacher, and sometimes comedian, as this project is full of puns that _frequently_ don't translate between cultures.

-   **Localization and accessibility are inseparable**.
    For example, there are going to be cases where it might be easy to write something that refers to something on screen, but in a way that assumes someone can see it.
    That's not accessible: there has to be a way for someone who can't see to find what you're talking about.
    Another example is the need for [plain language](https://www.plainlanguage.gov/about/definitions/), which can be essential for people with cognitive or intellectual disabilities, or low reading literacy.
    That means keeping writing clear, concise, and organized, even when you're writing in the voice of a character (as is often the case in Wordplay).

Let's talk about how to contribute. There are two paths: the in-app workflow described first, which is the recommended path for most edits, and the file-based workflow further down, which is needed for new locales, structural work, and large bulk operations.

> [!NOTE]
> We're always trying to find ways to make localization easier. If you think of ideas for how to improve the process below, [report a maintenance issue](https://github.com/wordplaydev/wordplay/issues/new/choose).

# In-app localization (recommended)

For most edits — fixing a typo, replacing a machine-translated line with a fluent one, writing the next unwritten string — you can localize directly inside Wordplay without cloning the repo, installing tools, or opening a pull request by hand. The application keeps your edits on your device, and when you're ready, submitting opens a pull request for you with all the surrounding context maintainers need.

## Turn on localization mode

1. Sign in. Submissions require an account so the resulting pull request can credit you.
2. Open **Settings** (the gear in the page footer) and toggle the **✎** switch on.
3. A small header appears at the top of every page indicating localization mode is on, with a 🔗 link to the workspace page (see below).

## Editing inline

With localization mode on, translator-facing text on every page becomes editable in place:

- **Yellow buttons** — visible UI text like button labels, headers, and dialog. Click to open an inline editor; **✓** saves, **⨉** cancels, **↺** reverts to the official text.
- **💭 badges** — tooltips, aria-labels, and other text that normally only appears on hover or to screen readers. Click the badge to edit the underlying string.
- **Mode rows** (the segmented buttons in Settings, the editor toolbar, etc.) — each option has its own label and tooltip you can edit independently.
- **Tutorial text** on `/learn` — act and scene titles, scene subtitles, and dialog bubbles. Dialog uses a rich-text editor because the body can contain markup (links, concept references, code samples); the editor warns you if any `@Concept` links don't resolve in the current locale.

## Guidance for your language

The localization-mode header has a **Guidance** switch (📕/📖) that shows and hides guidance for the language you're working in, and the same guidance appears at the top of the workspace page. It holds the conventions specific to your locale — how to address the reader, how formal to be, what to do about gendered forms when you don't know someone's gender, and terminology choices the `glossary` doesn't cover.

Guidance is unlike every other string in the locale file: it is **written in your language, not translated from English**, so there's no English original to compare it to and it's never machine translated. It can also be empty, which is a fine state for a locale that hasn't settled on anything yet.

You edit it the way you edit anything else in localization mode, and it travels in the same pull request as your other edits. Two things to keep in mind:

- If the guidance carries the machine-translated badge, it was **inferred from the locale's existing translations** rather than written by a fluent speaker. Read it critically and correct it — that's exactly what it's there for.
- Add to it whenever you make a judgment call the next contributor would otherwise have to make from scratch. "We chose X over Y because Z" is worth one line here and saves an argument later.

Edits are scoped to your device **and to the locale you were viewing when you made them**. Switching the application's locale switches which queued edits you see; edits made under each locale are kept separately, so you can have an in-progress fr-FR bundle and an in-progress de-DE bundle at the same time without one overwriting the other. You can keep going across sessions; the workspace page (next) shows your queued bundle for the active locale.

## The workspace page (`/[locale]/localize`)

Open it from the **🔗** in the localization-mode header, or by typing the URL. It has two sections.

### Text to write or review

A filter row sits at the top:

- **Search field** — matches the path or the description of each string.
- **Quality filter** (a Mode widget) — _all_ vs _machine translated or unwritten_. Defaults to the latter, since that's typically what a contributor is reviewing. Each option shows a live count.
- **Section filter** (another Mode widget) — narrow to a single top-level area of the locale (ui, node, output, …). Each section's count reflects the current quality and text filters.

Below the filters: prev/next arrows to step through the filtered list, a grouped dropdown of every matching string, and an editor whose type depends on the string's tag:

| Tag | Editor |
|-----|--------|
| `[plain]` | single-line text field |
| `[formatted]` | rich-text editor with `@Concept` link validation |
| `[name]` | text field validated against Wordplay's name syntax |
| `[emotion]` | emotion picker |

The original English text appears below the editor as a reference. As you type, a one-second delayed check flags words in your draft that occur only once across the entire locale — a hint that you may have introduced a typo or a unique-to-this-string usage.

For tuple-typed fields (Mode `labels` and `tips`, for example), an additional row of prev/next arrows lets you step through the tuple's elements without leaving the editor.

### Submit

Appears only when your bundle contains at least one edit for the active locale. It has:

- A note reminding you that **each submission targets one locale at a time**, naming the locale this bundle will be submitted under. If you have queued edits under a different locale, switch to that locale and submit them separately.
- A free-text **description** field — the rationale that will appear in your PR body. Required.
- A **"not spam"** checkbox confirming the edits are good-faith. Required.
- A **bundle viewer** showing one edit at a time, with prev/next arrows. The path is shown as a `code` block, and the source text appears alongside your override (strikethrough → arrow → new value). Clicking the edit jumps back to the editor with that string selected.
- A **Submit** confirm-button. Once both required fields are filled and you double-confirm, the backend runs.

What the function does:

1. Validates your bundle.
2. Fetches the current `[locale].json` and (if applicable) `[locale]-tutorial.json` from `main`.
3. Applies your edits in place.
4. Re-serializes the result with Prettier (matching the repo's `.prettierrc.json`), so the PR diff only shows your text changes — not whitespace churn from the JSON round trip.
5. Backtranslates each edited string from your target locale into English using Google Translate, so a maintainer who doesn't speak the language can sanity-check the meaning.
6. Opens a branch and a PR on `wordplaydev/wordplay`. The PR title includes your locale and the edit count; the body includes your displayed name, your rationale, and a table of `Key | Original English | Edited | Backtranslation`.
7. Returns the PR URL.

The success notice on the page links to your new PR — open it to follow review, respond to feedback, or add detail.

If anything fails (auth, GitHub API, invalid path), the notice shows an error message and your edits remain on your device so you can retry. Bundles are capped at 1,000 edits each; very large efforts should use the file-based workflow below.

## When to use file-based localization instead

Use the file-based workflow further down when:

- Creating a brand-new locale (no JSON files exist yet).
- Making structural changes (adding or removing locale fields, working with the schema generator).
- Submitting many hundreds of edits at once that exceed the per-bundle limit.
- Editing the tutorial's performance source code, which is Wordplay code rather than text and is not covered by the in-app editor.

Everything else is faster in-app.

# File-based localization

The rest of this guide describes the file-based workflow, which is what maintainers use when bootstrapping new locales or doing bulk work directly against the JSON files.

# Setup

Follow the [setup](setup) instructions to configure VS Code and other tools so that you can contribute localizations.

When VS Code offers the project's recommended extensions, **accept them** — Prettier in particular. The project formats on save, and without the Prettier extension VS Code falls back to its own built-in JSON formatter, which expands every inline array. One save reformats roughly ten thousand lines of a locale file, and from then on your branch conflicts with every change anyone else makes to it.

# Choose a locale

Wordplay's localization is organized pairs of languages and regions, which we call **locales**. For example, a locale might be `es-MX`, which means "Mexican Spanish". What language and locale do you want to work on? Ideally, it's one you're fluent in, so you can write high quality labels, documentation, and tutorial content.

# Find collaborators

Before you do anything else, find out who else might want to work on the locale with you. Having other people to edit your writing is essential to high quality writing, and it's often helpful to discuss translations with others to get multiple perspectives on word choice, concepts, and cultural metaphors and idioms.

One way to find others is to join a Wordplaypen meetup and network with the other folks localizing. Another is to write in #localize in Discord and see who else might be working on the locale.

# Find or create an issue

There are three kinds of issues you can work on:

* Create an entirely new locale for a language and region pair that isn't yet supported. If you're doing this, ensure there aren't people already working on one by asking in Discord #localize, and checking for existing issues.

* Find defects or unfinished work for the language and region that you want to work on. Search the issues to see if there is an issue already corresponding to the locale, or a specific issue marking an enhancement or defect. 

* Run `npm run locales` to see if there are any unwritten strings for the locale you want to work on or other errors to fix. If there are, create an issue to represent your work, and then follow the steps below to write those missing or machine translated strings.

If you're working on an existing issue, be sure to check if there are other assignees already working on it and which fork they are working in. If there are none, write a comment on the issue, tagging a [maintainer](maintain) to request assignment.

# Set up a draft pull request for the issue

To prepare to work on the issue, follow the [pull request](pull-requests) instructions.

# Write

Until we manage to build some better web-based tools for localization, contributing localizations currently requires using the tools that software developers use to build Wordplay.
This isn't ideal, so hopefully these instructions make it as easy as possible.

Wordplay localization files life in the folder `static/locales` -- with one exception, which is English. You'll find that in `src/locale/en-US.json`, because it's imported as a default locale, since it has several symbolic names for things.
Inside the `static/locales` folder are folders that are named using [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).
And inside each of those folders are two files: a `[language].json` file that has all of the text and templates for the Wordplay user interface, and then separately, a `[language]-tutorial.json` file, which has the tutorial in that language.

These are separate files primarily for efficiency: because tutorial can be large, Wordplay only loads it when it needs to, even if it's loaded all of the other text for a localization.

You may not see a folder for the language code you want to work on.
That means you're the first to work on it!

-   Ask Amy to generate the language files for the language, and a draft machine translation from English. She'll use the `npm run locales-translate` command to do that, using an account that pays for the translation.
-   Find `SupportedLocales.ts` and find the `DraftLocales` variable. Add the locale code you're working on to that list; make sure it matches the name and region you give for the locale file. This will make it so that you can switch to the locale locally, even though the locale isn't supported yet.

The recommended editing setup is as follows:

-   Have VS Code open with the locale file you're editing
-   Open a terminal and run `npm run dev`; this will show a link like `http://localhost:5173`. Open that link in a web browser and you'll see the Wordplay application. Position the browser window side by side with VS Code.
-   Edit your locale file. Every time you save (`cmd/ctrl + s`), the browser tab will refresh. This will let you iteratively write, save, and check formatting and appearance.
-   Find the concept you're editing in the documentation panel by searching for it's name. That'll help you see live updates on each save. For conflict messages, you should be able to find code examples that produce the conflict in the tooltips of the message.

Now, let's talk about how these files are structured!

## Locale files

The `[language].json` file mostly refers to text that appears in the Wordplay interface.
If you (can) hover over any of the terms in this file, you may see some description of what the text should contain — and a tag that indicates whether the value is plain text, rich markup, a Wordplay name, or an emotion identifier (see the [Tagging convention](#tagging-convention) section below). If a field is missing a description or a tag, we're still working on writing those.

You'll see different sections of this file:

-   `glossary` includes widely-used terms that aren't already defined by a concept. Each entry has a `word` (the localized term) and a `definition` (a short, learner-facing explanation). Wordplay uses these as headers, and you can also reference a term elsewhere in your writing with `@` followed by its id. For example, type `@code` and it renders your localized word (say, "código") and links to its glossary definition. This keeps terminology consistent everywhere and lets you change a word in one place rather than searching and replacing it. (Glossary terms share the `@` syntax with concept links — see Formatting below.)

-   `token` includes descriptions of every kind of symbol in a Wordplay program. These appear when selecting a token in the Wordplay editor, and are also given to screen readers to read when selected.

-   `node` includes many things about all of the parts of a Wordplay program that exist.

    -   `names` is one or more valid Wordplay names for the node; it appears in the documentation and in the editor and describes what kind of content it is, like `token` descriptions.
    -   `description` may be the same text, or if there's some way of describing an instance of content in more specific way, this is better. (For example, rather than describing a function as just "function", the description might be the name of the function).
    -   `emotion` is the default emotion that nodes are given when they appear in the interface to speak. This determines their animation and the screen reader description of their emotion.
    -   `doc` is the documentation that appears for the node. It should thoroughly explain how to use the node, in a consistent voice for the node's emotion and personality.
    -   Nodes that can be evaluated have a `start` and `finish`, which appear in the interface during step by step evaluation, and describe what the node is doing to start evaluation and finish it. Some nodes only have a `start`, because `finish` would be redundant. Some nodes also have additional phrases for intermediate steps, which appear when the node is evaluating those intermediate steps while stepping.
    -   Some nodes have additional descriptions for details they contain, like a list's "item". These appear in placeholders and autocomplete.
    -   Some nodes have a set of `conflict` phrases. These are essentially error messages that appear when there is an inconsistency on that particular kind of program content. Each conflict's `primary` text is written in the voice of the node on which the conflict occurs. If there is a `secondary`` phrase, it should be written in a generic voice, and generally be the opposite of the primary statement. This allows for the portrayal of a conflict between the two nodes.
    -   Some nodes have a set of `exception` phrases. These are shown when the node halts a program unexpectedly, usually due to a conflict. They are shown inside of program output. They should be phrased consistently with conflicts that create them, and in the voice of the node.

-   `basis` describes the basic data types in Wordplay, including `names` and `doc`, just as in the `node` section. They also include `names` and `doc` for any functions and conversions that they have.

-   `input` and `output` describes input streams available in Wordplay, including their `names`, `doc`, and any `names` and `doc` for inputs that they take.

-   `ui` are phrases that appear in tooltips, screen reader descriptions, and headers in the interface. These are the easiest to find.

All strings in the locale file support a **template** syntax, which allows for a few kinds of dynamic behavior.

-   **Unwritten**. To indicate that the string has not yet been written, write an `"$?"` at the beginning of it. This will help you keep track of what's not yet written.
-   **Revised**. To indicate that the string was revised, meaning that other strings need to be re-translated with respect to other translations, write an `"$!"` at the beginning of it. This will indicate that other locales may need to be revised.
-   **Machine translated**. A `"$~"` at the beginning marks text that came from a machine translation and still needs a fluent speaker to review it.
-   **Inputs**. Some strings take inputs, as noted in their documentation. Inputs are always referred to **by name**, never by number: write `$` followed by the input's name. For example, a string that takes a `name` input can say `"Hello, my name is $name"`, which generates `"Hello, my name is Amy"` at runtime. (Older locales used numbered inputs like `$1`; those are gone. Numbered placeholders slip past the verifier's checks and get mangled by the auto-translator, so never introduce one.)
-   **Counts**. If a noun's form depends on a number, the input is declared as a count and written `$#count[…|…]`, with one arm per plural form your language has, in CLDR order (zero, one, two, few, many, other) filtered to the forms your language actually uses — two for English, one for Japanese, four for Polish, six for Arabic. Write `"$#count[one value|many values]"` rather than a bare `$count` next to a noun, which would read "1 values".
-   **Terminology** Remember the `glossary` field above? To refer to a term, write `@` followed by its id (e.g. `@code`). For example, `"To create a new @project, click here."` renders the localized word for `project` and links to its glossary definition. Glossary terms share the `@` syntax with concept links (an `@id` resolves to a concept when the id is a concept's, otherwise to a glossary term), and like concepts the ids themselves are not translated. (Earlier locales used `$term` for this; it is now `@term`, so `$` is only for inputs.)
-   **Conditions** To conditionally select a string, use `??`, followed by an input that is either a boolean or possibly undefined value, and true and false cases:
    -   `"I received $value ?? [$value | nothing]"` Would check the value of `$value` and if it's true or not undefined, show the value of `$value`, and show the text `nothing` otherwise
    -   `"I received $value ?? [$other ?? [$value | $other] | nothing]"` Does the same, but also does a check on the value of `$other` inside.
-   **Escapes** To use a reserved symbol, just use two of them. Hopefully these aren't too common in your writing...
    -   `"$$"`
    -   `"[["`
    -   `"]]"`
    -   `"||"`

> [!IMPORTANT]
> **Delete the `$?`, `$!`, or `$~` prefix whenever you write a string by hand.** Each of those marks the string as the tooling's to rewrite, and an unmarked string is never touched. If you write or improve the text but leave the prefix, your wording gets overwritten the next time translations run — and for `$?` and `$!` that happens on an ordinary translation pass, not just a full re-translation. This applies to the most common contribution of all: filling in a `$?` string. Translate the text, then delete the `$?`.
>
> (The in-app workflow handles this for you; it only matters when you're editing the JSON files directly.)

## Tagging convention

Every translator-facing string field in the TypeScript type declarations (under `src/locale/*.ts` and each route's `PageText.ts`) carries a TSDoc comment with one of four tags. The tag determines which editor the in-app workspace shows, and a missing tag means the field is hidden from contributors entirely.

| Tag | When to use | Type alias |
|-----|-------------|------------|
| `[plain]` | a single label, tooltip, or aria description | `string` |
| `[formatted]` | rich markup rendered via `<MarkupHTMLView>` | `FormattedText` |
| `[name]` | a valid Wordplay identifier or list of names | `NameText` |
| `[emotion]` | an emotion identifier | `string` |

If you add a new locale field while contributing structural work, include both a description and a tag, for example:

```ts
/** [plain] Tooltip shown when the contributor hovers the publish button */
publishHint: string;
```

After editing locale type declarations, run `npm run create-schemas` to regenerate the JSON schema that powers VS Code's autocomplete _and_ the in-app workspace's editor selection.

## Tutorial files

The `[language]-tutorial.json` file refers exclusively to the structure of the tutorial. There is no template for this, as tutorials will likely reflect the structure of the English tutorial, which is about 20,000 words of English. Therefore, it's best to copy and paste it or another translation and start from it. You could write an entirely different play, and for some languages and cultures, that might make sense! That said, the structure, content, and sequence of the play was carefully constructed to teach the Wordplay programming language, so it's best to think carefully about how to deviate from its structure.

The tutorial is structured as a sequence of **Acts**, which are a sequence of **Scenes**, which are a sequence of **Lines**. Acts and scenes have a `name`, which appears on their introductory screens, as well as a `performance`, which is a Wordplay program to show on those introductory screens. Scenes also have an optional `concept`, which is one of the keys in the `node`, `input`, `output`, or `basis` sections in the locale file.

There are five kinds of performance commands, each of which are a list of strings, the first of which is the mode in which to show the program, and the remaining of which are lines of the program to show.

-   **Output (fit)** `["fit", "code", ... ]` Program output is shown and fit to the window. Code is hidden.
-   **Output (fixed)** `["fix", "code", ... ]` Program output is shown, but not fit to the window. Code is hidden.
-   **Edit** `["edit", "code", ... ]` Both program output and code are shown. Output is fit.
-   **Conflict** `["conflict", "code", ... ]` Both program output and code are shown, and any conflicts in the code are intentional. This is important to note, since as you'll see below, we check tutorial programs for unintentional conflicts.
-   **Use** `["use", "fit|fix|edit|edit|conflict", "name", "input1" ... "input-n" ]` This special performance refers to predefined performances in [Performances.ts](https://github.com/wordplaydev/wordplay/blob/main/src/tutorial/Performances.ts). You might find that you want to reuse programs written in other translations, rather than copying them into a translation. In that case, you can move them to `Performances.ts` and then everyone can reuse it. The programs in `Performances.ts` can all optionally take inputs, allowing them to be customized to a language, so when using one, be sure to check what inputs it requires.

Finally, a scenes `lines`: this is a list of one of three kinds of things:

-   **Pause** `null`, which represents a "pause" in a scene, which breaks up dialog into a separate screen.
-   **Dialog** (e.g., `["concept", "emotion", "dialog", ...]`).
    -   The first item in the list is the name of a `node`, `input`, `output`, or `basis` in the locale file, a how-to ID, or the special character names `⊤` / `⊥` (true / false).
    -   The second item is an emotion. VS Code will autocomplete the allowed emotions (though let us know if you want to create a new one!).
    -   All remaining items are individual paragraphs that appear in a character's speech bubble. So if you want a new paragraph, add a separate string in the list. **Note**: all dialog is treated the same as `doc` fields in the locale, so you can format text in all the same ways, including rich text formatting, web links, concept links, and code examples. In localization mode you can edit these inline by clicking the speech bubble; the editor warns if any `@Concept` links don't resolve.
-   **Performance** Just like the performances in the `acts` and `scenes`. The key difference, however, is that these persist: whatever performance is included as a line will be shown until a new performance is reached in the play.

## Rich text

All `doc` fields in the locale (and all dialog) can use the following formatting syntax:

| Format         | Example                                              |
| -------------- | ---------------------------------------------------- |
| **Bold**       | `*I am bold*`                                        |
| _Italic_       | `/I am italic/`                                      |
| **Extra bold** | `^I am extra bold^`                                  |
| Underline      | `_I am underlined_`                                  |
| Concept link   | `I am a concept link to @Text`. Concept names can refer to a `node`, `input`, `output`, or `basis` key (e.g. `@FunctionDefinition`), a UI key via `@UI/...`, a how-to via `@HowTo/...`, a Unicode codepoint via its hex (e.g. `@1F4AC`), or a character. Concept names themselves are not translated. |
| Glossary term  | `I am a @value`. A bare lowercase `@id` refers to a glossary term (from the `glossary` field), rendered as its localized word and linked to its definition. Ids are not translated. |
| Web link       | `I am a web link to <wordplay@https://wordplay.dev>` |
| New paragraph  | `\n\n`                                               |
| Wordplay code  | `\1 + 1\`                                            |

In the locale and tutorial files, you can also separate paragraphs by using an array of strings, where, each string is a paragraph: `["Paragraph one", "Paragraph two"]`.

Code that is alone in a paragraph shows its output. Code that is inline in a paragraph just shows the code. Create multiline code either by using `\n` in a string, or for better readability, as an array of strings, where each string is on a line: `["a: 'line one'", "b: a + 'line two'"]`.

## Writing in RTL languages

If you're localizing Wordplay into Arabic, Hebrew, Persian, or any other right-to-left (RTL) language, there are some important things to know before you start writing. VSCode alongside other coding softwares are left-to-right (LTR) editors by default, which means it wasn't designed with RTL text in mind. This doesn't mean you can't use it, but it does mean you need to know what to expect and be careful about.

### How VSCode handles RTL text

VSCode will automatically flip its text direction for you but in a confusing way. Here is what that means in practice:

- **Cursor jumping at direction boundaries.** VSCode does follow Arabic text direction when navigating with arrow keys, but when a line contains both Arabic and English (which is very common in UI strings), the cursor can jump or teleport unexpectedly at the point where the text switches direction. This is normal behavior. It's VSCode switching between RTL and LTR segments. It's also worth knowing that in bilingual bidi text, an English word embedded inside an RTL sentence is still read left to right for that word only. VSCode may not always respect this and can incorrectly flip the text that follows it, even though the surrounding Arabic should continue right to left.
- **Mixed RTL/LTR strings.** If you type an English word in the middle of an Arabic sentence, VSCode may scramble the visual order of the line. The text in the file itself is correct, but the editor displays it confusingly. Always verify mixed-direction strings in the browser preview, not by how they look in the editor.
- **Copy-paste.** Copying Arabic text from another app (a browser, Word, etc.) can silently embed invisible left-to-right markers into your string. These don't show up visually but can corrupt how the text renders. If something looks off after pasting, try retyping the text manually instead.
- **No per-file direction setting.** There is no built-in VSCode toggle to treat a single file as RTL. The editor will always display text LTR-first, so some things will simply look odd on screen even when they are correct.

> **Note**
> If your text looks jumbled or reversed inside VSCode, take a deep breath, and open the browser preview before assuming something is broken. VSCode's LTR bias often misrepresents RTL strings visually, but the rendered output in Wordplay itself may be perfectly correct. Fixing something that only looks wrong in the editor is one of the most common RTL translation mistakes.

### Making it easier with extensions

If you find VSCode's default RTL behavior too difficult to work with, there are extensions that can help. To find one:

1. Open VSCode and click the **Extensions** icon in the left sidebar (or press `Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for **Arabic** or **RTL** in the search bar
3. Look for an extension that adds RTL text direction support, such as **Arabic Support** or similar
4. Click **Install** and reload VSCode when prompted

Alternatively, some contributors find it easier to draft their RTL translations in a native RTL app like Microsoft Word or Notepad, where bidi text behaves naturally, and then paste the finished strings into VSCode. If you do this, double-check for invisible bidi characters introduced during paste (see above).

### Tips for RTL strings in Wordplay

- Always test your strings in the browser preview (`npm run dev`) rather than relying on how they look in the editor
- For strings that mix Arabic and English (such as a label containing a code keyword or brand name), check the rendered output carefully. These are the most likely to display incorrectly.
- If a string looks correct in the browser but wrong in VSCode, trust the browser
- Run `npm run locales` regularly to catch any formatting or syntax issues introduced during RTL editing


# Machine translation

Machine learning tools can be reasonable at providing a first draft of translations. If you're starting from scratch on a locale, you can use the following command to generate an initial translation. For example, if you wanted to generate Punjabi, you would find the locale and region for the language (`pa-IN`), then run:

```
npm run locales-translate pa-IN
```

For this to work, you need to download Google Cloud command line tools, create an account, link a credit card, log in on the command line, and then run the command above. The script will attempt to translate any unwritten strings `$?` from English into the target locales. It's far from perfect; not only is the writing often above the reading level we intend, but it also breaks our template syntax occasionally. Think of this is as a first draft, which you then heavily edit it. We tag all machine translated text with `$~`, so anything with that prefix should be reviewed and edited by someone fluent in the language. Expect many errors as well, as sometimes Google Translate mangles the syntax of our markup language.

Want some help setting up Google Cloud? Ask a maintainer.

# Stay in sync

_(This section applies to the file-based workflow only — in-app submissions automate this for you by always operating on the latest `main`.)_

As you write, there may be changes to the `main` branch, and others may contribute commits to your locale's branch.

* Regularly run `git pull` in your branch, to pull in changes from your collaborators.
* Regularly run `git merge main` while in your branch, so you have the latest code. This is key, as new features often generate new keys that need translation.
* Run `npm run locales` in a terminal in VS Code and for yellow squiggles in VS code, to ensure you aren't violating any of the localization rules. Don't submit a locale for merging that has errors.
* Commit and push frequently to your branch, so others can pull in your changes.
* Coordinate with your collaborators on which sections each person is working on; use the keys in the JSON file (e.g. "I'm working on `ui > page > login`")

**Merge rather than rebase**, and sync often. Locale files change constantly on `main`, and unlike ordinary code they get re-translated in bulk, so a branch that sits for a couple of months will conflict on most of the strings it touches. Merging stops once, no matter how many commits you've made; rebasing stops once per commit and replays the same conflict each time. Merging also keeps the sides the right way round: in a merge, `HEAD` is *your* work, whereas during a rebase VS Code labels the project's content "Current" and your own commit "Incoming", which reads backwards from what you'd expect.

When you do hit a conflict, you'll see three sections rather than two, because `npm install` configures `merge.conflictstyle=zdiff3` for this repository. The middle section is the common ancestor — the string as it was before either side touched it. Compare your version against it: if your line matches the ancestor exactly, you didn't write it, and you can safely take `main`'s version. If both differ, you and a re-translation genuinely changed the same string, and you'll need to decide which reads better.

# Verifying

So you've written a bit of translation and want to make sure you followed all the rules above?

First, you can rely on VS Code to catch some things.
For example, it will do autocomplete and highlight any errors with your file's structure, using a schema that we wrote to specify what makes a valid locale or tutorial file.
That should help with editing.

But VS Code can't check everything, so we wrote a little tool to help you find more subtle problems.
In the terminal, just type

`npm run locales`

And a little program will run (and re-run) every time you save your locale or tutorial files, and tell you about any problems, including unwritten strings, code with errors, invalid formatting, invalid concept links, and more.
Keep chipping away at your translation until there are no more problems.

Finally, part of fully testing your localization is checking strings in the application itself. View them as a creator would and ensure they make sense in context, and don't have layout issues. Correcting these may require changing the application, so either identify and make the needed change yourself or recruit a developer to collaborate with.

# Fonts

An important part of supporting a language is finding fonts that support the language. Unfortunately, there aren't many outside the Latin character set. Fortunately, there are Noto fonts for most scripts. Find multiple open and free fonts that are appropriate, including the Noto font that supports the script, and any others you can find. The best place for these is [Google Fonts](https://fonts.google.com).

If you're comfortable with it, download the font, add the metadata to `Fonts.ts`, and set the font as the default face for the locale.

-   Download the font files and rename them according to the schemes you see in other font folders. Font names can have spaces in the metadata, but not in the folder or file names. The basic syntax for files is `name-weight[-italic]`, and if the font is a variable with font, then just `name-all`.
-   Be sure to note in the metadata which font weights are supported and whether italics are supported.
-   Once you've updated the metadata and included the font files in the `/static` folder, test them to make sure they appear in the palette and render correctly once chosen.

If the above is outside your skillset, ask someone else to do it before submitting your locale for final revision. We don't want to launch a locale without proper font support!

# Submit your pull request (PR)

Ready to submit your localization for review?

**For in-app submissions**, the workspace's Submit form does this for you: it opens a pull request on `wordplaydev/wordplay`, fills the body with your rationale and a backtranslation table, and the success notice links you to it so you can follow review there. Skip the rest of this section unless you also have file-based changes.

**For file-based submissions**, submit your GitHub pull request manually. When you write your request, hopefully you've already been in contact with Amy, and so it isn't a surprise (though surprise locales are welcome). The team will review the localization for any technical problems and chat with you about how you want to be credited.

Because the team isn't likely to be able to review your translation, we do expect you to show it to someone else fluent in your language for feedback.
Have them read it for any clarity issues before you submit, just as you would for any writing that was going to be widely read.

If everything looks good, we'll incorporate your draft, update [SupportedLocales](https://github.com/wordplaydev/wordplay/blob/main/src/locale/SupportedLocales.ts) so that the world can see your writing, and then hopefully release it soon.

Once you're done, go back to the beginning and do some more localizing!
