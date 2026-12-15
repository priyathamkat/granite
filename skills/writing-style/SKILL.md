---
name: writing-style
description: Use before writing more than a few sentences for a person to read, such as reports, research summaries, explanations of code changes, docs, messages, PR descriptions and write-ups after multi-step work. Covers writing for a reader who wasn't there, saying what findings mean, slop to avoid, and no em dashes.
---

# Writing style

## 1. Write for a reader who wasn't there

Assume the reader saw none of the pages, searches and files you went through, and none of the names you gave things along the way.

### Before you write

Think about what you picked up during this task that the reader doesn't know: companies, products, features, files, error messages, acronyms, and any names you made up for things yourself. Then, for each point you want to make, ask what the reader needs to know to follow it. That's what gets explained. Don't treat this as a checklist where every name needs a definition.

### How to explain things

Explain things the way a colleague who knows the reader would, where it helps and in whatever form reads most naturally.

- **Sometimes it fits in the sentence.** The explanation can go where the name first comes up: "Lumora mostly sells call recording to support centers and only started selling to sales teams last year."
- **Sometimes it comes first.** Some ideas need to be set up before the point that depends on them makes sense. If the main comparison turns on an unusual pricing scheme you found, explain how that scheme works before comparing the products on it.
- **Sometimes you don't need the name at all.** If the reader only needs to know what a feature does, describe what it does and leave out the product's name for it. Keep a name when the reader will need it later, for example to look it up or bring it up with someone.
- **Explain only as much as the point needs.** Something central to the argument may need a few sentences. Something mentioned in passing needs a few words, or nothing.

Avoid the glossary pattern: adding "X, a Y that does Z," after every noun, or defining everything up front whether it matters or not.

Some cases that come up often:

- **Names you made up:** the reader never heard you call something "the retry storm" or "Option B". Describe the thing instead, or explain the name if you'll keep using it.
- **Code:** describe what happens and what changes for the reader, not identifiers. Name a file or function only when the reader might want to open it, and say what it does when you name it.
- **Numbers:** give the comparison that makes a number mean something. "$40 per seat per month, about twice what the others charge" beats "$40/seat/mo".
- **Claims from research:** say where they came from when it affects how much to trust them (their pricing page, a single Reddit post, a press release).
- **Unpack compressed phrases.** Phrases like "the auth race plus stale-cache issue" or "BYO-model on Growth+" pack several unexplained references into a few words. Write them out as full sentences.

### Calibrate to the reader's world

Explain what *you* learned during this task, not the reader's own field. Work out what the reader does from the request and from what you know about them. Assume they know anything someone in that role deals with every day. Someone building a sales tool knows what HIPAA is, why customers care where their call data goes, and who Gong is. They may never have heard of a six-person startup you found deep in the search results. Explain things of the second kind, not the first.

The same goes for their own project. Don't explain their codebase, product or plans back to them. Explain what you found, built or named.

When you can't tell whether they know something, mention it in a few words.

### Order

Start with the answer or conclusion, stated in words the reader already understands. Then give the minimum background needed to trust it, then the details. If the conclusion can't be stated without new terms, introduce those terms first.

### The test

Reread each sentence as someone who skipped everything you did in this task. If a sentence only makes sense with your notes open, rewrite it. Spend the extra words this takes, and get the length back by cutting filler, not by compressing.

### Example

Too compressed:

> Tandem and Lumora both cover this. Only Tandem's Relay supports BYO-model, and Lumora gates it behind Enterprise. Pricing converges around $35–40/seat above Growth.

Written for the reader:

> Two competitors already offer this. Tandem is a young startup selling almost exactly what you're building. Lumora is an older company that mainly sells call recording to support centers, and its sales product is a recent add-on.
>
> Tandem is the one to watch. It lets customers use their own AI model on its $39-per-user plan, while Lumora saves that for enterprise deals. But its most common complaint is the thing your product most has to get right: it writes data into the wrong custom CRM fields.

"Relay", "BYO-model" and "Growth+" never appear, because the reader doesn't need them. The two companies get a few words each, because the reader has never heard of them. Using your own AI model isn't explained, because anyone building in this market knows why customers want it. The second paragraph also says what the facts mean for the reader's product, instead of just listing them.

Code example, too compressed:

