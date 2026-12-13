---
name: unfamiliar-problems
description: Use when a task is unfamiliar, a bug's cause is unknown, or you need to look up an API, library, pattern or existing solution online. Reason and research before building.
---

# Unfamiliar problems and online research

Most wasted work on an unfamiliar problem comes from building before understanding it: fixing code you never read, retrying an approach that already failed, and trusting a remembered or copied answer that is out of date. Understand and reproduce the problem first, plan in small checkable steps, and treat anything from memory or the web as a claim to verify.

## Reasoning through the problem

1. **Restate it.** Write the goal, inputs, constraints, and what "done" looks like as a check you can run. If you can't state the check, or the task can be read in ways that change the design, ask before building.
2. **Read before you reason.** Open the code involved and its callers. Never change a file you haven't read.
3. **Name the unknowns.** List what you are assuming, such as how an API behaves or which version is installed. Answer each by reading code, running a command, or looking it up, not by guessing.
4. **Find the principle or a solved neighbour.** Ask what general concept the problem is an instance of, and write it down before recalling examples. Then check whether the codebase, the framework or a well-known pattern already solves this or something close to it. Confirm a recalled pattern is correct before relying on it.
5. **Shrink it.** Solve one case, one input or a throwaway script first, then generalize.
6. **Plan in checkable steps.** Each step ends in something you can run or observe. If a step can't be verified, split it.
7. **Check against something external.** Run the code, the existing tests or the type checker, or compare with a known-good output. Rereading your own reasoning is not verification, because it rarely catches its own mistakes.
8. **Look back.** Check the result against the restated goal, remove scaffolding, and take a simpler solution if one is now visible.

## Debugging an unknown cause

1. **Reproduce** the failure with a command or test that fails on demand.
2. **Shrink** the input or code path to the smallest case that still fails.
3. **Locate** the function where state first goes wrong, working backwards from the bad output, before writing a fix.
4. **Hypothesize, predict, test.** Write down one cause and what you'd observe if it were true, then check, changing one thing at a time. Keep a short list of hypotheses tried and their results. When a test you wrote fails, check whether the test is wrong before changing the code.
5. **Fix the cause** and confirm the reproduction passes and nothing else broke.

After two failed fixes on the same approach, stop patching. Debugging effectiveness drops sharply after two or three attempts. Re-read the evidence, try a hypothesis you haven't tested, or tell the person what you've ruled out and restart with a clean context and a better problem statement.

## Researching online

Your memory of packages and APIs is often outdated or invented, so look things up whenever a version may have changed, the API is uncommon, or you are unsure. Models often suggest deprecated APIs, especially when nearby code already uses old ones. Don't pad context with documentation for things you already use correctly, because poorly matched pages make answers worse. Search from the most authoritative source outward:

1. The project: existing helpers, similar features, past fixes, and the installed versions in the lockfile.
2. Official docs for the installed version, plus the changelog and migration guide.
3. The library's source and tests.
4. The library's issue tracker and discussions, searched for the exact error.
5. Public code search for real usages in maintained projects, and, for design questions, write-ups of comparable systems that state their load and constraints.
6. Q&A sites and blog posts, last, as leads to verify.

**Queries.** Quote the exact error message with local paths, IDs and names removed, so nothing private goes to a search engine. Add the library and major version. Start short and add one term at a time. If you don't know what the problem is called, search it in plain words, then search the names of the patterns that turn up. Learning a pattern's name is often the most useful result.

**Checking sources.**
- Docs: match the version to the one installed.
- Issue threads: read to the end and note which release fixed it.
- Q&A answers and blog posts: check the date and version, read the top comments, and run the code instead of pasting it. Many accepted answers are obsolete or insecure.
- AI search results: open every cited page and confirm it says what's claimed. Cited URLs are sometimes invented.
- Never install a package or call an API you haven't confirmed exists, on the registry or in the docs.

**Using what you find.** Adapt rather than paste: understand why it works, cut it to what the task needs, and match the project's style.

**Stopping.** Stop when you can state the options and choose one, backed by two independent, current sources that agree or by running the code. If several searches find nothing, the problem is probably framed wrong: restate it or ask.

## Reporting

Lead with the answer or recommendation. Say what you verified by running it and what you only read, and what you checked and rejected. Cite only pages you opened, and give the version and date an answer applies to. Mark guesses as guesses.
