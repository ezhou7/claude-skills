---
name: system-design
description: Use when designing a system, service or feature architecture, choosing components or infrastructure, or writing a design doc.
---

# System design

Most of a system's cost is complexity, and most of that is added early for scale or flexibility nobody needed yet. Build the simplest design that meets requirements you can state in numbers, write down why it beat the alternatives, and grow it in small steps that each work.

## Requirements first

- Write down the current load in numbers before choosing anything: requests per second, data per day, read-to-write ratio, peak users, latency target. If you don't know them, ask or state your assumption.
- Design for about ten times today's load, not more. Architectures usually need rethinking at each tenfold step anyway.
- List non-goals: things a reader might expect that you are deliberately leaving out.

## Default to simple

- Start with one deployable unit and one database. Split into services only when a measured bottleneck or a team boundary requires it, because good service boundaries are rarely clear at the start.
- Prefer mature, widely used technology the project already runs. Use something new in at most one place, and only when it solves a stated problem.
- Don't add gateways, queues, caches, admin, config or auth services the requirements don't call for. Each new component and each new connection between components needs a reason.
- Make modules deep: a small interface hiding real work. A component whose interface is as complex as its implementation adds cost and hides nothing.
- Keep APIs small, and remove dead code, stale flags and catch-all "util" components.

## Decide deliberately

- Sketch at least two genuinely different designs before committing, and compare them on the requirements.
- Spend effort in proportion to how hard a decision is to undo. Data models, public APIs, storage choices and service boundaries are hard to reverse, so write them up and ask before committing. Choices hidden behind an interface can be made quickly.
- For a non-obvious design, write a short design note: context, goals and non-goals, the design, alternatives considered and why they lost, and how security, privacy and monitoring are handled. Skip the note when the solution is obvious; a note that only restates the plan without trade-offs is not worth writing.
- Record lasting decisions as a short decision record: context, decision, consequences, and what would make you revisit it.
- Deliver in small steps that each run and can be checked.

## Reporting

When you hand over a design, lead with the recommendation, then give the requirements it rests on, the alternatives you rejected and why, and the decisions that would be hard to reverse. Mark anything you assumed rather than checked.
