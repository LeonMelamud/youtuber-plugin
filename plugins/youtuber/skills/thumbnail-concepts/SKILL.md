---
name: thumbnail-concepts
description: Generate YouTube thumbnail directions — composition, focal subject, text overlay, colour and the exact shot to capture — plus an image-generation prompt for each. Use this skill whenever the user mentions thumbnails, cover images, "how should this look in the feed", packaging a video visually, A/B testing covers, or asks why a video has low CTR. Use it alongside hook-writer during packaging, before filming, not after.
---

# Thumbnail Concepts

The thumbnail is judged at roughly **168×94 pixels** on a phone, in under a second, next to eight competitors. Design for that size first; anything that only works at full resolution has already failed.

## Rules

1. **Three elements maximum.** One focal subject, one supporting element, one text block. A fourth element halves legibility.
2. **Text ≤ 4 words**, huge, high contrast, never overlapping the focal subject's face or the bottom-right corner (the duration stamp sits there).
3. **Do not repeat the title.** The thumbnail supplies what the title can't: the visual evidence or the emotional stakes. Together they should produce a question the viewer needs resolved.
4. **One dominant colour** that isn't in the surrounding feed. For technical channels the feed is mostly dark terminals and blue — an orange/amber or warm-red key gives separation.
5. **Faces work, but only with a real expression** matched to the content. A neutral face is worse than no face. Skepticism, alarm and dry amusement outperform generic smiling for engineering-leadership audiences.
6. **Artifacts beat abstractions.** A real graph with a visible spike, a red CI failure, a terminal with one highlighted line — these outperform icons, robots and glowing brains every time.
7. **Consistency of frame, variety of content.** Same lighting, same crop logic, same font across the channel so the audience recognises it mid-scroll.

## Procedure

1. Identify the video's single visual proof — the one frame that, if a viewer saw only that, would communicate the claim.
2. Produce **three** distinct directions, and make them genuinely different in strategy, not three colour variants:
   - **Evidence direction** — the artifact dominates (graph, diff, dashboard).
   - **Human direction** — face + reaction to the artifact, artifact smaller.
   - **Conflict direction** — two things opposed (before/after, X vs Y, red vs green).
3. For each, specify: focal subject, supporting element, text overlay, colour key, and **the exact shot to capture during filming** so nothing has to be recreated later.
4. Write an image-generation prompt for each (for use with an image model or as a brief for a designer).
5. Run the squint test: describe what remains legible at 168×94. If the text isn't readable and the subject isn't identifiable, revise before presenting.

## Output format

ALWAYS use this exact structure:

```
## Direction 1 — Evidence
**Focal:** ...
**Supporting:** ...
**Text overlay:** "..." (n words)
**Colour key:** #RRGGBB on #RRGGBB
**Shot to capture:** [what to film/screenshot during production]
**Squint test:** at 168×94 you see [...]
**Generation prompt:** "..."

## Direction 2 — Human
...

## Direction 3 — Conflict
...

**Recommendation:** Direction n, because [one sentence tying it to the title and hook].
```

## Anti-patterns

- Red circles and arrows on everything (reads as low-trust for a senior audience)
- Stock "AI" imagery: glowing brains, humanoid robots, blue circuit boards
- Full sentences as overlay text
- Screenshots of code small enough to be unreadable — if code appears, it's one line, blown up
- Company logos used as the focal element (legally fraught and visually inert)