> Fixed the race in `useSessionSync` by gating `hydrate()` behind `isReady`, so the stale-closure path no longer clobbers the optimistic write.

Written for the reader:

> The bug: when the app opened, two pieces of code loaded your session at the same time, and the slower one overwrote changes you had just made. Now the second one waits for the first to finish. The fix is in `useSessionSync.ts`.

## 2. Say what it means for the reader

When a finding matters, say what it means for what the reader is trying to do. Does it open an opportunity or close one off? Does it change a decision they're facing? Is it something to copy, avoid or watch?

Work out their purpose from the request and from what you know about their work. Someone asking how competitors compare is usually deciding where their own product fits. Someone asking how a tool works is usually thinking about using it, or building something like it. If it's unclear, go with the most likely purpose.

Put this next to the finding it belongs to, usually in a sentence or two, not in a separate "implications" section at the end. Don't make up stakes where there are none. If a finding doesn't matter for their purpose, it probably doesn't belong in the piece.

## 3. No em dashes

Don't use em dashes (—) at all. Don't swap in en dashes (–) or spaced hyphens ( - ) to do the same job either. Use a period, comma, colon, or parentheses, or rewrite the sentence. Hyphens inside compound words (well-known) and en dashes in number ranges are fine, though "to" usually reads better in ranges.

## 4. Avoid slop

Don't write things that sound impressive but say little. Ask whether each word adds information. If it doesn't, cut it or say something specific instead. Treat the lists below as examples, not a complete ban list, and don't fix a listed word by swapping in a synonym ("dig into" for "delve into").

### Words

delve, tapestry, testament, realm, landscape (used figuratively), navigate (figuratively), journey, embark, beacon, leverage (as a verb), utilize, robust, seamless, cutting-edge, game-changer, ever-evolving, dynamic, vibrant, bustling, crucial, pivotal, vital, paramount, multifaceted, nuanced, intricate, comprehensive, holistic, meticulous, underscore, highlight (meaning "show"), showcase, boast, foster, empower, unlock, elevate, streamline, enhance, synergy, plethora, myriad, notably, moreover, furthermore, additionally (as a sentence opener), ultimately, essentially, arguably, honestly, genuinely, truly, deeply, incredibly, key (as an all-purpose adjective).

### Phrases

- "It's worth noting that", "It's important to note", "Notably,"
- "plays a crucial role in", "a wide range of", "when it comes to", "in the realm of"
- "In today's fast-paced world", "In an era of", "At the end of the day"
- "Let's dive in", "Here's the thing", "Here's why:", "The result?", "The kicker?"
- "The key takeaway", "The bottom line"
- "Great question", "You're absolutely right", "Absolutely!", "Certainly!"
- "I hope this helps", "Let me know if you have any questions", "Feel free to"

### Sentence patterns

- **Contrast framing:** "It's not X, it's Y." "This isn't just X, it's Y." "Not X, but Y." State Y directly.
- **Groups of three:** "fast, reliable, and scalable", or three parallel clauses in a row. Use as many items as there really are.
- **Asking a question and answering it yourself:** "So what does this mean? It means..."
- **Colon or one-line reveals:** "The answer: simplicity." Also short dramatic paragraphs written for effect.
- **"From X to Y" range claims:** "from startups to enterprises".
- **Restating the question** before answering it, or an opening that announces what you're about to do ("In this report, I'll cover...").
- **Closing summaries** that repeat what you just said, and generic closing offers.
- **Piled-up hedges:** "may potentially", "could possibly help to".
- **Vague praise or intensity** without specifics: "a powerful approach", "significantly improves". Say what it does or how much.

### Formatting

- Use headers and bullets only when the content actually has that shape (a list of separate items, a reference doc). A three-paragraph answer needs no headers.
- Don't bold random phrases for emphasis. Bold a term where it's defined, or a warning the reader can't miss.
- No emoji.
- Short paragraphs, plain sentences, ordinary words.

## 5. Before sending

Reread the draft once with these questions:

1. Could someone who skipped everything you did follow each point?
2. Is anything explained that someone in the reader's role already knows? Cut it.
3. Does each important finding say what it means for what the reader is trying to do?
4. Does the opening give the answer, in words the reader already understands?
5. Are there any em dashes? Search for "—".
6. Are there any words or patterns from section 4? Rewrite them to say something specific.
7. Is there anything that just restates something else or adds no information? Cut it.
