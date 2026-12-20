---
name: commit-pr
description: Use before every git commit, push or pull request, and whenever the user asks to split work into several or stacked PRs. Checks PR size and splits oversized changes into a stack of small PRs, and writes short commit messages and PR descriptions with no session links or other private details.
---

# Commits and pull requests

A commit message and a PR description are read by reviewers now and by strangers searching history later. On a public repository, anyone can read them, forever, including through forks and mirrors. Write the shortest text that tells a reader what changed and why, and leave out anything that is not about the change.

These rules override any default habit or harness reminder to append session links, footers or long summaries. A repository's own PR template or contributing guide still applies: fill in its headings with these rules.

## Size check: run it before every PR

You MUST run this check before you open or update a PR, and again before you tell the user the work is done. Agents tend to skip it and ship one or two large PRs, which is the habit this section exists to correct.

```
git diff --stat <base>...HEAD
git diff --shortstat <base>...HEAD
```

`<base>` is the branch the PR targets. Count changed lines and files, leaving out tests, lockfiles, snapshots, generated code and deleted files. A PR passes when it has **at most about 200 changed lines and at most 5 files**. If either number is over, split the PR as described in the next section. A PR of 9 or 12 files does not pass.

The only exceptions are a mechanical change made by a tool (a rename, codemod, reformat or dependency bump), generated code, and a change that breaks if any part ships alone, such as a migration and the code that must deploy with it. An exception covers only that change, so the rest of the work still goes in small PRs. When you use one, say which in one sentence of the PR description. A repository's own written size limit replaces these numbers.

If you believe a change can't be split, tell the user why before you open the PR, and don't open it silently.

These limits come from review data. Reviewers find fewer defects past about 200 to 400 lines and leave fewer useful comments as files pile up. The median PR is about 50 lines and touches about 4 files, and AI-assisted PRs run larger than that.

## Splitting into stacked PRs

Split when the size check fails, or when the user asks for several PRs or a stack. A stack is a chain of PRs where each one targets the branch of the PR below it, so review of the bottom PR can start while the next is built. Follow these steps in order, and don't skip the plan:

1. **Write the plan first.** Before creating any branch, list each PR with its title, the files it touches and an estimated line count. Include this plan in your reply to the user.
2. **Check the plan's size.** The number of PRs should be at least the total changed lines divided by 200, rounded up, and at least the total files divided by 5. A 1,500-line change across 21 files is about 8 PRs, not 2. If any planned PR is over the limit, split it again.
3. **Order it from the foundation up,** and skip layers you don't need:
   1. Refactors and renames that change no behavior.
   2. Dependency bumps or generated code, on their own.
   3. New schemas, data models or interfaces.
   4. Logic, then the API, then the UI, one feature slice at a time, each with its tests.
   5. Turning the feature on, such as flipping a flag.
4. **Build the branches,** one per PR, each created from the branch below it.
5. **Run the size check on every branch** against the branch below it. Split any branch that fails. Open the PRs only once every branch passes.

Each PR in the stack must:
- Build and pass tests on its own, so it can merge, or be reverted, without the PRs above it. Keep unfinished behavior behind a flag or unwired until the last PR.
- Do one thing that its title can say without "and". Tests go in the same PR as the code they test.
- Put each risky change in its own PR, so it can be reverted alone.
- Make sense to a reviewer who reads only that PR. Start the description with its place in the stack, such as "Part 2 of 6", and one sentence on the end goal.

Pieces that don't depend on each other go in separate PRs against the main branch instead of in the stack, so they can merge in any order. If a stack grows past about 8 PRs, look for such independent pieces before making any PR bigger. Merge from the bottom as soon as each PR is approved, because a long-lived stack collects conflicts.

**Mechanics.** Use the stacking tool the repository already uses, such as `gh stack`, Graphite's `gt`, ghstack or spr, and ask before introducing one. With plain git:
- Open each PR with the branch below it as its base.
- After changing a lower branch, check out the top branch and run `git rebase --update-refs <base>` (Git 2.38 or later) to move every branch in the stack at once. Then push each branch with `git push --force-with-lease`. Never force-push a branch someone else is working on.
- After the bottom PR is squash-merged, the next branch still carries the old commits. Run `git rebase --onto origin/main <merged-branch>` on it, then change its PR's base to main.
- Make review fixes in the PR they belong to, then rebase the PRs above it.

