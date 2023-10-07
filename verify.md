Thanks for helping verify that Wordplay works as intended!

# Manual testing

The easiest way to verify that Wordplay works is to use it. If you find something broken, identify reproduction steps for it and report it as an issue.

The major downside of manual testing is that it's not repeatable: every time Wordplay's implementation changes, you have to do all of that clicking and typing again, in the exact same order, to see if things still work. So we generally want to avoid relying on manual testing alone.

# Unit tests

A unit test is an automated test that verifies that a specific small "unit" of functionality is working. For example, imagine testing a single function that takes some inputs and produces some outputs. A unit test would verify that a specific set of inputs produce the correct output; we might need many unit tests to verify that a single function is correct for many possible inputs.

Wordplay uses [vitest](https://vitest.dev/) for unit testing. You don't have to install anything, other than the Wordplay package, since vitest is already included in that install.

The basic concept behind vitest is that `.test.ts` contain tests, and it will find them wherever they are in our project, and run them. These tests are scattered throughout `src`, and named to mirror the file that they're testing. If you just search for files ending in `.test.ts`, you can see hundreds of test examples.

To run tests, run `npm run test`, which is a command defined in `package.json`. It will watch for changes and re-run tests whose dependencies have changed, so testing is fast and incremental. 

You can read more about [automated testing](https://www.atlassian.com/continuous-delivery/software-testing/automated-testing#:~:text=What%20is%20automated%20testing%3F,include%20automated%20testing%20from%20inception.) and about [vitest](https://vitest.dev/guide/) to start contributing automated unit tests. (I'm not going to write a tutorial here, since there are already hundreds of tutorials on the web).

Writing good tests involves good coverage; contributing tests means writing tests that increase our coverage of untested aspects of the platform. Our footprint is relatively large, so we don't yet track coverage in a systematic way, so for now, here's the process you should follow for contributing tests:

1. Find components that do not have test files at all, especially ones that have a large number of dependencies, such as the core programming language and runtime.
1. Create an issue for the test you'd like to make and Amy will assign it to you.
2. Once you've found a good area of focus, create a branch off of `main` to represent the tests you want to write.
3. Create test files where they don't exist
4. Write tests that attempt to cover all possible ways the component might execute. Wordplay is generally written functionally with immutable data structures, so it should be relatively straightforward to write tests without having to worry about setting up any other state.
5. As you write tests, you may find defects. Congratulations, you're in the best position to fix them! If you see the issue, go ahead and commit fixes. But you may also need to coordinate with others on the right fix, and optionally submit an issue if it's a particularly hard defect.
6. Once you have a collection of tests you're happy with (and that all pass, obviously), submit a pull request for merging into `dev`. Iterate with the reviewer on your tests until they're satisfied.
7. Delete your branch (and fork, if you made one).

Once you're done, go back to step 1 and pick another area to test!

Along the way, you may wonder if your work is of value; after all, there are an infinite number of tests we could write, and not all will catch bugs. The best way to think about it is this: even if all the tests you write pass correctly, and you don't find any defects, the tests you're writing may _prevent_ defects in the future, when we change things. That's the value you're providing.

# End-to-end tests

We use [Playwright](https://playwright.dev/) for automating tests of the user experience. These are typically called "end-to-end" tests, in that they test the full user experience, and all the code involved in it. These tests, unlike unit tests, aren't a simple series of raw inputs and verified outputs, but rather a series of user interactions and some expected output provided to the user.

Playwright essentially runs these tests in real Chromium, Firefox, and WebKit browser engines, helping to find cross-browser issues.

All end-to-end tests are stored in `/tests`. Write new ones there, and ensure that new files you create have some coherent scope of functionality that they're testing.

Learn Playwright by reading it's [getting started](https://playwright.dev/docs/writing-tests) guide, and also its [best practices](https://playwright.dev/docs/best-practices) guide. You can also review the tests that have already been written in `/tests` as examples.

To run tests, use `npm run end2end`, which will run all of the Playwright tests. This is also run when a pull request on main is submitted, or a branch is merged into main. See the docs for how to run specific tests.

As with unit testing, our goal is coverage of all possible inputs. But rather than think about inputs to low-level functions, for end-to-end tests, coverage is about UX coverage: we want tests that cover everything a creator can do on the platform.

Writing end-to-end tests has its own challenges, often stemming from re-creating an environment that mimics someone actually using a browser. Playwright has _a lot_ of features to make this possible. Don't try to get creative; lean hard on it's API, as they've probably thought of your use case before. And there are many people on the web who used it to verify web apps.