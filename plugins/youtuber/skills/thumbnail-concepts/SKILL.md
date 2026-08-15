---
name: thumbnail-concepts
description: Generate YouTube thumbnail directions — composition, focal subject, text overlay, colour and the exact shot to capture — plus an image-generation prompt for each. Use this skill whenever the user mentions thumbnails, cover images, "how should this look in the feed", packaging a video visually, A/B testing covers, or asks why a video has low CTR. Use it alongside hook-writer during packaging, before filming, not after.
---

# Thumbnail Concepts

The thumbnail is judged at roughly **168×94 pixels** on a phone, in under a second, next to eight competitors. Design for that size first; anything that only works at full resolution has already failed.

## Rules

1. **Three elements maximum.** One focal subject, one supporting element, one text block. A fourth element halves legibility.
2. **Text ≤ 4 words**, huge, high contrast, never overlapping the focal subject's face or the bottom-right corner (the duration stamp sits there). See the safe-zone section below for the actual pixel budget.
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

## Safe zones — where the platform's own UI lands

Canvas is **1280×720**, under 2 MB. The player and feed draw their own furniture on top of it, and anything underneath is simply gone.

| Zone | Budget | What sits there |
|---|---|---|
| **Bottom-right** | ~100 px wide × ~30 px tall | The duration stamp. Widens with runtime — `1:23:45` takes noticeably more room than `8:12`. Treat 100×30 as the reservation. |
| **Bottom edge** | ~10 px | The red progress bar on watched videos. |
| **All other edges** | ~30 px | Crop variance across surfaces. |

Keep the focal subject and every word of text inside the remaining area. Most views are on a phone, where this furniture covers proportionally more of the frame.

These figures are measured from the rendered UI rather than published by YouTube, so treat them as conservative reservations, not exact specs — leaving extra margin costs nothing.

## Verification — look at the actual image

A direction that scores well on paper still fails when rendered. Whenever a candidate image exists — generated, designed, or exported from the edit — **open and look at it** before calling the thumbnail done. Do not approve a thumbnail you have only described.

Check, in this order:

1. **Is the hero covered?** Identify the focal subject, then confirm no text block, badge, logo or supporting element overlaps it — particularly a face. A word crossing the eyes or mouth is an automatic reject; text may reach the shoulders and body, never the face.
2. **Is anything in a safe zone?** Check the bottom-right 100×30 and the outer 30 px against the table above.
3. **Squint test for real.** Describe what is still legible when the image is reduced to 168×94. If the text isn't readable or the subject isn't identifiable at that size, it has failed regardless of how it looks full-size.
4. **Contrast against a dark feed.** This channel's neighbours are dark terminals and blue UI. Confirm the key colour actually separates.

If a check fails, name the specific failure, adjust the composition or the prompt, and regenerate. Stop after three rounds and hand back the best version with the remaining issue stated — endless regeneration burns credits and rarely converges.

### Generating the image

If an image-generation tool is available in the session (the `magnific` MCP, an Adobe Express or Firefly tool, or any other image model the client exposes), offer to render the chosen direction rather than only handing over the prompt. Use whatever tool name the client actually exposes.

Two standing rules:

- **Hosted generation spends the user's credits. Ask before spending**, and generate one direction rather than all three unless asked.
- Generated output still goes through the verification checks above. Image models routinely place text over faces and clip words at the frame edge.

If no such tool is available, output the generation prompt and say which tool it's written for.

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
**Safe zones:** text sits [where]; bottom-right 100×30 clear; hero unobstructed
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
