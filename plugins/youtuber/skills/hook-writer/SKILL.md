---
name: hook-writer
description: Write and stress-test YouTube hooks — the first 3–15 seconds of a video — plus the matching title and thumbnail text so the three form one coherent package. Use this skill whenever the user is writing a video opening, a cold open, a title, a "packaging" pass, a Short's first line, or asks why a video's retention drops early, even if they don't say the word "hook". Also use it before any full script is written, since the hook constrains the script.
---

# Hook Writer

The hook is the highest-leverage 15 seconds in the entire production. Editing, lighting and pacing move retention by single digits; packaging (title + thumbnail + hook) moves it by multiples. Treat this as the first thing written and the last thing revised.

## The packaging triangle

Title, thumbnail and hook must carry **one idea from three angles**. If the hook reads the title out loud, the viewer has learned nothing in the first three seconds and leaves.

- **Title** = the promise or the tension
- **Thumbnail** = the visual proof or the stakes
- **Hook** = the reason the promise is credible *right now*

**Example — one idea, three angles:**
- Title: `I gave 92 developers AI agents. Here's the bill.`
- Thumbnail: a cost graph with a visible spike, four words: `THE $ SPIKE`
- Hook: "Week three, the bill was four times week one. Nobody had written more code."

## Structure of the first 15 seconds

```
0:00–0:03  CLAIM      One sentence. The most surprising true thing you know.
0:03–0:08  STAKES     Why it matters / who it happened to. Concrete, numeric.
0:08–0:15  PROMISE    What the viewer walks out with, and the price in minutes.
```

Then open a loop you close later ("the fix was one line, but not the line you'd guess") and cut immediately into content. No channel intro, no logo sting, no "before we start."

## Hook patterns that work for technical/leadership content

1. **Result-first** — "This one hook file cut our agent spend 63%." Best when the number is genuinely surprising.
2. **Contradiction** — "Everyone tells you to route to the cheapest model. We tried it and costs went *up*." Best when you're contradicting advice the audience has already heard.
3. **Cost of inaction** — "There's a supply-chain attack vector in your agent setup right now, and it's not the model." Best for governance topics. Use sparingly; it burns trust if the payoff is mild.
4. **Demonstration** — start mid-action, screen already moving, narration explaining what's happening. Best for build-alongs. Zero setup, the doing *is* the hook.
5. **Credential-as-stakes** — "I run AI transformation for a fintech with 92 developers and EU regulators. Here's what I'm not allowed to do." Use rarely — once every ~6 videos — or it reads as bragging.

## Banned openings

These reliably cost 10–20% of the first-30-second audience:

- "Hey guys / what's up everyone"
- "In this video I'm going to show you..."
- "Before we get started, make sure to subscribe"
- Any definition ("So what *is* MCP?") — define it later, in motion
- Apologising for the gap since the last upload
- Slow logo animation of any length

## Writing procedure

1. Read the brief. Extract the single most surprising *true, receipted* fact. That's the claim — nothing else can be.
2. Write **five** hook variants across at least three different patterns above. Don't polish; generate.
3. Score each on the checklist below and keep the top two.
4. Write the matching title (≤60 chars, front-loaded, no clickbait the video doesn't pay off) and thumbnail text (≤4 words) for each survivor.
5. Present both complete packages side by side with a one-line recommendation and why.

## Scoring checklist

Score each variant 0–2 on each; anything under 8/12 gets rewritten.

| Criterion | Asks |
|---|---|
| Specificity | Is there a number, name, or artifact in the first sentence? |
| Surprise | Would a knowledgeable viewer raise an eyebrow, not nod? |
| Speed | Does the claim land before word 15? |
| Stakes | Is it clear who gets hurt or helped? |
| Credibility | Is the receipt visible or promised within 60s? |
| Loop | Is something deliberately left unanswered? |

## Output format

ALWAYS return this exact structure:

```
## Package A — [pattern name]
**Title:** ...
**Thumbnail text:** ...
**Hook (0:00–0:15):**
> [spoken lines, with (visual: ...) cues inline]
**Score:** 10/12 — [one line on the weak criterion]

## Package B — [different pattern]
...

**Recommendation:** [A or B] because [one sentence].
```

## Shorts variant

For Shorts the whole structure compresses into ~2 seconds and the loop must close inside 45s. First frame must contain the payoff visually (the graph, the terminal, the face) — vertical viewers swipe before audio registers. Write the last line first; the Short exists to deliver it.
