As described in the [contributor](contribute) guide, Wordplay uses a "fork and pull" workflow. That means for every issue you start working on, you should do the following:

- [ ] Please make sure you've forked the repository and that it's in [sync with `dev`](setup#stay-in-sync). `dev` is the branch everyone's work is merged into; `main` is only what is live on wordplay.dev, and changes only in a release. You may need to resolve conflicts if someone else edited the same things you did; talk to them to figure out which changes to keep.
- [ ] Create a branch in your fork from `dev` to represent the work on your issue. Format the branch name as `[issue #]-[descriptive name]` so we know the branch's concerns. For example, if you were working on hypothetical issue number 27 concerning fancy colors, you might call your branch `27-fancy-colors`.
- [ ] Create a draft pull request (PR) for your branch into `dev` (GitHub chooses `dev` for you), filling out the details in the template on GitHub to capture your ongoing work on the issue. Associating the issue number with the PR will help others track your progress and optionally collaborate with you.
## If we update your branch for you

Once in a while we change how files are organized across the whole project — splitting a very large file into smaller ones, for example. When that happens, a branch written against the old arrangement can't be merged any more: git sees the old file as gone, and reports a conflict on every single line you changed, even the ones nobody else touched.

Redoing weeks of work by hand isn't a reasonable thing to ask, so **we do it for you**. We take the changes you made and reapply them to the new arrangement, keeping you as the author, and push the result to your branch. Your pull request stays open, keeps its number, and keeps its conversation.

If this happens to your branch, you'll get a comment on your pull request before and after. Here's what you'll see and what to do.

**Your local copy will be out of date.** We rewrote the branch on GitHub, so the version on your computer and the version on GitHub no longer agree. Git will say something like "your branch and 'origin/...' have diverged". This is expected, and it is not a sign that anything is broken.

**To catch up, run these two commands** in your project folder, replacing `your-branch-name`:

```
git fetch origin
git reset --hard origin/your-branch-name
```

The first downloads our updated version. The second makes your local copy match it exactly.

**Before you run that, one caution.** `git reset --hard` throws away anything in your folder that you haven't pushed to GitHub — including work you've saved but not committed. If you were partway through something, save a copy of it somewhere outside the project folder first, or ask us in [Discord](discord) and we'll help you keep it. If everything you've done is already pushed to GitHub, there's nothing to lose.

**Your review comments may look odd afterwards.** GitHub attaches comments to particular lines of particular files. When those files move, GitHub marks the comments "outdated" and hides them. The comments aren't gone — you can still read them by expanding them — but they won't line up with the code any more. No rewrite can avoid this, so we try to finish reviewing before we move anything.

**If something doesn't look right, say so.** We check that a rewritten branch still contains everything you wrote — automatically, every string, not a spot check — but the check can only confirm that your words are all there. It can't tell whether they still read well in their new place. If something looks wrong or missing, tell us in the pull request and we'll sort it out.
