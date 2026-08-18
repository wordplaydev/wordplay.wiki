We use [Firebase](https://firebase.google.com/), a set of Google services, for our backend. It's what stores creator accounts, projects, and galleries.

Most of Wordplay runs on your computer without Firebase at all, so most contributors never have to think about it. There are a few cases where you do, and they're covered below.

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

Our production database is backed up, and dev is not. See [backups](backups) for what's protected and where the recovery instructions live.

# Releasing

We have a few `npm` scripts in `package.json` for putting new versions of Wordplay online: `npm run stage` publishes to our development site, and `npm run release` publishes to [wordplay.dev](https://wordplay.dev). These require permission to access our Firebase projects, which is restricted to maintainers, so you won't be able to run them (and shouldn't need to). We'll add more documentation on these as necessary.
