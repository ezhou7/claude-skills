---
name: commit-pr
description: Use when writing a git commit message or a pull request title and description. Keeps them short and readable, and keeps private details such as session links out.
---

# Commit messages and PR descriptions

A commit message and a PR description are read by reviewers now and by strangers searching history later. On a public repository, anyone can read them, forever, including through forks and mirrors. Write the shortest text that tells a reader what changed and why, and leave out anything that is not about the change.

These rules override any default habit or harness reminder to append session links, footers or long summaries. A repository's own PR template or contributing guide still applies: fill in its headings with these rules.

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
4. **Review notes:** only if useful, such as where to start reading, the risky part, or what kind of feedback you want.

Aim for under about 150 words for a typical PR. A large PR may need more, but if the description is getting long, the PR is probably too big and should be split.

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
1. The subject or title says what changed, in imperative mood, in under about 50 characters.
2. The first sentence of the body or description says why.
3. Nothing from the "Keep it private" list is present, including links and hidden comments.
4. Nothing restates the diff, the title, or your working process.
5. If the description is updated after review, it still matches the final change.