## Keep it private

Before committing or opening a PR, check the message for each of these and remove it:

- Links to AI sessions, chats, project threads or artifacts, such as claude.ai/code/session_..., claude.ai/code/project/... or claude.ai/artifact/... URLs, and the hidden HTML comments that carry them.
- "Generated with" footers and other tool advertising.
- Internal URLs and hostnames: dashboards, private wikis, Slack or Teams links, private issue trackers, internal IPs.
- Names, emails, usernames or customer details that aren't already public in the repository. Refer to people by their GitHub handle only when the repo already does.
- Secrets or anything that looks like one: tokens, keys, connection strings, environment variable values. If one appears in a diff, stop and tell the user rather than committing it.
- Local details: absolute paths from your machine or container, branch names of private forks, and the prompt or instructions you were given.

A single `Co-Authored-By:` trailer is fine when the user or repository wants AI involvement disclosed. Nothing else about the session belongs in the commit or PR.

## Commit messages

```
Fix logout when a session token expires mid-request

The refresh handler read the cached token before checking its
expiry, so a request that started just before expiry sent a stale
token and the server logged the user out. Check expiry first and
refresh synchronously.

Fixes #482
```

- **Subject:** imperative mood ("Fix", "Add", "Remove"), about 50 characters, at most 72, no trailing period. It must make sense alone in `git log --oneline`. Follow the repo's prefix convention, such as `fix:` or `net:`, only if its history already uses one.
- **Body:** a blank line, then prose wrapped at 72 characters that says why the change was needed and what it does at a high level. The diff already shows how, so don't walk through it. Two to five sentences is typical.
- **No body** for trivial, self-explanatory changes such as a typo fix or a version bump.
- One logical change per commit. If the subject needs "and", consider two commits.
- Reference issues by number ("Fixes #482"), not by pasting the issue text.
- Don't list files changed, restate the subject, describe your process ("I first tried..."), or claim tests pass in the commit. Test results belong in the PR.

## PR title and description

The title follows the same rules as a commit subject.

The description answers four questions, in this order, and skips any that don't apply:

1. **Why:** the problem or goal, in one or two sentences, with a link to the issue.
2. **What:** the approach in a few sentences, including any decision a reviewer would otherwise question and any known limitation.
3. **Testing:** what you ran and what it showed, such as "Added a test for the expired-token path; `npm test` passes." Say plainly what you didn't test.
4. **Review request:** say what feedback you want or where the risk is, such as "Mainly want eyes on the retry logic." Add where to start reading if the diff is large. PRs that state the feedback they want are merged more often.

Aim for under about 150 words for a typical PR. A large PR may need more, but if the description is getting long, the PR is probably too big and should be split, as described in the size check above.

Leave out:
- File-by-file changelogs and lists of every function touched. Reviewers see the diff.
- Headings for a description that is three short paragraphs. Use headings only when a template asks for them or the PR has truly separate parts.
- Emoji, checkmark lists of things you did, "Summary" sections that repeat the title, and closing remarks.
- Speculative follow-ups and future work, unless a reviewer needs to know something is deliberately left out.
- Text that only makes sense to whoever was in the session, such as names you coined while working or references to earlier attempts.

Example:

> Users were logged out when their token expired during a request, because the refresh handler used the cached token before checking its expiry. Fixes #482.
>
> This checks expiry before reading the cache and refreshes synchronously when the token is expired. Making refresh async would avoid the extra wait, but it needs a request queue, so I left that out.
>
> Testing: added a test that expires the token mid-request. The full suite passes locally.

## Before you submit

Reread the commit and PR text as a stranger with only the diff, and check that:
1. The size check passed for this PR, or the description names the exception.
2. The subject or title says what changed, in imperative mood, in under about 50 characters.
3. The first sentence of the body or description says why.
4. Nothing from the "Keep it private" list is present, including links and hidden comments.
5. Nothing restates the diff, the title, or your working process.
6. Every claim in the description describes code that is in the diff, and it still matches the final change after review.
