We use [Firebase](https://firebase.google.com/), a set of Google services, for our backend. It's what stores creator accounts, projects, and galleries.

Most of Wordplay runs on your computer without Firebase at all, so most contributors never have to think about it. There are a few cases where you do, and they're covered below.

# Our two Firebase projects

There are two separate Firebase projects. They have their own databases, their own accounts, and their own files; nothing crosses between them.

* **Production** is the real one, behind [wordplay.dev](https://wordplay.dev). Real creators, real projects, real email.
* **The test project** is a copy for trying things out, behind [test.wordplay.dev](https://test.wordplay.dev). Nothing there belongs to anyone, so it is safe to break.

There is also the emulator, described next, which is a third stand-in running on your own computer. Reach for it first whenever it can answer your question: it is faster, it needs no permissions, and it cannot affect anybody else.

# Using the emulator

The **emulator** is a stand-in for Firebase that runs entirely on your own computer. It lets you try out anything that needs an account or a database — logging in, saving projects, galleries, sharing — without touching real people's data. It's also what our end-to-end tests run against.

- [ ] First, install the Firebase command line tools and Java, following the [setup](setup#if-youll-work-with-accounts-galleries-or-end-to-end-tests) instructions. The emulator won't start without both.
- [ ] In a terminal, in your copy of the Wordplay repository, type `npm run emu`. This starts the emulator and fills it with some example data to work with. Leave this terminal running.
- [ ] In a second terminal, type `npm run dev` to start Wordplay itself, then open the URL it prints. Wordplay will now talk to the emulator instead of the real Firebase.

To stop the emulator, return to its terminal and press `Ctrl+C`.

Almost everything behaves as it does on the live website, with two differences worth knowing:

* **Logging in is different.** You won't get a real email; the emulator shows you the sign-in links it would have sent.
* **Data doesn't last.** Everything you create lives only in the emulator, and much of it disappears when you stop it. That's the point — you can experiment freely.

If you get stuck, write in the #contributors channel on Discord.

# Running tests that need the emulator

Two of our test commands start the emulator for you, so you don't need `npm run emu` running first — but you do need the Firebase tools and Java installed:

* `npm run end2end` runs our end-to-end tests, which drive a real browser through the application. See [verify](verify) for what these are and how to write them.
* `npm run test:rules` runs the tests for our database security rules, which decide who is allowed to read and write what.

# Backups

Our production database is backed up, and the test project is not. See [backups](backups) for what's protected and where the recovery instructions live.

# Putting new versions online

Wordplay has two branches that matter here, and each one feeds one site:

* **`dev` feeds the test site, test.wordplay.dev.** Every pull request is merged into `dev`, and every merge updates the test site a few minutes later. So the test site always shows what the *next* release will look like.
* **`main` feeds wordplay.dev.** It changes only when a maintainer makes a release (see [maintain](maintain#releasing)). A GitHub Action named "Verify and deploy to Firebase" then publishes it.

This means **a merged pull request is not live yet.** It is on the test site, and it reaches wordplay.dev in the next release. If you want to watch either deploy happen, open the repository on GitHub and choose the **Actions** tab; each run shows its steps as they finish.

# Using the test site

Most questions are best answered by the emulator on your own computer. A few cannot be, because they depend on things that only exist once a site is really on the internet:

* whether a real browser passes the automated check we use to keep bots from creating accounts
* whether email actually arrives
* whether our database security rules behave for a really signed-in account
* whether pages that are assembled by the server, such as link previews, come out right

Those are what the test site is for.

## Deploying a branch to it

The test site already follows `dev`, so most of the time there is nothing to do. When you want to try a branch that hasn't been merged yet, and you are a maintainer, the friendliest way is through GitHub in your browser:

- [ ] Open the repository on GitHub and choose the **Actions** tab.
- [ ] In the list on the left, choose **Deploy to Firebase dev**.
- [ ] Press **Run workflow**. You can pick any branch here, which is what makes it useful for trying a change before it is merged.
- [ ] Choose what to deploy, then press the green **Run workflow** button. It takes about five minutes.

The "what to deploy" choice is there to save time. **everything** is the right answer unless you know otherwise; **hosting** publishes only the website itself, which is quicker when your change is only to what people see.

If you prefer the terminal and have [GitHub's `gh` command](https://cli.github.com) installed, the same thing is:

```
gh workflow run deploy-dev.yml --ref your-branch-name
```

Two things to know before you use it:

* **The test site is shared.** Deploying replaces what is there for everyone, so say so in #contributors if somebody else might be relying on it. Your branch also only stays there until the next merge into `dev`, which puts `dev` back.
* **Some scheduled jobs deliberately do nothing there.** Jobs that reach outside the project — commenting on GitHub issues, sending digest email — are written to run only in production, so that having a second copy of Wordplay cannot double up on what production already does. You can still trigger those by hand on the test site when you want to watch them work.

## Deploying from your own computer

There are also `npm run stage` and `npm run deploy:prod-local` scripts, which deploy from your computer to the test site and to production. They are for emergencies only: a release should always go through a release pull request, so that a person reviews it and the tests run on it. (`npm run release` is something else: it starts a release, as [maintain](maintain#releasing) describes.) A deploy from your own computer runs with your own permissions, which are broader than the ones the automated deploy uses, so it can quietly succeed at something the real deploy would fail at — which is exactly how the test site drifted out of step with production before.
