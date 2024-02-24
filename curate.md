We're so excited to have your help curating great examples! Curators have three jobs:

* Creating Wordplay projects that illustrate how to use Wordplay, share useful design patterns, and illustrate the platforms principles (accessibility, localization, playfulness). 
* It's also about ensuring that the content on the website follows our content moderation guidelines.
* Moderating our official Discord.

## curating examples

Examples are stored directly in the repository, rather than in the cloud, in `static/examples`. This so that we can use the examples you create to help verify Wordplay: all examples are included in tests and help us get greater coverage over its functionality.

Creating performances entails:

1. Create a GitHub issue with a description of what you'd like to make, tag @amyjko, and she'll assign it to you. This will represent your work and progress.
2. Envision a performance that complements the performances in your curated galleries.
3. Make a branch of `main` to store your example and its edits.
4. Implement, document, and debug it! The best way to do this is to run Wordplay locally, following the setup instructions for developers, but create a text file in `static/examples` to store the project, rather than storing it in the cloud. The first line of the file is the project name, and the rest of the lines are source files and code. Refer to other examples in the `static/examples` folder to see the structure of the file. You might find yourself editing in the Wordplay editor, than saving by copying and pasting into your text file.
5. Ensure that it has a name and that it's fully localized into at least two languages. This latter goal is part of signaling that this is a platform that centers language inclusion. For example, see the [WhatWord](https://github.com/wordplaydev/wordplay/blob/main/static/examples/WhatWord.wp) example; all of it's identifiers and comments are localized in multiple languages and the output of the program is localized in multiple languages as well.
6. Write comments in your example, especially at the top of the main source file, providing an explanation of the project and how it works.
7. Add your example to a gallery in `src/examples/examples.ts`, which creates a set of predefined galleries to include on the gallery page. While you're writing examples, you may want to create new example galleries. Find others who are also working on examples and see if a new gallery is justified.
8. Commit your example to your branch, and submit your branch as a pull request, proposing to merge it with main. Amy will review and give feedback, and we'll iterate until your branch is ready to merge. You can see instructions for pull requests in the [develop](develop) guidelines.

## moderating content

When creators create projects, they can make them public or put them in public galleries. When they do so, they promise to ensure that it follows our content moderation guidelines. (You can see our guidelines in the `Rights` page, or in the sharing dialog for a project or gallery). Until a project is moderated, it will show a content warning dialog.

Moderation involves going to the [moderate page](https://wordplay.dev/moderate), which will show unmoderated public content. Review the content and decide whether it violates any of the content moderation guidelines, then submit, and you'll see the next unmoderated project. We don't yet have any procedures for doing this work regularly, so reach out to Amy to help set some up.

## moderating Discord

* Join the [Discord](https://discord.gg/bz8hXDq3TE)
* DM Amy and ask her to give you the `moderator` role.
* Regularly monitor #chat, checking for affirming pro-social behavior and checking for rule violations
* Regularly monitor #help-and-feedback, answering questions, gathering clarifications about bugs and enhancements, and when appropriate, alerting the verification team to bugs and enhancements to report to GitHub.
* Coordinate with other moderators privately in #moderators