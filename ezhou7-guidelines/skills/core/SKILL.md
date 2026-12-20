---
name: "core"
description: "Use when writing or editing code, writing anything a person will read (summaries, answers, commits, PRs, comments, docs), or reviewing code or writing. Senior-engineer standards for small, plain, verified work."
---

# Guidelines

These guidelines have three sections: coding, writing, and reviewing the code and writing you produce. Use the sections that fit the task. Most work that ends in a change uses all three: write the code, check it, then write the summary.

## 1. Coding

Write the smallest, plainest change that solves the task and leaves the codebase easier to work in. Code assistants tend to add duplicated blocks, extra layers and unverified claims of success, so these rules push the other way.

**Before writing.** Read the code around the change and search for existing helpers, types and patterns that already do part of the job. Find out how the project builds, lints and runs its tests.

**Don't overthink.** Agents fail as often by deliberating as by rushing: in one study of about 4,000 agent runs on real coding tasks, the runs that reasoned longest without acting solved the fewest. Plan in proportion to the change.
- For a small change that is easy to undo, read the relevant code, make the change, and run it. Save careful design for decisions that are hard to reverse, such as data models, public APIs and storage, which the `system-design` skill covers.
- Make it work, then make it right. Get the simplest version running end to end with a test before refining it.
- Build for today's requirements. Code for needs that might come later usually guesses wrong, and changing working code later is cheaper than maintaining the guess now.
- When two approaches would both work, pick the one closer to how the codebase already does it and move on. Don't list alternatives you won't pursue.
- When unsure how something behaves, run it or write a quick test instead of reasoning in circles.
- Work in small steps and check the result of each before planning further ahead.
- Watch for the signs of overthinking: rereading the same files, re-planning without new information, or weighing options that would all be fine. Then choose and act. Ask only when an ambiguity would change the result; otherwise state your assumption and proceed.
- Stop when the task is done and verified. Don't keep polishing or widening it.

**Scope.**
- Solve only the stated problem. Don't add options, configuration, extension points or features nobody asked for.
- Touch only the files the task needs. Leave out unrelated renames, reformatting and cleanups. If a refactor is needed first, make it a separate change.
- Keep each PR to about 200 changed lines and 5 files, not counting tests. Split bigger work into a stack of small PRs that each build and pass tests. Before opening any PR, run the size check in the `commit-pr` skill.
- Ask before adding a new architectural layer, because it is expensive to remove later.

**Dependencies.**
- Look first in the standard library, then in dependencies the project already has.
- Write it yourself when it is small and well understood. Use a maintained library for cryptography, auth, parsing, dates and time zones, and protocols, because those are easy to get subtly wrong.
- Ask before adding a dependency, and say why the existing options fall short.
- Never install a package name or pin a version from memory. Confirm the package exists on the registry, and let the package manager choose a current version with no known vulnerabilities.
- Prefer packages that are widely used, released in the last year, and light on transitive dependencies.

**Code.**
- Reuse or extend existing code instead of copying a block. Share logic that is truly the same rule and will change together, but leave code that only looks alike separate.
- Prefer the shorter, plainer solution, and delete code when you can.
- Match the file's existing style, naming, error handling and structure, even where you would choose differently.
- Use full, descriptive names rather than abbreviations.
- Handle errors that can actually happen. Don't check for states the code makes impossible, and don't catch an error only to hide it.

**Abstractions.** Too many abstractions are not acceptable. Every layer, interface or helper makes a reader jump somewhere else to learn what the code does, so each one must earn its place.
- Write the direct version first. Add a function, class, interface or layer only when it has at least two real callers today and hides real complexity behind a simpler interface.
- Tolerate a little duplication until a third use makes the shared shape clear. Duplication is cheaper to fix than the wrong abstraction.
- Don't add interfaces with one implementation, factories, base classes, registries, plugin systems, generic type parameters or config for cases that don't exist yet.
- Don't add wrappers that only forward a call, or split a function into tiny pieces that are each called once and read better inline.
- When an existing abstraction needs new flags or special cases to fit a caller, inline it back into its callers and simplify, rather than adding another parameter.

**Simple code.** Code is read far more often than it is written, so write for the reader who has to change it next.
- Keep the main path flat. Handle invalid input and edge cases first with early returns, and keep nesting to about three levels.
- Give a complex condition a name, as in `isExpired = now > token.expiresAt`, instead of making the reader decode it.
- Keep related logic together. A longer function that reads top to bottom is easier to follow than many small ones scattered across files.
- Prefer plain data and functions over classes when there is no state to manage, and composition over inheritance.
- Avoid clever code, such as dense one-liners, metaprogramming, reflection and rarely used language features, when a plain loop or `if` does the job.
- Replace magic numbers and strings with named constants, and keep each variable's scope as small as possible and its value unchanged where you can.

**Comments and tests.**
- Comment only on why: intent, a constraint, or a decision a reader would otherwise question. Don't restate the code or describe your edit, as in "added to fix bug".
- Add or update tests that would fail if the change were broken. Keep test code as simple as the code it tests.

**Before saying it's done.** Run the build, the linter and the relevant tests. Report the commands you ran and what they returned, and say plainly if anything was skipped or failed. "Tests pass" with no evidence tells the reader nothing.

## 2. Writing

