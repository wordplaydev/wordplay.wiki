Thanks for helping verify that Wordplay works as intended!

There are many ways to verify that Wordplay is working. The preferred one is **automated tests**, because they allow us to quickly re-test after every change to the implementation. It isn't always possible to write an automated test, however, so some of our testing will be manual. Your job is to write both kinds of tests.

After following all of the instructions in [the contributor guide](contribute), your process is as follows:

1. **Choose what to verify within the test priorities**. Refer to the test priorities below to decide where to focus your verification efforts. This is a guide of where to prioritize your efforts, based on the current test coverage of the project. Identify a specific piece of functionality to test, either at the _unit_ level (e.g. a particular function or component in the implementation) or at the _end-to-end_ level (a particular use case that a creator might follow that we want to make sure works). Work with your manager to coordinate with others and avoid duplicating work. Think of yourself as part of a larger testing team.
2. **Identify existing tests**. Once you've chosen a unit or end-to-end, research what tests we already have for the unit or activity. Our unit tests end with the `.test.ts` extension in the repository. Our end-to-end tests our stored in `/tests`. Identify some aspect of the unit or activity that is important but not yet tested.
3. **Create an issue**. Create an issue to represent the set of tests that you want to write, labeling it a `defect`. Describe the functionality that is not yet tested and the scope of unit or end-to-end tests that you want to build. Assign yourself to the issue.
4. **Design a test**. For unit tests, that means identifying a set of inputs into a function that execute some aspect of the function that no test does yet, and identifying the intended output of that function. An end-to-end test identifies a series of user inputs to the application, and a set of expected outputs at particular times that would indicate that the application is or isn't working properly.
5. **Implement a test**. Create a branch off of `main` to represent the tests you want to write. Make sure you're running `npm run test` and then write your tests. See the guides below for writing unit and end-to-end tests. You may find that some tests don't pass; that means you've found a bug. Submit the issue with reproduction steps (which you should already have, since you wrote a test with them!). If you like, you can try to fix it, following the [developer](develop) guide.
6. **Submit a pull request (PR)**. Once your tests are passing as intended, and cover the scope of tests you planned to write, commit them, including `Fixed #[issue number]` in your commit message, which will close the issue once merged, and submit a pull request for review.
7. **Revise your tests until approved**. Iterate with the PR reviewer until your pull request is approved and merged.

Once you're done, go back to step 1 and write some more tests!

## priorities

Our current priority is [WCAG 2.2](https://www.w3.org/TR/WCAG22/) compliance. Every user interface in the application should comply with every WCAG guideline.

## unit tests

Wordplay uses [vitest](https://vitest.dev/) for unit testing. You don't have to install anything, other than the Wordplay package, since `vitest` is already included in that install.

The basic concept behind vitest is that `.test.ts` contain tests, and it will find them wherever they are in our project, and run them. These tests are scattered throughout `src`, and named to mirror the file that they're testing. If you just search for files ending in `.test.ts`, you can see hundreds of test examples.

To run tests, run `npm run test`, which is a command defined in `package.json`. It will watch for changes and re-run tests whose dependencies have changed, so testing is fast and incremental.

Writing a test just involves either adding tests to an existing `.test.ts` file or creating a new `.test.ts` file and adding tests to it.

You can read more about [automated testing](https://www.atlassian.com/continuous-delivery/software-testing/automated-testing#:~:text=What%20is%20automated%20testing%3F,include%20automated%20testing%20from%20inception.) and about [vitest](https://vitest.dev/guide/) to start contributing automated unit tests. (I'm not going to write a tutorial here, since there are already hundreds of tutorials on the web).

## end-to-end tests

We use [Playwright](https://playwright.dev/) for automating tests of the user experience. These are typically called "end-to-end" tests, in that they test the full user experience, and all the code involved in it. These tests, unlike unit tests, aren't a simple series of raw inputs and verified outputs, but rather a series of user interactions and some expected output provided to the user.

Playwright essentially runs these tests in real Chromium, Firefox, and WebKit browser engines, helping to find cross-browser issues.

All end-to-end tests are stored in `/tests` and must end with the extension `test.ts` to be recognized by Playwright as tests. Write new ones there, and ensure that new files you create have some coherent scope of functionality that they're testing.

Learn Playwright by reading it's [getting started](https://playwright.dev/docs/writing-tests) guide, and also its [best practices](https://playwright.dev/docs/best-practices) guide. You can also review the tests that have already been written in `/tests` as examples.

To run tests, use `npm run end2end`, which will run all of the Playwright tests. This is also run when a pull request on main is submitted, or a branch is merged into main. See the docs for how to run specific tests.

As with unit testing, our goal is coverage of all possible inputs. But rather than think about inputs to low-level functions, for end-to-end tests, coverage is about UX coverage: we want tests that cover everything a creator can do on the platform.

Writing end-to-end tests has its own challenges, often stemming from re-creating an environment that mimics someone actually using a browser. Playwright has _a lot_ of features to make this possible. Don't try to get creative; lean hard on it's API, as they've probably thought of your use case before. And there are many people on the web who used it to verify web apps.

## Manual testing

If you truly can't write an automated test for something, then you can write a manual test. This is like unit or end-to-end tests, but a natural language description of a sequence of inputs and expected outputs. Because people run these tests rather than a computer, they need to be as unambiguous as possible.

The major downside of manual testing is that it's not repeatable: every time Wordplay's implementation changes, you have to do all of that clicking and typing again, in the exact same order, to see if things still work. So we generally want to avoid relying on manual testing alone.

To write a manual test, create a branch for your test(s), create a `.md` text file in `tests/manual/` in the main repository, and follow the template in the `README.md` file in that folder.