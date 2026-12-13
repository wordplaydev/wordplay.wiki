We're so excited to have your help curating great examples! Curators have the overall responsibility of creating content and culture to help our community thrive. You'll have three jobs, described below.

A major part of this role is becoming knowledgeable about how to write programs in Wordplay. This knowledge will help you create examples, answer others' questions about the language, and evaluate the content that others create for content violations. Learning a new programming language takes time, so don't worry if you don't understand it right away!

# Create "how to" content

Wordplay has a section of it's documentation called "how to", which contains a collection of content for how to do things with its language and APIs. Each of these how to guides should be more than just explaining a single language construct or API, but less than a full example project. Think of these as little reusable, adaptable design patterns for achieving behaviors that creators want to make.

To make one:

- [ ] Make sure there isn't an 'how to' for the design pattern already
- [ ] Create a file in `static/locales/en-US/how` (or any other locale if you want to create a locale-specific example). You'll need to choose a unique identifier for it.
- [ ] Add that identifier to `HowTo.ts`, which has an object that should contain the ID. Specify a valid category for the design pattern.
- [ ] Write the how to document in your text file. The first line should be a title, the last line one more or related how to IDs (at least one is required), and everything else in between should be Wordplay markdown syntax. Follow the other examples for the tone and content.
- [ ] When you want feedback, submit a draft pull request and we can iterate on it until the content is ready. You don't need to translate it into other languages: until the next release translates it, readers of other languages see your English version.

# Create examples

We want to create rich Wordplay examples that inspire students to create their own projects. Your goal is to create interesting examples that illustrate design patterns, functionality, and ideas not yet illustrated on the platform. This means becoming an expert on the Wordplay programming language and platform.

Creating performances entails:

- [ ] Think of something you'd like to make, alone or with others, and create a GitHub `improvement` issue describing what you'd like to make. If you can't think of something, check for issues with the label `example` for ideas to work on.
- [ ] Request to be assigned the issue.
- [ ] Add the `needs design` label and draft your design concept for the example. 
- [ ] Tag a [maintainer](maintain) when you're ready for design review.
- [ ] Implement, document, and debug it! The best way to do this is to use [wordplay.dev](https://wordplay.dev), as any other creator would. This is also a good way for us to regularly test the experience of using Wordplay. As you work, file any issues for defects or improvement ideas you find. (You're in the best position to tell us what could be improved).
- [ ] When you have a prototype, make it public and post a link to it in #curate on Discord. Get feedback from the community and improve it!
- [ ] Make sure your project has a name, that each of its source files has a reasonable name, and that it has language tags in at least one one language.
- [ ] Comment functions, structures, and names using the `\`\`` syntax, explaining how each line works so that newcomers can use your example to learn.
- [ ] When you think it's ready for sharing, find or create a gallery in which to share it. We can create new public galleries for everyone's work. Note that making a gallery public is a *request*: a moderator reads it first, and it only appears on the [galleries page](https://wordplay.dev/galleries) once they approve it. Your gallery page tells you whether it's waiting, approved, or turned down, and you get a notification when that changes.

After you're done sharing your project, your last step is to archive it in the GitHub repository. We do this primarily to gather test cases: we analyze all example projects as part of our verification step, and so if someone introduces a defect that breaks your project, this is how we'll know. To archive it:

- [ ] **Set up your computer.** Complete the [setup](setup) steps, which install everything you need and give you your own copy of the repository to work in.
- [ ] **Make a branch.** Following the [pull request](pull-requests) instructions, create a branch off `dev` to hold your example. Name it with the issue number and a short description, like `234-playful-example`.
- [ ] **Look at an existing example first.** Open the folder `static/examples` in VS Code and open any file in it, such as `AnimatedName.wp`. Reading one before you write one is the fastest way to see the format. A `.wp` example file has three parts, in this order:
    - An optional first line holding a **single character** (an emoji or letter) used as the project's preview image in galleries. If you skip it, Wordplay generates a preview by running your project instead.
    - The **project name**, which can be written in several languages.
    - The **source files** of the project and their code.
- [ ] **Give your project a description.** The first source file has to start with a one-sentence description of the project, written between two `¶` marks, like `¶A row of dots that glow with your microphone's volume.¶`. Galleries show its first sentence under your project's preview, and a check will fail without it. Leave a **blank line** between that description and the first line of code: a description written right above a line of code describes that line instead of the whole project, which is usually what you want further down the file, but not here.
- [ ] **Copy your project out of the browser.** On [wordplay.dev](https://wordplay.dev), open your project and copy the code out of each source file. Create a new file in `static/examples` named after your project with no spaces, ending in `.wp` (for example, `PlayfulExample.wp`), and paste your project into it, following the structure you saw above.
- [ ] **Register your example.** A file in `static/examples` does nothing until it's listed. Open `src/examples/examples.ts` and find the `createGallery(...)` calls. Each one is a gallery (`Games`, `Visualizations`, `Motion`, `Music`, `AV`, `Stories`, `Tools`) followed by a list of example names. Add your file's name **without the `.wp`** to whichever list fits your project best. If you skip this step, your example won't appear anywhere and won't be tested.
- [ ] **Check that it works.** Run `npm run dev` in a terminal, open the URL it prints, and visit the gallery you added your example to. You should see it there, and it should run.
- [ ] **Submit it.** Commit your example to your branch and submit a pull request, proposing to merge it into `dev`. We'll review it and give feedback, and we'll go back and forth until it's ready to merge. The [pull request](pull-requests) page walks through how to do this.

# Moderate content

In addition to creating content, your job is also to moderate content.

When creators create projects, they can make them public or put them in public galleries. When they do so, they promise to ensure that it follows our content moderation guidelines. (You can see our guidelines in the `Rights` page, or in the sharing dialog for a project or gallery). Until a project is moderated, it will show a content warning dialog.

Moderation involves going to the [moderate page](https://wordplay.dev/moderate), which will show unmoderated public content. Review the content and decide whether it violates any of the content moderation guidelines, then submit, and you'll see the next unmoderated project. We don't yet have any procedures for doing this work regularly, so reach out to Amy to help set some up.

The moderate page has two queues, and a switch at the top to move between them: **projects**, described below, and **galleries**, described further down.

Two things affect the order you'll see projects in, and what your decision does.

**Reported content comes first.** Anyone with an account can press the report button on a public project to ask for it to be looked at. When there is a report waiting, the moderate page shows that project before anything else, and tells you it was reported. Nobody but a moderator can see reports, and they're marked as handled as soon as you decide — whichever way you decide.

**A decision can carry a warning.** If you check any of the guidelines, the project stops being public, and you'll be asked whether to warn the creator. Warning them is the default, and the page tells you which warning this would be for that person before you confirm it. Leave it unchecked when the content broke a rule but a warning isn't warranted — a young creator who clearly didn't understand, say.

Warnings add up. After three, that creator can still make projects and still share them with people they choose, but they can no longer make anything public, and anything they had already made public is taken down. That's a real consequence for a real person, so take the warning checkbox seriously, and skip anything you're unsure about — skipping costs nothing and the project stays in the queue.

If someone writes in asking for their public sharing back, that goes to Amy for now.

## Approving public galleries

A gallery being public is its curator asking to be listed on the [galleries page](https://wordplay.dev/galleries) — it isn't listed until a moderator says yes. The **galleries** queue on the moderate page shows the ones that are waiting, along with the projects each one holds.

You're deciding two different things, and they have different consequences.

**Is it finished enough to show everyone?** This is the main question, and it isn't about rules. A half-built gallery with one unfinished project in it isn't ready, and "don't list it" is the right answer without checking any guideline. The gallery stays exactly where it was — its curator can still open it and still share the link — it just doesn't appear on the galleries page. They can keep working and make it public again to ask a second time.

**Does it break a rule?** If you check any of the guidelines, the gallery also stops being public, so the link stops working for anyone who isn't in it. Check a guideline only when a rule was actually broken; the curator sees which one you checked, in the same words the guidelines use.

Approving isn't permanent, in either direction. An approved gallery comes back to this queue on its own whenever its curator renames it, rewrites its description, or adds or removes a project or a character — an approval is of what the gallery was, not of whatever it becomes. And you can take a listed gallery down at any time, for any reason; the galleries page says so.

## Reviewing characters

A gallery can hold **characters** — the little drawings creators make on the [characters page](https://wordplay.dev/characters) — as well as projects. Anyone in a gallery can see the characters shared there, use one in their own project by copying its reference, or make their own version of it.

That means a character can be seen by a whole class, or by everyone if the gallery is public, so anyone who can see one can ask for it to be reviewed with the ⚑ button on it. Those requests arrive in the same queue as reported chat messages and how-tos, and the queue shows you the drawing itself rather than its name — a picture has to be looked at.

Who reviews one depends on where it is, the same way it does for everything else. A character shared in a gallery is that gallery's curators' to review; a character its creator made public is also the platform's. A character nobody else can see isn't anyone's to review, so it has no report button at all.

Deciding to remove a character does two things: it stops being public, **and** it comes out of the gallery it was in. That second part matters, because most reported characters were never public in the first place — they were shared with a class — so taking it out of the gallery is the only thing that changes what anyone can see. The character itself stays with its creator, who can change it and share it again.

Galleries don't carry warnings the way projects do. If a gallery is full of content that breaks the rules, moderate the projects in it through the projects queue — that's what counts against a creator.

To get moderator privileges, DM your Wordplay username to Amy in Discord, and she will add you.

# Moderate Discord

We want Discord to be a lively and welcoming place.

* Join the [Discord](https://discord.gg/Jh2Qq9husy)
* Request the `moderator` role so people know your role on the Discord.
* Regularly monitor channels, checking for affirming pro-social behavior and checking for rule violations.
* Identify needs for new channels or other ways for contributors to engage.
* Report any violations to admins.
* Regularly monitor #help-and-feedback, answering questions, gathering clarifications about bugs and enhancements, and when appropriate, alerting the verification team to bugs and enhancements to report to GitHub.
* Update this list of practices to help future moderators