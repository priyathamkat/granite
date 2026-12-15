# granite

A skill that makes coding agents write clearly, so you can follow what they found and did without having watched them work. It works with Claude Code and Codex.

When a model writes up its work, it has usually just read dozens of pages, opened files and made up names for things. You saw none of that, so the write-up is full of references you can't follow. This skill makes the model write for a reader who wasn't there: explain what it found, say what the findings mean for what you're doing, and drop the tics that make text read as AI-written.

## Before and after

Asked to research competitors for a sales tool, a model without the skill writes something like this:

> Tandem and Lumora both cover this. Only Tandem's Relay supports BYO-model, and Lumora gates it behind Enterprise. Pricing converges around $35–40/seat above Growth.

With the skill:

> Two competitors already offer this. Tandem is a young startup selling almost exactly what you're building. Lumora is an older company that mainly sells call recording to support centers, and its sales product is a recent add-on.
>
> Tandem is the one to watch. It lets customers use their own AI model on its $39-per-user plan, while Lumora saves that for enterprise deals. But its most common complaint is the thing your product most has to get right: it writes data into the wrong custom CRM fields.

The second version drops the product's internal names, says who the two companies are, and ends with what the finding means for the reader's own product.

## What the skill covers

- **Writing for a reader who wasn't there.** Before writing, the model works out what it learned during the task that you don't know, and explains only what each point needs. It doesn't explain things someone in your role already knows.
- **Saying what findings mean.** Each finding that matters comes with what it means for your goal, placed next to the finding instead of in a summary section at the end.
- **No em dashes.**
- **No slop.** A list of words, phrases and sentence patterns that sound impressive but say little, such as "It's not X, it's Y" framing, groups of three, and closing summaries that repeat the answer.
- **A checklist** the model runs before sending.

The full rules are in [skills/writing-style/SKILL.md](skills/writing-style/SKILL.md).

## Install

### Claude Code

```
/plugin marketplace add priyathamkat/granite
/plugin install granite@granite
```

### Codex

```bash
codex plugin marketplace add priyathamkat/granite
```

```bash
codex plugin add granite@granite
```

### Anywhere else

The skill is a single Markdown file. Copy `skills/writing-style/SKILL.md` into your agent's skills folder, or paste it into a system prompt.

## Make it yours

Writing taste is personal. Fork the repo and edit `SKILL.md`: add the words that bother you, remove rules you disagree with, or swap the examples for ones from your own work.

## License

MIT
