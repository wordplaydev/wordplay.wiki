A **maintainer** is a person who has one or more of the following privileges on the project:

* Assigning people to issues
* Approving pull requests and merging them into the `dev` branch
* Making releases, which is what puts `dev` on wordplay.dev
* Approving designs by removing `needs design` labels and adding the `buildable` label

Maintainers also have the following responsibilities:

* Triaging new issues
* Set project vision
* Form and manage partnerships with organizations on and off campus, including teachers and partner organizations
* Recruiting, hire, onboard, and train other maintainers
* Fundraise for the project to pay for project needs
* Review pull requests to ensure code quality
* Release regularly, so that merged work doesn't wait long to reach creators
* Review design proposals to ensure design quality
* Educate contributors about design, engineering, and other topics necessary for the project's success
* Upholding and enforcing the community code of conduct
* Creating a welcoming community of contributors

Here are the current maintainers:

* Amy Ko `@amyjko`

Do you want to become a maintainer? Find us on Discord in #maintainers and ask us questions!

# Releasing

Merging a pull request puts it on `dev` and on the test site, test.wordplay.dev — not on wordplay.dev. A **release** is what moves everything waiting on `dev` to wordplay.dev, all at once. Nothing does this on its own, so it is a maintainer's job to remember. To help, there is always a draft pull request named **Next release** in the pull request list while anything is waiting. Its title says how much is waiting and for how long. Don't merge it; it's only a reminder.

A release does four things for you:

1. It dates the CHANGELOG's `## Unreleased` section, and picks the next version number. It raises the middle number if anything was added (0.44.1 becomes 0.45.0), and the last number otherwise (0.44.1 becomes 0.44.2).
2. It machine translates everything waiting into every language. This costs money, usually a few dollars, and the pull request says how much.
3. It checks every language for problems.
4. It opens a **release pull request** from a branch named `release` into `main`, describing all of the above.

## Starting a release

The friendliest way is through GitHub in your browser:

- [ ] Open the repository on GitHub and choose the **Actions** tab.
- [ ] In the list on the left, choose **Release**.
- [ ] Press **Run workflow**. Leave the branch set to `dev`.
- [ ] Leave the version bump on **auto** unless you want a different number, then press the green **Run workflow** button. Translation takes a while, from a few minutes to an hour if a lot changed.

If you prefer the terminal and have [GitHub's `gh` command](https://cli.github.com) installed, `npm run release` does the same thing and follows along until the pull request is open. Add `-- --bump minor` (or `patch` or `major`) to choose the number yourself.

If the workflow's translation fails, you can do the same work on your own computer instead with `npm run release -- --local`. This uses your own `ANTHROPIC_API_KEY` to pay for translation, and your own `gh` login to open the pull request. Add `--dry-run` to do everything except push, so you can look first.

## Reviewing and merging the release pull request

You are the last person to see this before creators do, so take it seriously:

- [ ] Read the pull request's description. It lists what ships, what translation cost, and any language problems that need fixing.
- [ ] Look over the translated text in the **Files changed** tab. You can't read every language, but you can spot text left in English, broken code examples and placeholder marks like `$?`.
- [ ] Fix anything that needs it by pushing commits to the `release` branch. The tests run again on every push.
- [ ] When the checks pass, merge it with **Create a merge commit**. Don't choose "Squash and merge": `dev` and `main` have to keep sharing history, or the next release will conflict everywhere.

Merging publishes wordplay.dev. Afterwards, an automated job merges `main` back into `dev`, so the next release starts from what just shipped. If that merge has a conflict it can't resolve on its own, it opens a pull request from `main` into `dev` for you to resolve instead. Another job publishes the release on the repository's [Releases](https://github.com/wordplaydev/wordplay/releases) page, with its changelog notes, so you don't need to make one by hand.

**Urgent fixes go the same way.** Merge the fix into `dev`, then make a release with the **translate** box unchecked, so the run skips buying translations. Anything new then shows in English until the next release translates it. There is only one path to production to keep working.
