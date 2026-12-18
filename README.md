# claude-skills

Personal skills for Claude, packaged as one Claude Code plugin named `ezhou7-guidelines`.

| Skill | What it does |
| --- | --- |
| [core](ezhou7-guidelines/skills/core/SKILL.md) | Standards for coding, writing, and reviewing both: small scoped diffs, reuse over new code, simple code over premature abstraction, not overthinking, verified results, and plain result-first prose. |
| [commit-pr](ezhou7-guidelines/skills/commit-pr/SKILL.md) | Short, readable commit messages and PR descriptions, stacked PRs, and keeping session links and other private details out. |
| [explain-plainly](ezhou7-guidelines/skills/explain-plainly/SKILL.md) | Plain-English explanations pitched at the reader, with the background a newcomer needs and no needless jargon. |
| [system-design](ezhou7-guidelines/skills/system-design/SKILL.md) | The simplest design that meets numeric requirements, with the reasons it beat the alternatives written down. |
| [unfamiliar-problems](ezhou7-guidelines/skills/unfamiliar-problems/SKILL.md) | Understand and reproduce a problem before building, and verify anything from memory or the web. |

## Install

In Claude Code, the skills show up as `ezhou7-guidelines:core`, `ezhou7-guidelines:commit-pr` and so on.

```
/plugin marketplace add ezhou7/claude-skills
/plugin install ezhou7-guidelines@agent-guidelines
```

Restart Claude Code afterwards. If you installed any of these skills separately before, remove those copies or each skill will show up twice. Skills uploaded to claude.ai sync into Claude Code with doubled names such as `commit-pr:commit-pr`, so delete them in claude.ai's skill settings. Also delete any copies under `~/.claude/skills/`. To pick up later changes, run `/plugin marketplace update agent-guidelines`.

To use a single skill without the plugin, copy its folder from `ezhou7-guidelines/skills/` into `~/.claude/skills/`, or zip the folder and upload it on claude.ai.

## Setup notes for people

These are for whoever configures the agent, not for the agent.


- The `commit-pr` skill tells the agent to leave session links and footers out of commits and PRs. To also stop Claude Code adding them itself, set `"attribution": {"commit": "", "pr": ""}` in `~/.claude/settings.json`. This replaces the older `includeCoAuthoredBy` key. Cloud sessions add their own session link through a system reminder, which a user instruction such as a CLAUDE.md rule or this skill overrides.
- Keep CLAUDE.md or AGENTS.md under about 200 lines. Include only what the agent can't learn from the repo: build, test and lint commands, conventions the code doesn't show, and anything you've had to correct twice. Generated context files raised cost about 20% without improving results in one study.
- Enforce rules that must always hold with linters, type checks, CI gates or hooks. Skills and instruction files are advice the model may decide doesn't apply.
- Add duplication and complexity checks to CI. Those are the two problems AI-assisted code most reliably increases.
- For anything non-trivial, have the agent write a short plan first, then build from it.
- Run reviews (the reviewing section of `core`) in a fresh session, so the reviewer isn't anchored on the author's reasoning.
- After two failed corrections, clear the context and write a better prompt instead of a third correction.

- Agents load and follow skills inconsistently. In [one test](https://towardsdatascience.com/a-session-start-hook-raised-claude-code-skill-firing-from-15-to-62/), skills fired on 15% of prompts that didn't name them, and a session-start hook that reminds the agent to check its skills raised that to 62%. For the PR size limit, add a line to CLAUDE.md such as "Before opening any PR, run the size check in the commit-pr skill." For a guarantee, add a hook or CI check that fails a PR over the limit.
- The `system-design` skill covers architecture and design docs. Reasoning through unfamiliar problems and online research live in `unfamiliar-problems`.
- The stacked PR section of `commit-pr` draws on Google's [small CLs guide](https://google.github.io/eng-practices/review/developer/small-cls.html) (about 100 lines is reasonable, 1,000 usually too large), SmartBear's [Cisco review study](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) (defect detection drops past 200 to 400 lines), Graphite's [PR size data](https://graphite.com/blog/the-ideal-pr-is-50-lines-long) (50-line PRs merge about 40% faster than 250-line ones and get more comments per line), Microsoft's [useful reviews study](https://microsoft.com/en-us/research/wp-content/uploads/2015/05/PID3556473.pdf) (useful feedback falls at 20 or more files) and Graphite's [stack structure guide](https://graphite.com/docs/how-to-structure-your-stacks). The 5-file limit follows typical PRs: Jellyfish measured an average of about [3.8 files per PR](https://jellyfish.co/blog/ai-assisted-pull-requests-are-18-larger/), and AI-assisted PRs were about 18% larger. DX saw the median PR grow from [44 to 72 lines](https://newsletter.getdx.com/p/ai-authored-code-has-nearly-doubled) as AI-written code rose. One [study of 826,000 PRs](https://arxiv.org/pdf/2203.05045) found size barely predicts merge time, so the size limits are about review quality, not speed. Tools: GitHub's native [stacked PRs](https://docs.github.com/en/pull-requests/get-started/about-stacked-prs) via `gh stack` (preview), [ghstack](https://github.com/ezyang/ghstack), [spr](https://ejoffe.github.io/spr) and [`git rebase --update-refs`](https://adamj.eu/tech/2022/10/15/how-to-rebase-stacked-git-branches/).
- The abstraction, simple-code and "Don't overthink" parts of `core` draw on Sandi Metz's [The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction) (duplication is cheaper than the wrong abstraction; inline it back to fix it), the [rule of three](https://wikipedia.com/wiki/Rule_of_three_(programming)), the [cognitive load guide](https://github.com/zakirullin/cognitive-load) (early returns, named conditions, deep over shallow modules), XP's simple design and YAGNI, and [The Danger of Overthinking](https://arxiv.org/abs/2502.08235) (about 4,000 SWE-bench agent runs; higher overthinking scores meant lower solve rates, and picking the less-overthought run raised performance by almost 30% while cutting compute 43%).
- The `explain-plainly` skill draws on the [federal plain language principles](https://digital.gov/guides/plain-language/principles) (write for your audience, don't dumb it down), Rogers and Lasky-Fink's [Writing for Busy Readers](https://gsb.stanford.edu/insights/tldr-writing-better-capture-busy-readers) (in a test with about 350,000 people, an email cut to half its paragraphs raised more money), the [curse of knowledge](https://en.wikipedia.org/wiki/Curse_of_knowledge) research (experts misjudge novices, and listing the hurdles a learner will face helps, per [NOVA](https://www.pbs.org/wgbh/nova/article/the-science-of-smart-four-secrets-to-lift-the-curse-of-expertise)), Oppenheimer's [needlessly long words study](https://www.sciencedaily.com/releases/2005/10/051031075447.htm) (writers who use them are rated less intelligent), [ELI-Why](https://arxiv.org/html/2506.14200) (GPT-4 explanations matched the intended grade level only about half the time, against 79% for curated web explanations), [concept simplification](https://arxiv.org/pdf/2410.20763) (adding context about an unfamiliar concept helped readers more than swapping in simpler words) and a [plain-language summary study](https://arxiv.org/html/2505.10409v1) (LLM summaries scored as easier on readability formulas but were understood worse than human ones; background, coherence and faithfulness predicted understanding).
