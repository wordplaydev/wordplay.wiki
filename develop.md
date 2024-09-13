> [!NOTE]
Please read this page carefully and return to it regularly to ensure you're following our guidelines.

Hello developer! If you're reading this, you want to help fix bugs, build new features, and make Wordplay the best it can be. We're excited to collaborate with you!

# Onboard

Before starting, please read the [contributor](contribute) and complete every step.

Then, run the local development [setup](setup) documentation to configure your environment.

# Learn

There are many things you need to know before you can contribute to the platform:

* HTML ([learn](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML))
* CSS ([learn](https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps))
* Javascript ([learn](https://javascript.info/))
* TypeScript ([learn](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html))
* Svelte/SvelteKit ([learn](https://learn.svelte.dev/tutorial/welcome-to-svelte))
* Git ([learn](https://gitimmersion.com/))

Use the learn links above to ensure you understand the key ideas behind each of those languages and technologies.

Also, you'll need to learn how Wordplay is architected, if you don't mind. To do that, read [ARCHITECTURE.md](https://github.com/amyjko/wordplay/blob/main/ARCHITECTURE.md), which overviews all the significant components in the Wordplay implementation—and critical dependencies. If you're working on a specific part of Wordplay's implementation, just reading the relevant subsections is okay. 

Finally, you'll want to learn the [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow) branching strategy since that is how we organize our work. The gist is that we organize our work around issues. We create a branch for the issue we're working on, and when the branch is ready for production, you'll submit a pull request to merge the branch into our `main` branch for release. (We'll cover this in more detail below.)

Learning all of the above takes time, and that's okay! You've got a whole community of contributors who are here to help. Consider everyone a resource, and use Discord to ask questions to accelerate your learning.

# IDE configuration

Once you feel like you've learned the basics — you don't have to have mastered everything — you'll want to set up your VS Code work environment.

When developing, you should have at least four terminals open, each running a specific command:

* `npm run dev`. This launches Vite, a tool for running Wordplay locally. Changes you make to code are reflected immediately in your browser.
* `npm run check`. This shows you any TypeScript or Svelte errors you've introduced in code globally (not just in the editor in VS Code). Never commit code with any errors.
*mistakes test`. This runs **test**, running all our unit tests on our code. This ensures you know when you've broken something that our tests cover. (You can still break things our tests don't cover, so don't rely on these to thoroughly verify your code!)
* `npm run locales.` This checks the code against our localization rules. You will see warnings about unwritten strings in other locales; that just means the localization team has some work to do. I just wanted to let you know that you want to look for other different* To modify the localization types by adding or changing strings, run `npm run schemas.`

# Choose an issue

Review [available issues](https://github.com/amyjko/wordplay/issues), searching for the ones you want to work on. There are some issue labels you can filter on to find possible issues:

* `buildable`: This label indicates that someone has done approved design work and is ready to develop. Some issues may unintentionally lack this tag; if you spot one, tag Amy in a comment to see if it is buildable.
* `starter`: This label indicates that the issue should be manageable relative to other topics. 
Problems for issues without assignees. If you find an issue cited that does have assignees, you can find them in Discord and ask if you can collaborate with them.

> [!IMPORTANT]
If an issue is labeled `needs design`, ,`'s not ready to build, so if you want to work on it, you should find a designer to collaborate with or act as its designer

Once. I've found an issue, commented on it, and am tagging a [maintainer](maintain) to request that it be assigned so everyone knows you're the point of contact for it. In your comment, include your plans so people know that you've chosen it.

# Understand the issue

Please take a look at the current behavior and the issue text. Does it need elaboration, minimal reproduction steps, or design work? Could you ensure everything aligns with the issue templates by adding any necessary information to the main description of the issue? (Only use comments to discuss the issue, treating the description as the latest conversation summary.)

You can learn what code is relevant to the issue. Tagging Amy in a comment is the best way to understand this until more contributors know the code base. She can give you a list of the relevant files and explain how they work.

> [!NOTE]
It's important to fully understand how everything is built _before_ you start writing code. This is the only way to ensurt your design is consistent with the existing architecture.

# Set up a draft pull request for the issue

Follow the [pull request](pull requests) instructions to prepare to work on the issue.

# Test

If there is no automated test that verifies the defect is repaired, or you're adding a new feature, attempt to write at least one test to help you track whether your code is working. You may need to write multiple to express its requirements if it's a new feature. See [verification](verify) for guidance on writing tests.

# Code

Fix the defect or build the feature. Talk to everyone who might have a stake in the decision, including Amy and other contributors, and make sure the design and implementation decisions you're making align with the project's existing patterns. If there is a designer who has worked on it and is still in the community, find them and collaborate with them to ensure your implementation meets their specifications.

If you feel you've made progress as you work, make a commitment that describes your progress. It's okay to have multiple commits as long as the last one explicitly references the issue you worked on so that GitHub automatically closes the issue when your fix is merged. The `main` branch is likely to change as you work. 

Regularly switch back to the `main` branch and run `git pull` to get recent changes to the main. Switch back to your branch and run `git rebase main` to replay your commits over any changes to the main that have happened since you branched from it. You may see merge conflicts; these are cases where you changed something that was also changed in the main, so you'll have to communicate with whoever made the changes to ensure you're reconciling the conflicts correctly.

Some issues involve adding or modifying localization strings. If that applies to your issue, could youcalize](localize) guide so that you properly mark strings in other locales as outdated or unwritten.

Ensure you? The final commit has `Fixed #[issue number]`, so GitHub will automatically close the issue when it is merged into `main`.

# Submit a pull request (PR)

When you believe your work is done, submit your pull request, requesting your fork's branch be merged into the Wordplay `main` branch. Write a detailed explanation of the issue, the work you did, and any issues or decisions you had to make that the reviewer might need to consider. The reviewer may return feedback for you to address before your work is merged to `main.` This includes automated feedback, such as tests that have failed. You should expect to iterate several times before it's approved.

Once your work is done, we'll schedule it for the next weekly release to production.

# Cleanup

Once your pull request is accepted, delete your branch if it hasn't been deleted already so we have a tidy set of branches. (Your commits are saved; it's just the branch that's gone.)

Once you're done, pick another issue to work on!