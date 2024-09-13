Welcome! Our goal is to support all of the world's written languages, and that will happen with your help. This guide will help you contribute.

First, let's discuss some fundamental principles:

-   **We expect redesign** as part of localization.
    Every new language will surface new defects and new requirements for the platform, which might mean bug fixes, changes to the interface, interaction design, and even the programming language.
    So if you're working on something and something seems off for the particular language that you're working on, that's a great time to [submit an issue](https://github.com/amyjko/wordplay/issues) so we can decide if something about the design or implementation needs to change.

-   **Localization is an art**.
    Contributing is about more than just translating sentences from other languages.
    It's about moving between cultural ideas, reinterpreting humor, connecting to concepts, and, rewriting text to reflect different values.
    That means that you're doing more than just punching words into Google Translate &mdash; you're taking on the role of writer, teacher, and sometimes comedian, as this project is full of puns that _frequently_ don't translate between cultures.

-   **Localization and accessibility are inseparable**.
    For example, there will be cases where it might be easy to write something that refers to something on screen but in a way that assumes someone can see it.
    That's not accessible: there has to be a way for someone who can't see to find what you're talking about.
    Another example is the need for [plain language](https://www.plainlanguage.gov/about/definitions/), which can be essential for people with cognitive or intellectual disabilities or low reading literacy.
    That means keeping your writing clear, concise, and organized, even when you're writing in a character's voice (as is often the case in Wordplay).

Let's talk about how to contribute.

> [!NOTE]
We're always trying to find ways to simplify localization. If you have ideas for improving the process below, [report a maintenance issue](https://github.com/wordplaydev/wordplay/issues/new/choose).

# Setup

You can follow the [setup](setup) instructions to configure VS Code and other tools so that you can contribute localizations.

# Choose a locale

Wordplay's localization is organized into pairs of languages and regions called **locales**. For example, a locale might be `es-MX`, which means "Mexican Spanish". What language and locale do you want to work on? Ideally, you're fluent in it to write high-quality labels, documentation, and tutorial content.

# Find collaborators

Before you do anything else, find out who else might want to work on the locale with you. Having other people edit your writing is essential to high-quality writing, and it's often helpful to discuss translations with others to get multiple perspectives on word choice, concepts, and cultural metaphors and idioms.

One way to find others is to join a Wordplaypen meetup and network with the other localizing folks. Another is to write in #localize in Discord and see who else might be working on the locale.

# Find or create an issue

There are three kinds of issues you can work on:

* Create an entirely new locale for a language and region pair that isn't yet supported. If you're doing this, please ensure people aren't already working on one by asking in Discord #localize and checking for existing issues.

* Find defects or unfinished work for the language and region you want to work on. Could you search the issues to see if an issue already corresponds to the locale or if a specific problem is marking an enhancement or defect? 

* Run `npm run locales` to see if there are any unwritten strings for the locale you want to work on. If there are, could you create an issue to represent your work and then follow the steps below to write those missing our out-of-date strings?

If you're working on an existing issue, check if other assignees are already working on it and which fork they are working in. If there are none, comment on the issue, tagging a [maintainer](maintain) to request an assignment.

# Set up a draft pull request for the issue

Please follow the [pull request](pull-request) instructions to get ready to work on the issue.

# Write

Until we build better web-based tools for localization, contributing localizations currently requires using the tools that software developers use to build Wordplay.
This could be better, so hopefully, these instructions make it as easy as possible.

Wordplay localization files live in the folder `static/locales`—with one exception: English. You'll find that in `src/locale/en-US.json` because it's imported as a default locale, and it has several symbolic names for things.
Inside the `static/locales` folder are folders named using [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).
Inside each folder are two files: a `[language].json` file containing all of the text and templates for the Wordplay user interface and, separately, a `[language]-tutorial. json` file that has the tutorial in that language.

These are separate files primarily for efficiency: because the tutorial can be extensive, Wordplay only loads it when needed, even if it's loaded all the other text for localization.

You may need help finding a folder for the language code you want to work on.
That means you're the first to work on it!
You'll find a folder called `static/locales/example` containing templates to start.

-   Copy that folder and rename it and its files to the language code you want to work on, or copy an existing locale and start from it (being careful to keep track of which strings still need to be translated).
-   Then find `Locale.ts` and find the `EventuallySupportedLocales` variable. Add the locale you're working on to that list; make sure it matches the name and region you give for the locale file. This will allow you to switch to the locale locally, even though the locale isn't supported yet.

Before testing your edits in the interface, you must add the locale you're editing to the "eventually" supported locales. These are stored in `Locale.ts`, in a constant near the top of the file. You can add it there and see that option in the language chooser.

The recommended editing setup is as follows:

-   Have VS Code open with the locale file you're editing
-   Open a terminal and run `npm run dev`; this will show a link like `http://localhost:5173`. Open that link in a web browser and see the Wordplay application. Position the browser window side by side with VS Code.
Could you edit your locale file? The browser tab will refresh whenever you save (`cmd/ctrl + s`). This will let you iteratively write, save, and check formatting and appearance.
- You can find the concept you're editing in the documentation panel by searching for its name. That'll help you see live updates on each save. For conflict messages, you should be able to find code examples that produce the conflict in the tooltips of the message.

Now, let's talk about how these files are structured!

## Locale files

The `[language].json` file mainly refers to text that appears in the Wordplay interface.
If you (can) hover over any of the terms in this file, you may see some description of what the text should contain. If you don't, it means we're still working on writing those descriptions.

You'll see different sections of this file:

-   `term` includes terminology that's frequently used. Wordplay will use these as headers, but you can also reuse them in other text in this file with the format `$[term]`. For example, suppose you want to reuse the word "código" everywhere. Rather than writing "código" in some other text, you can type "$code," and it will be replaced with "código" in the interfaces. This helps ensure consistency everywhere and makes it easy to change your mind later about what word to use rather than having to search and replace it.

-   `token` includes descriptions of every kind of symbol in a Wordplay program. These appear when selecting a token in the Wordplay editor and are also given to screen readers to read when selected.

-   `node` includes many things about all the parts of a Wordplay program.

    -   `name` appears in the documentation and the editor and describes what kind of content it is, like `token` descriptions.
    -   `Description` may be the exact text, or if there's some way of describing an instance of content more specifically, this is better. (For example, rather than describing a function as just a "function," the description might be the function's name).
    -   `Emotion` is the default emotion that nodes are given when they appear in the interface to speak. This determines their animation and the screen reader's description of their emotion.
    -   `doc` is the documentation that appears for the node. It should thoroughly explain how to use the node in a consistent voice that reflects its emotion and personality.
    -   Nodes that can be evaluated have a `start` and `finish,` which appear in the interface during step-by-step evaluation. Could you describe what the node is doing to start and finish the review? Some nodes only have a `start` because `finish` would be redundant. Some nodes also have additional phrases for intermediate steps, which appear when the node is evaluating those intermediate steps while stepping.
    Some nodes have additional descriptions for the details they contain, like a list's "item." These appear in placeholders and autocomplete.
    -   Some nodes have a set of `conflict` phrases. These are error messages that appear when inconsistent on that particular kind of program content. Each conflict's `primary` text is written in the node's voice on which the conflict occurs. If there is a `secondary`` phrase, it should be written in a generic voice and generally be the opposite of the primary statement. This allows for the portrayal of a conflict between the two nodes.
    -   Some nodes have a set of `exception` phrases. These are shown when the node halts a program unexpectedly, usually due to a conflict. They are displayed inside the program output. They should be phrased consistently with conflicts that create them and in the node's voice.

-   `basis` describes the basic data types in Wordplay, including `name` and `doc,` just as in the `node` section. They also include `name` and `doc` for any functions and conversions that they have.

-   `input` and `output` describe input streams available in Wordplay, including their `name,` `doc,` and any `name` and `doc` for inputs they take.

-   `UI` are phrases that appear in tooltips, screen reader descriptions, and headers in the interface. These are the easiest to find.

All strings in the locale file support a **template** syntax, which allows for a few kinds of dynamic behavior.

-   **Unwritten**. To indicate that the string has not yet been written, write an `"$?"` at the beginning of it. This will help you keep track of what still needs to be written.
-   **Out of date**. To indicate that the string might be out of date concerning the primary English translation, write an `"$!"` at the beginning of it. Any time someone changes the English translation, they should add these to every other translation so that others know to check them.
-   **Inputs**. Some strings take inputs, as noted in their documentation. To refer to an input value, use a $, followed by the number of the input desired, starting from 1. For example, if a string took one input, and that input happened to be `Amy` you could say `"Hello, my name is $1,"` and that would generate the text `"Hello, my name is Amy"` at runtime.
-   **Terminology** Remember the `term` field above? To refer to a term, `$` followed by any number of word characters (in regex, `/\$\w/`). `"To create a new $program, click here."`
-   **Conditions** To conditionally select a string, use `??`, followed by an input that is either a boolean or possibly undefined value, and true and false cases:
    -   `"I received $1 ?? [$1 | nothing]"` Would check the value of $1 and if it's true or not undefined, show the value of `$1`, and show the text `nothing` otherwise
    -   `"I received $1 ?? [$2 ?? [$1 | $2] | nothing]"` Does the same, but also does a check on the value of $2 inside.
-   **Escapes** To use a reserved symbol, use two. Hopefully, these aren't too common in your writing...
    -   `"$$"`
    -   `"[["`
    -   `"]]"`
    -   `"||"`

## Tutorial files

The `[language]-tutorial. json` file refers exclusively to the structure of the tutorial. There is no template for this, as tutorials will likely reflect the structure of the English tutorial, which is about 20,000 words of English. Therefore, it's best to copy and paste it or another translation and start from it. You could write an entirely different play; for some languages and cultures, that might make sense! That said, the play's structure, content, and sequence were carefully constructed to teach the Wordplay programming language, so it's best to think carefully about how to deviate from its structure.

The tutorial is structured as a sequence of **Acts**and **Scenes**, which are a sequence of **Lines**. Acts and scenes have a `name,` which appears on their introductory screens, and a `performance,` a Wordplay program to show on those introductory screens. Scenes also have an optional `concept`, one of the keys in the `node`, `input`, `output`, or `basis` sections in the locale file.

There are five kinds of performance commands, each of which is a list of strings. The first is the mode in which to show the program, and the remaining are lines of the program to show.

-   **Output (fit)** `["fit", "code", ... ]` Program output is shown and fit to the window. The code is hidden.
-   **Output (fixed)** `["fix", "code", ... ]` Program output is shown, but not fit to the window. The code is hidden.
-   **Edit** `["edit", "code", ... ]` Both program output and code are shown. Output is fit.
-   **Conflict** `["conflict", "code", ... ]` Both program output and code are shown, and any conflicts in the code are intentional. I want to let you know that, as you'll see below, we check tutorial programs for unintentional conflicts.
-   **Use** `["use", "fit|fix|edit|edit|conflict", "name", "input1" ... "input-n" ]` This exceptional performance refers to predefined performances in [Performances. ts](https://github.com/amyjko/wordplay/blob/main/src/tutorial/Performances.ts). You might find that you want to reuse programs written in other translations rather than copying them into a translation. In that case, you can move them to `Performances.ts,` and then everyone can reuse them. The programs in `Performances.ts` can all optionally take inputs, allowing them to be customized to a language, so when using one, be sure to check what inputs it requires.

Finally, a scene `lines`: this is a list of one of three kinds of things:

-   **Pause** `null` represents a "pause" in a scene, which breaks up dialog into a separate screen.
-   **Dialog** (e.g., `["concept", "emotion", "dialog", ...]`).
    -   The first item in the list is the name of a `node`, `input`, `output`, or `basis` in the locale file.
    -   The second item is an emotion. VS Code will autocomplete the allowed emotions (though let us know if you want to create a new one!).
    -   All remaining items are individual paragraphs that appear in a character's speech bubble. So, if you want a new paragraph, add a separate string to the list. **Note**: all dialog is treated the same as `doc` fields in the locale so that you can format text in all the same ways, including rich text formatting, web links, concept links, and code examples.
-   **Performance** Like the performances in the `acts` and `scenes`. The key difference, however, is that these persist: whatever performance is included as a line will be shown until a new performance is reached in the play.

## Rich text

All `doc` fields in the locale (and all dialog) can use the following formatting syntax:

| Format         | Example                                              |
| -------------- | ---------------------------------------------------- |
| **Bold**       | `*I am bold*`                                        |
| _Italic_       | `/I am italic/`                                      |
| **Extra bold** | `^I am extra bold^`                                  |
| Underline      | `_I am underlined_`                                  |
| Concept link   | `I am a concept link to @Text`, using keys in `node`, `input`, `output`, or the special concept name `UI` to refer to parts of the user interface. These should not be translated.|
| Web link       | `I am a web link to <wordplay@https://wordplay.dev>` |
| New paragraph  | `\n\n`                                               |
| Wordplay code  | `\1 + 1\`                                            |

In the locale and tutorial files, you can also separate paragraphs by using an array of strings, where each string is a paragraph: `["Paragraph one," "Paragraph two"].`

Code that is alone in a paragraph shows its output. Code that is inline in a paragraph just shows the code. Create multiline code either by using `\n` in a string or, for better readability, as an array of strings, where each string is on a line: `["a: 'line one,'" "b: a + 'line two'"].`

# Machine translation

Machine learning tools can be reasonable at providing a first draft of translations. We have some basic support for this built into the `verify-locales.ts` script; if logged in to a Google Cloud account locally, the script will attempt to translate any unwritten strings `$?` from English into the target locales. It's far from perfect; the writing is often above the reading level we intend and breaks our template syntax occasionally. Think of this as a first draft, which you then heavily edit. We tag all machine-translated text with `$~,` so anything with that prefix should be reviewed and edited by someone fluent in the language.

Want some help setting up Google Cloud? Ask a maintainer.

# Stay in sync

As you write, there may be changes to the `main` branch, and others may contribute commits to your locale's branch.

* Regularly run `git pull` in your branch to pull in changes from your collaborators.
* Regularly run `git rebase main` while in your branch. This will replay your edits on the latest `main` branch so that you have the latest code. This is key, as new features often generate new keys that need translation.
* Run `npm run locales` in a terminal in VS Code and for yellow squiggles in VS code to ensure you aren't violating any localization rules. Don't submit a locale for merging that has errors.
* Commit and push frequently to your branch so others can pull in your changes.
* Coordinate with your collaborators on which sections each person is working on; use the keys in the JSON file (e.g. "I'm working on `ui > page > login`")

# Verifying

So you've written a bit of translation and would like to ensure you followed all the rules above?

First, you can rely on VS Code to catch some things.
For example, it will autocomplete and highlight any errors with your file's structure, using a schema we wrote to specify what makes a valid locale or tutorial file.
That should help with editing.

But VS Code can't check everything, so we wrote a tool to help you find more subtle problems.
In the terminal, just type

`npm run locales`

A little program will run (and re-run) every time you save your locale or tutorial files and tell you about any problems, including unwritten strings, code with errors, invalid formatting, invalid concept links, etc.
Keep chipping away at your translation until there are no more problems.

Finally, part of fully testing your localization is checking strings in the application itself. View them as a creator would and ensure they make sense in context and don't have layout issues. Correcting these may require changing the application, so either identify and make the needed change yourself or recruit a developer to collaborate with.

# Fonts

An important part of supporting a language is finding fonts that support the language. Unfortunately, there aren't many outside the Latin character set. Fortunately, there are Noto fonts for most scripts. Find multiple appropriate open and free fonts, including the Noto font that supports the script and any others you can find. The best place for these is [Google Fonts](https://fonts.google.com).

If you're comfortable with it, download the font, add the metadata to `Fonts.ts`, and set the font as the default face for the locale.

-   Download the font files and rename them according to the schemes in other font folders. Font names can have spaces in the metadata but not in the folder or file names. The basic syntax for files is `name-weight[-italic],` and if the font is a variable with font, then just `name-all.`
-   Be sure to note in the metadata which font weights are supported and whether italics are supported.
-   Once you've updated the metadata and included the font files in the `/static` folder, test them to ensure they appear in the palette and render correctly once chosen.

If the above is outside your skillset, could you ask someone else to do it before submitting your locale for final revision? We want to launch a locale with proper font support!

# Submit your pull request (PR)

Would you be ready to submit your localization for review?
Could you submit your GitHub pull request?

Hopefully, you've already been in contact with Amy when you write your request, so it isn't a surprise (though surprise locales are welcome).
The team will review the localization for technical problems and chat with you about how you want to be credited.

Because the team is likely to have to wait to review your translation, we expect you to show it to someone else who is fluent in your language for feedback.
Have them read it for any clarity issues before you submit it, just as you would for any writing that is going to be widely read.

If everything looks good, we'll incorporate your draft, update [SupportedLanguages](https://github.com/amyjko/wordplay/blob/main/src/locale/SupportedLanguages.ts) so that the world can see your writing, and then hopefully release it soon.

Once you're done, go back to the beginning and do more localizing!