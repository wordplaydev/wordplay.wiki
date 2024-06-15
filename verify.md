> [!NOTE]
Read the instructions below carefully, and return to them regularly to ensure that you're following our process.

First, follow the [setup](setup) instructions for development.

Verification is about ensuring that Wordplay works as intended. Your goal in this role is to write automated unit and end-to-end tests that help us know when something is broken, as well as run manual tests that can't be automated. Success in this role means 1) writing automated tests, 2) finding and reporting defects in high quality issues, and 3) helping successfully fix defects. Verification is essential to our project's success, because if things are broken, teachers and students won't use it!

Here's our verification process.

# Choose what to verify

Our current verification priorities are:

* [WCAG 2.2](https://www.w3.org/TR/WCAG22/) compliance. Every user interface in the application should comply with every WCAG guideline.
* Performance. Wordplay should be reasonably performant, even on older devices and slow internet connections.

Based on the priorities above, and discussion with your manager and the rest of the verification team, decide where to focus your verification efforts. Identify a specific piece of functionality to test, either at the _unit_ level (e.g. a particular function or component in the implementation) or at the _end-to-end_ level (a particular use case that a creator might follow that we want to make sure works). Work with your manager to coordinate with others and avoid duplicating work. Think of yourself as part of a larger testing team.

# Examine existing tests

For the functionality you've chosen, identify any existing tests. Unit or end-to-end tests:

* Our unit tests end with the `.test.ts` extension in the repository. 
* Our end-to-end tests our stored in `/tests` and end with the `.spec.ts` extension. 

Based on these, identify some aspect of the unit or activity that is important but not yet tested. 

# Create an issue

First, verify that there isn't an existing issue for the verifications needed by searching the GitHub issues. If you find one, and it's not assigned, you can assign yourself. If contributors are already assigned, comment on the issue and ask if you can join the team and help.

If you don't find an issue, create an issue to represent the set of tests that you want to write, labeling it a `defect`. Describe the functionality that is not yet tested and the scope of unit or end-to-end tests that you want to build. Assign yourself to the issue, and any other collaborators you're working with.

# Set up a draft pull request for the issue

To prepare to work on the issue, follow the [pull request](pull-request) instructions.

# Design a test

For unit tests, that means identifying a set of inputs into a function that execute some aspect of the function that no test does yet, and identifying the intended output of that function. You don't need to write any code to design your test; all you really need to do is identify inputs and outputs that should be expected when evaluating a particular function.

For an end-to-end test identifies a series of user inputs to the application, and a set of expected outputs at particular times that would indicate that the application is or isn't working properly. As with unit tests, you don't need to write any code to design a test; you just need to decide the sequence of inputs a user would provide and the output you'd expect to be true.

> [!NOTE]
It's important to think of test design as a different activity than test implementation, so that you don't let implementation challenges bias what we choose to test.

# Implement tests

Create a branch off of `main` to represent the tests you want to write. Make sure you're running `npm run test` in a terminal, so you can monitor test passes and failures. Running end-to-end tests is a bit slower, so you'll want to run those with `npm run end2end` manually.

## Unit tests

Wordplay uses [vitest](https://vitest.dev/) for unit testing. You don't have to install anything, other than the Wordplay package, since `vitest` is already included in that install.

The basic concept behind vitest is that `.test.ts` contain tests, and it will find them wherever they are in our project, and run them. These tests are scattered throughout `src`, and named to mirror the file that they're testing. If you just search for files ending in `.test.ts`, you can see hundreds of test examples.

To run tests, run `npm run test`, which is a command defined in `package.json`. It will watch for changes and re-run tests whose dependencies have changed, so testing is fast and incremental.

Writing a test just involves either adding tests to an existing `.test.ts` file or creating a new `.test.ts` file and adding tests to it.

You can read more about [automated testing](https://www.atlassian.com/continuous-delivery/software-testing/automated-testing#:~:text=What%20is%20automated%20testing%3F,include%20automated%20testing%20from%20inception.) and about [vitest](https://vitest.dev/guide/) to start contributing automated unit tests. (I'm not going to write a tutorial here, since there are already hundreds of tutorials on the web).

## End-to-end tests

We use [Playwright](https://playwright.dev/) for automating tests of the user experience. These are typically called "end-to-end" tests, in that they test the full user experience, and all the code involved in it. These tests, unlike unit tests, aren't a simple series of raw inputs and verified outputs, but rather a series of user interactions and some expected output provided to the user.

Playwright essentially runs these tests in real Chromium, Firefox, and WebKit browser engines, helping to find cross-browser issues.

All end-to-end tests are stored in `/tests` and must end with the extension `test.ts` to be recognized by Playwright as tests. Write new ones there, and ensure that new files you create have some coherent scope of functionality that they're testing.

Learn Playwright by reading it's [getting started](https://playwright.dev/docs/writing-tests) guide, and also its [best practices](https://playwright.dev/docs/best-practices) guide. You can also review the tests that have already been written in `/tests` as examples.

To run tests, use `npm run end2end`, which will run all of the Playwright tests. This is also run when a pull request on main is submitted, or a branch is merged into main. See the docs for how to run specific tests.

As with unit testing, our goal is coverage of all possible inputs. But rather than think about inputs to low-level functions, for end-to-end tests, coverage is about UX coverage: we want tests that cover everything a creator can do on the platform.

Writing end-to-end tests has its own challenges, often stemming from re-creating an environment that mimics someone actually using a browser. Playwright has _a lot_ of features to make this possible. Don't try to get creative; lean hard on it's API, as they've probably thought of your use case before. And there are many people on the web who used it to verify web apps.

## Manual Tests

If you truly can't write an automated test for something, then you can write a manual test. This is like unit or end-to-end tests, but a natural language description of a sequence of inputs and expected outputs. Because people run these tests rather than a computer, they need to be as unambiguous as possible.

The major downside of manual testing is that it's not repeatable: every time Wordplay's implementation changes, you have to do all of that clicking and typing again, in the exact same order, to see if things still work. So we generally want to avoid relying on manual testing alone.

To write a manual test, create a branch for your test(s), create a `.md` text file in `tests/manual/` in the main repository, and follow the template in the `README.md` file in that folder.

# Fix bugs

If your tests are successful, they may reveal bugs. Your job is to diagnose and fix them. Seek help if you get stuck debugging them or need more knowledge about how Wordplay is architected to identify a fix.

# Submit your pull request (PR)

Once your tests are passing as intended, and cover the scope of tests you planned to write, commit them, including `Fixed #[issue number]` in your commit message, which will close the issue once merged, and submit a pull request for review.

Revise your tests until approved. Iterate with the PR reviewer until your pull request is approved and merged.

Once you're done, go back to step 1 and write some more tests!