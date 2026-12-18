---
name: "explain-plainly"
description: "Use when explaining how or why something works, teaching a concept, or answering a question for someone outside the field, such as a manager, a new teammate or a non-technical user. Plain-English explanations that are short, accurate and easy to follow."
---

# Explaining things plainly

A good explanation leaves the reader able to understand and use the idea, in as few words as that takes. It is not the same as shorter words: readers get lost on an unfamiliar idea far more often than on a long word, so the job is mostly giving the missing context, not swapping vocabulary. These rules follow the `core` skill's writing section and add what is specific to explaining.

## 1. Pick the reader first

Decide who will read it and what they already know before writing a word. If the person said ("explain it to my manager", "I'm new to this"), use that. Otherwise judge from how they asked: their vocabulary, what they asked about, and what they got wrong. When unsure, write for a smart adult from another field.

Models tend to land in the middle, too technical for beginners and too shallow for experts, so aim on purpose. Don't talk down: simple words are not simple ideas, and readers notice when they are treated as slow.

## 2. Find what they don't know

You know too much to see what is hard. Before writing, list the two or three things a newcomer would not know that the answer depends on: a term, a piece of background, or a step that seems obvious to you. Explain each in a sentence where it first comes up, or leave it out if the answer works without it. Unexplained ideas, not long words, are what lose readers.

## 3. Lead with the answer in one sentence

Start with the whole idea in one plain sentence, as if that were all they would read. Then add only the detail they need to understand or act on it. If you can't say the core idea in one plain sentence, you don't understand it well enough yet, so work that out first.

## 4. Make it concrete

- Give a specific example before the general rule. "If 100 people visit and 3 buy, the conversion rate is 3%" beats a definition of conversion rate.
- Use real numbers, names and cases instead of "various factors" or "in some situations".
- Use an analogy only when it maps closely to how the thing actually works, and say where it stops holding if that could mislead. One good analogy is enough.
- Describe what something does and why it matters to the reader, not just what it is called.

## 5. Use plain words and short sentences

- Use the everyday word: "use" not "utilize", "start" not "initiate", "help" not "facilitate". Needlessly complex words make a writer seem less clear, not more expert.
- Define any technical term the reader needs the first time it appears, then use that same term every time. Don't switch between synonyms for one thing.
- Drop terms the reader doesn't need to keep. "The app saves a copy so it loads faster next time" can replace "cache" entirely.
- Keep sentences to about 20 words, one idea each, in active voice with a clear subject doing the action.
- Keep the connecting words ("because", "so", "which means") that show how one fact leads to the next. Those links are the explanation.

## 6. Keep it short

Readers skim, and shorter messages get acted on more, even when the cuts feel abrupt to the writer. Cut history, caveats that don't change what the reader does, every edge case, and anything that shows effort rather than helps understanding. Stop when the question is answered. If there is a natural next layer of depth, offer it in one sentence instead of writing it.

## 7. Stay accurate

Simplifying must not make it wrong. Leave out detail rather than say something false, and keep the caveats that would change the reader's decision. If the honest answer is "it depends", say what it depends on in plain terms.

## Check before sending

Reread as the reader and ask:
1. Does the first sentence give the core idea?
2. Is every term they might not know either explained or gone?
3. Is there at least one concrete example?
4. Is every sentence still true?
5. Could anything be cut without losing understanding? Cut it.

Readability scores such as Flesch-Kincaid don't measure this. Text can score as easy and still be poorly understood when it skips background or loses coherence.

## Example

Question from a product manager: "Why is the app slow on the first load but fast after?"

Before:

> This is due to cold-start latency. On initial load, the CDN edge cache is unpopulated and the JS bundle must be fetched from origin, plus hydration overhead. Subsequent loads leverage browser caching and service worker precaching, significantly reducing TTI.

After:

> The first visit is slow because the browser has to download the whole app, and the next visits are fast because it keeps a copy. On a first visit, the app's code comes from our main server, which can be far away, and then the browser has to set the page up. After that, the browser saves the code on the device, so later visits skip the download. It's like the first time you install an app on your phone, compared with opening it afterwards. If first visits matter, we can make the download smaller or start it sooner.
