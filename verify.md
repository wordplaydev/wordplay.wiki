> [!NOTE]
Please read the instructions below carefully and return to them regularly to ensure you follow our process.

Verification is about ensuring that Wordplay works as intended. Your goal in this role is to write automated unit and end-to-end tests that help us know when something is broken and run manual tests that can't be automated. Success in this role means 1) writing automated tests, 2) finding and reporting defects in high-quality issues, and 3) helping fix defects. Verification is essential to our project's success because teachers and students won't use it if things are broken!

Start by ensuring you've completed the local [setup](setup) instructions.

Here's our verification process.

# Choose what to verify

Our current verification priorities are:

* [WCAG 2.2](https://www.w3.org/TR/WCAG22/) Level AA compliance. Every user interface in the application should comply with every WCAG guideline. This is not just a goal — it's enforced automatically, as described in the accessibility section below.
* Performance. Wordplay should be reasonably performant, even on older devices and slow internet connections.

Based on the priorities above, discuss with maintainers and the rest of the verification contributors where to focus your verification efforts. Identify a specific functionality to test, either at the _unit_ level (e.g., a particular function or component in the implementation) or at the _end-to-end_ level (a specific case of use that a creator might follow that we want to ensure works). Work with your manager to coordinate with others and avoid duplicating work. Think of yourself as part of a larger testing team.

# Examine existing tests

For the functionality you've chosen, identify any existing tests. Unit or end-to-end tests:

* Our unit tests end with the `.test.ts` extension and live next to the code they test, scattered throughout `src`.
* Our end-to-end tests live in `tests/end2end` and end with the `.spec.ts` extension.

Based on these, identify some important but not yet tested aspects of the unit or activity. 

# Create an issue

First, search the GitHub issues to verify that there isn't an existing issue for the verifications needed. If you find one and it's not assigned, you can assign it yourself. If contributors are already assigned, comment on the issue and ask if you can join the team and help.

If you don't find an issue, create a `defect` issue to represent the set of tests you want to write. Describe the functionality that has not yet been tested and the unit's scope or end-to-end tests you want to build. Assign yourself to the issue and any other collaborators you're working with.

# Set up a draft pull request for the issue

Please follow the [pull request](pull-requests) instructions to get ready to work on the issue.

# Design a test

For unit tests, that means identifying a set of inputs into a function that executes some aspect of the function that no test has yet done and identifying the intended output of that function. You don't need to write any code to design your test; you only need to specify inputs and outputs that should be expected when evaluating a particular function.

An end-to-end test identifies a series of user inputs to the application and a set of expected outputs at particular times that indicate that the application is or isn't working correctly. As with unit tests, you don't need to write any code to design a test; you need to decide the sequence of inputs a user would provide and the output you'd expect to be true.

> [!NOTE]
It's essential to think of test design as a different activity than test implementation so that you don't let implementation challenges bias what we choose to test.

# Implement tests

Create a branch of `dev` representing the tests you want to write. Ensure you're running the `npm run test` in a terminal to monitor test passes and failures. Running end-to-end tests is a bit slower, so you'll want to manually run those with `npm run end2end`.

## Unit tests

Wordplay uses [vitest](https://vitest.dev/) for unit testing. You don't have to install anything other than the Wordplay package since `test` is already included in that install.

The basic concept behind the test is that `.test.ts` contains tests, and it will find them wherever they are in our project and run them. These tests are scattered throughout `src` and named to mirror the file they're testing. You can see hundreds of test examples if you search for files ending in `.test.ts`.

To run tests, run `npm run test,` a command defined in package.json. It will watch for changes and re-run tests whose dependencies have changed, so testing is fast and incremental.

Writing a test involves adding tests to an existing `.test.ts` file or creating a new `.test.ts` file and adding tests.

You can read more about [automated testing](https://www.atlassian.com/continuous-delivery/software-testing/automated-testing#:~:text=What%20is%20automated%20testing%3F,include%20automated%20testing%20from%20inception.) and about [vitest](https://vitest.dev/guide/) to start contributing automated unit tests. (I won't write a tutorial here since there are hundreds of tutorials on the web).

## End-to-end tests

We use [Playwright](https://playwright.dev/) to automate user experience tests. These are typically called "end-to-end" tests because they test the full user experience and all the code involved in it. Unlike unit tests, these tests aren't a simple series of raw inputs and verified outputs but rather a series of user interactions and some expected output provided to the user.

All end-to-end tests live in the `tests/end2end` folder and must end with the extension `.spec.ts` to be recognized by Playwright as tests. Write new ones there, and give each file a coherent scope of functionality that it's testing. There are dozens of existing ones to read as examples.

Playwright can drive several different browser engines. We currently run them in two:

* **Chromium** (the engine behind Chrome and Edge) runs on every pull request. This is the one your work has to pass. A pull request that changes only prose documents, like `ARCHITECTURE.md`, skips it, since there's nothing for a browser to check. The unit tests still run.
* The same suite runs once more on each release pull request into `main`, with one difference: there, every language must be fully translated. On a pull request into `dev`, an untranslated string is only a warning, because the release translates it. A missing string is an error everywhere, since it crashes the page in that language.
* **WebKit** (the engine behind Safari) runs overnight rather than on pull requests, because it's slow and flaky enough that it would block everyone's work. Safari-specific bugs therefore turn up the next morning rather than in your PR.

There's no Firefox run today. If you find a Firefox-specific bug, report it as an issue.

Learn Playwright by reading its [getting started](https://playwright.dev/docs/writing-tests) guide and its [best practices](https://playwright.dev/docs/best-practices) guide.

**Before you can run them**, you need the Firebase command line tools and Java installed, because these tests run against a local stand-in for our database. See the [setup](setup#if-youll-work-with-accounts-galleries-or-end-to-end-tests) instructions if you haven't done that yet.

To run them, use `npm run end2end`. This builds Wordplay, starts the emulator, and runs every Playwright test, so it takes several minutes — much longer than the unit tests. Playwright's docs explain how to run just one file or one test while you're working, which you'll want to do.

## Database rules tests

Our database has **security rules** that decide who is allowed to read and write what — for example, that you can edit your own projects but not someone else's. These have their own tests, run with `npm run test:rules`. They also need the Firebase tools and Java. If you change anything about who can access what, these are the tests that need to grow.

## Accessibility tests

Accessibility isn't only a priority here, it's a gate: a pull request that introduces an accessibility violation fails automatically and can't be merged. Four kinds of check enforce that, and it's worth knowing which one will catch what.

* **Automated scans.** `tests/end2end/accessibility.spec.ts` and `accessibility-authed.spec.ts` run a tool called [axe](https://github.com/dequelabs/axe-core) over every page of the application, in both light and dark color schemes, checking it against the WCAG 2.2 Level AA rules. *Any* violation fails the build. If you add a new page to Wordplay, you must add it to the list of pages these scan, and give it a page title. The `/design` page is also scanned under every season, in both schemes, because seasons change the colors of everything. (The test suite runs in the UTC time zone, which isn't a place, so no other test sees a season.)
* **Keyboard and structure.** `keyboard-navigation.spec.ts` checks that everything is reachable and operable with a keyboard alone, and `aria-snapshots.spec.ts` checks the structure a screen reader sees.
* **Announcements.** `announcer.spec.ts` checks that the app's spoken announcements actually reach a screen reader.
* **Compiler warnings.** Our type checker runs with accessibility warnings treated as errors, so many problems are caught before you even run a test.

What automation *can't* check is whether the result actually makes sense to a person using a screen reader. That still requires someone turning on VoiceOver or NVDA and trying it, which is some of the most valuable verification work in this project.

[ACCESSIBILITY.md](https://github.com/wordplaydev/wordplay/blob/main/ACCESSIBILITY.md) is the page we give the public: what we test, where to find the barriers we know about, and how to report one. If you find a new barrier, file it with the [accessibility barrier form](https://github.com/wordplaydev/wordplay/issues/new?template=accessibility.yml).

As with unit testing, our goal is coverage of all possible inputs. But rather than think about inputs to low-level functions, for end-to-end tests, coverage is about UX coverage: we want tests that cover everything a creator can do on the platform.

Writing end-to-end tests has its challenges, often stemming from re-creating an environment that mimics someone using a browser. The playwright has a lot of features to make this possible. Don't try to get creative; lean hard on its API, as they've probably thought of your use case before. Many people on the web have used it to verify web apps.

## Manual Tests

If you genuinely can't write an automated test for something, you can write a manual one. This is like unit or end-to-end tests but a natural language description of a sequence of inputs and expected outputs because people run these tests rather than a computer need to be as unambiguous as possible.

The major downside of manual testing is that it's not repeatable: every time Wordplay's implementation changes, you have to do all that clicking and typing again, in the same order, to see if things still work. So, we generally want to avoid relying on manual testing alone.

To write a manual test, create a branch for your test(s), create a `.md` text file in `tests/manual/` in the central repository, and follow the template in the `README.md` file in that folder.

A few manual tests can't be run on your own computer at all, because what they check only exists once a site is really on the internet — whether email actually arrives, for example, or whether a real browser passes the check that keeps bots from creating accounts. Those are run against our test site instead; the [Firebase](Firebase#using-the-test-site) page explains what it is and how a maintainer puts a branch on it.

# Fix bugs

If your tests are successful, they may reveal bugs. Your job is to diagnose and fix them, per the [develop](develop) role guidelines. Please help if you get stuck debugging them or need more knowledge about how Wordplay is architected to identify a fix.

# Submit your pull request (PR)

Once your tests pass as intended and cover the scope of tests you planned to write, commit them, including `Fixed #[issue number]` in your commit message. Once merged, this will close the issue. Then, submit a pull request for review.

Revise your tests until approved. Iterate with the PR reviewer until your pull request is approved and merged.

Once you're done, go write more tests!