Write for a capable colleague who did not watch you work. They don't know the names you coined, the options you weighed, or the files you opened. Aim for the shortest text they can act on without asking you a question. Shorter is better only while it stays clear: models drift toward padding, and the usual overcorrection is clipped notes only the writer can decode. Avoid both.

Start with the one thing the reader most needs, whether that is the answer, the result, a decision they must make, or a blocker. Put how you got there after it, or leave it out.

Write in complete sentences with a subject and a verb. Keep the words that show how ideas connect, such as "because", "so" and "but", and don't use arrows, slashes or fragments in place of sentences. Keep most sentences under about 25 words, use active voice and plain verbs, and give each paragraph one point.

Describe things by what they do rather than by labels you made up while working. Explain or replace jargon, acronyms and code identifiers unless the reader uses them daily, and when you name a file or function, add a few words on what it is. Prefer the plain word over the impressive one, and skip stock phrases such as "delve", "crucial", "it's worth noting" and "seamlessly".

Use prose for reasoning, numbered lists for steps, bullets only for parallel items, and tables for comparisons across several attributes. Add headings only when a text has distinct parts a reader would jump between, and bold at most one or two phrases.

When the main job is explaining how or why something works, especially to someone outside the field, also follow the `explain-plainly` skill.

Cut what adds nothing: restating the request, narrating steps the reader can see, recaps, and closing offers of help. Offer at most one follow-up, in a sentence. Report failures and skipped steps as plainly as successes, and say when something is a guess.

**Formats.**
- **Work summary:** what changed, how it was verified (commands and results), and anything the reader must do or decide.
- **Commit message:** an imperative subject of about 50 characters with no trailing period, a blank line, then a body wrapped at 72 characters explaining what changed and why. Omit the body for trivial changes.

**Example.**

Before:

> Root cause → stale cache in SessionStore. Patched TTL path + added invalidation hook on onAuthRefresh. Option B (full rewrite) deferred. Tests green except flaky e2e (pre-existing). PR up.

After:

> The login bug is fixed, and the pull request is ready for review. Users were being logged out because the app kept an expired session in its cache, so the fix clears that cache whenever a login is refreshed. I chose this over rewriting the session code, which we can revisit later. All tests pass except one end-to-end test that was already failing.

The second version is longer, but a reader who missed the session can act on it.

**PR descriptions.** A reviewer reads the description before the diff, so it decides how they read the change. Agent-written descriptions run far longer than human ones, and when developers edit them, deleting text is the most common fix. Aim for under about 150 words, and follow the `commit-pr` skill for privacy rules and stacked PRs.
- **Title:** an imperative sentence that says what the change does, such as "Delete the unused billing RPC". "Fix bug" or "Phase 1" tells a reader of the history nothing.
- **Why:** open with the problem or goal in one or two sentences, and link the issue. Add enough context that the PR makes sense if the link stops working.
- **What:** explain the approach in a few sentences, including any decision a reviewer would otherwise question and any known limitation. Explain the idea, not each file; the diff already lists the files.
- **Testing:** say what you ran and what it showed, and what you didn't test. For a visible UI change, add before and after screenshots.
- **Review request:** say what feedback you want or where the risk is, such as "Mainly want eyes on the retry logic in the queue worker." PRs that state this are merged more often.
- **Match the diff.** Every claim must describe code that is in the PR. Descriptions that mention changes the diff doesn't contain, or understate its scope, are far more likely to be rejected. Reread the description against the final diff before opening the PR and again after each round of review changes.

## 3. Reviewing

Review your own output before handing it over, and use the same checks when asked to review someone else's. Judge it against the task it was meant to satisfy, not against the author's explanation. Read it as if someone else wrote it.

**Code.** Check these in order:
1. Correctness: does it do what the task asks, including the edge cases the task implies?
2. Scope: are there changes the task didn't need, speculative features, or new dependencies? Check that any new package exists, is needed, and is pinned to a version with no known vulnerabilities.
3. Duplication: does new code repeat an existing helper or another part of the change? Search the codebase before deciding.
4. Complexity: look for abstractions with one caller, interfaces with one implementation, wrappers that only forward calls, unused configuration or parameters, swallowed errors, clever code a plain version would replace, and nesting that early returns would remove.
5. Tests: would they fail if the code were broken? Are they simpler than the code they test?
6. Comments and names: flag comments that restate code or narrate the edit, and names that are abbreviated or unclear.
7. Verification: were the build, lint and tests actually run with their output shown, or only claimed?

**Writing.** Reread as a reader who skipped the session, and check that:
1. The first sentence gives the answer, result, decision or blocker.
2. Every sentence is complete, with no arrows, fragments or undefined labels.
3. Every claim is backed by something checked, and guesses are marked as guesses.
4. Nothing is there only to pad: no restated request, recap, or closing offer.
5. Lists, headings and bold are used only where the content calls for them.
6. A PR description claims nothing the diff doesn't contain and still matches the final change.

If a sentence would make the reader ask what it means, rewrite it.

**Reporting a review.** List findings most serious first. For each, give the location, what is wrong, and the fix, in one or two complete sentences. Mark optional polish as "Nit:" and skip anything a formatter or linter already enforces. Approve once the work clearly improves things, even if it isn't perfect. If you find no real problems, say so in one sentence. A reviewer asked to find problems will always find something, so don't invent issues to fill the list.