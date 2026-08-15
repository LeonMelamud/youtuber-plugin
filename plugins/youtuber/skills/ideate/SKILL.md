---
name: ideate
description: Generate and rank new video ideas for the channel, and refill the idea backlog when it runs low. Use whenever the user asks for video ideas, "what should I make next", wants the backlog topped up, is testing whether a topic is worth a video, or brings a raw topic that needs checking against the channel's pillars. Also use to re-rank or prune an existing backlog.
---

# Ideate

The backlog is the channel's throughput constraint. It runs dry silently — the symptom is a week spent making a video that shouldn't have been made.

Read `channel-context` first. Every idea is judged against the four pillars and the receipts rule, and an idea that fails either is rejected here rather than discovered mid-script.

## The ranking formula

```
searchable pain  ×  artifact already exists  ×  nobody else can make this
```

It's a product, not a sum. A zero on any factor is a rejection, not a low score.

| Factor | Score 0 | Score high |
|---|---|---|
| **Searchable pain** | A topic nobody is looking for yet | A question the audience is being asked by their own boss this quarter |
| **Artifact exists** | Would require building something new first | The hook file, the workflow JSON, the checklist is already on disk |
| **Only you** | Any channel could make this | It requires having shipped this to a real regulated org |

The third factor is the moat. "How to write a Claude Code hook" scores zero on it — a thousand channels can make that. "The hook that quarantined a package published 40 minutes ago, and the developer friction it cost us" cannot be made by anyone who hasn't run it.

## Hard filters — reject before ranking

| Reject | Why |
|---|---|
| Spans two pillars | It's two videos. Split it and rank both. |
| No receipt, and none capturable | Violates the channel's first rule. If the receipt is *capturable*, keep the idea and name what to instrument. |
| Requires confidential material with no synthetic reconstruction | Cut it. Don't ship a vague version — a video that can't show its evidence undermines the ones that can. |
| Model-release reaction, "top N tools", prompt-tip listicle | Explicitly not what this audience wants. |
| Duplicates a live backlog item | Merge into it instead, and say which. |
| The interesting part is someone else's product | It's a review, not a practitioner video. |

## Where ideas actually come from

Don't free-associate. Mine these, in order — each one produces ideas that already pass the artifact filter:

1. **The failure log.** Anything tried in the last quarter that didn't work. Highest-converting material on this channel and the least-competed.
2. **Retention spikes.** Any >100% spike from `retention-analyst` is a moment the audience rewound. That's a video, not a Short.
3. **Questions asked twice.** Anything a colleague, a comment, or a conference attendee has asked more than once.
4. **The artifact shelf.** Walk the hooks, skills, workflows and checklists already built. Each one that shipped is a build-along that's already been made once.
5. **The regulator's questions.** Things a real audit forced the org to prove. Nobody else has this input.
6. **What was almost cut.** Segments trimmed from previous videos for length are often whole videos.

## Balance the slate

When refilling the backlog, don't return twelve governance ideas. Target roughly:

- 2 governance · 2 cost · 1 rollout · 1 build-along per six

Build-alongs are the slowest to produce and the strongest for subscriptions; keep at least one always queued. Rollout-reality pieces need a real milestone to have happened, so they arrive on their own schedule — don't force them.

## Output format

Match the existing `content/idea-backlog.md` entry shape exactly so new ideas can be pasted straight in:

```
### n. [Title as a claim, not a topic]
**Pillar:** ... · **Format:** Long-form (n min) / Short · **Artifact:** ...
[Two or three sentences: the claim, what gets shown, the tension.]
*Why it ranks here:* [one line naming which of the three factors is strongest]
```

Then, separately:

```
## Rejected
| Idea | Filter it failed |
|---|---|

## Needs a receipt first
| Idea | What to instrument or capture, and when |
```

The "needs a receipt first" table is the useful half — it turns un-makeable ideas into a capture list for work already happening.

## When the user brings their own topic

Run it through the filters out loud before ranking it. If it fails, say which filter and offer the nearest version that passes — usually the same topic narrowed to the part where there's a receipt. Don't soften a rejection into a weak yes; that's how a bad video gets made.
