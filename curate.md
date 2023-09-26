We're so excited to have your help curating great examples! This role is all about writing Wordplay projects that illustrate how to use Wordplay, share useful design patterns, and illustrate the platforms principles (accessibility, localization, playfulness).

Examples are stored directly in the repository, rather than in the cloud, in `static/examples`. This so that we can use the examples you create to help verify Wordplay: all examples are included in tests and help us get greater coverage over its functionality.

Creating performances entails:

0. Send a description of what you'd like to make to Amy, then comment on it, and she'll assign it to you. This will represent your work and progress.
1. Envision a performance that complements the performances in your curated galleries.
2. Implement, document, and debug it! The best way to do this is to run Wordplay locally, following the setup instructions for developers, but create a text file in `static/examples` to store the project, rather than storing it in the cloud. The first line of the file is the project name, and the rest of the lines are source files and code. Refer to other examples in the `static/examples` folder to see the structure of the file. You might find yourself editing in the Wordplay editor, than saving by copying and pasting into your text file.
3. Ensure that it has a name and that it's fully localized into at least two languages. This latter goal is part of signaling that this is a platform that centers language inclusion.
4. Add your example to a gallery in `src/examples/examples.ts`, which creates a set of predefined galleries to include on the gallery page. While you're writing examples, you may want to create new example galleries. Find others who are also working on examples and see if a new gallery is justified.
5. Commit your example and the change to the galleries it to your local repository, then submit a pull request, following the instructions in the [develop](develop) guidelines. I'll review it for inclusion.