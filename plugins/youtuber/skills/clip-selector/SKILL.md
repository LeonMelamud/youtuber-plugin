---
name: clip-selector
description: Find the strongest short-form clips inside a long-form transcript and return them as structured JSON with timestamps, hooks, captions and a virality rationale. Use this skill whenever the user has a transcript, recording, webinar, podcast or long video and wants Shorts, Reels, TikToks or clips pulled from it, mentions "repurpose", "cut this down", "find the good moments", or is building an automated clipping pipeline. This skill is also the reasoning step inside the n8n long-form → shorts workflow, so use it when asked what prompt that node should run.
---

# Clip Selector

Extract self-contained short-form moments from a long-form transcript. The output is consumed both by humans and by an automated pipeline, so it must be valid JSON with nothing around it when running in automation mode.

## What makes a clip work

A clip is not "an interesting part". It's a **complete unit** — it opens with tension and closes with resolution, and it makes sense to someone who has never seen the source video.

Score each candidate 1–10 across:

| Dimension | Weight | What earns a high score |
|---|---|---|
| **Standalone** | ×3 | No unexplained pronouns, no "as I mentioned earlier", no dependency on prior context |
| **Tension** | ×2 | Opens with a problem, a contradiction, or a number that shouldn't be true |
| **Payoff** | ×2 | Resolves inside the clip. A cliffhanger with no resolution reads as bait |
| **Specificity** | ×2 | Contains a concrete number, name, file, or failure — not a general opinion |
| **Visual** | ×1 | Something is happening on screen worth watching vertically |

Composite score = weighted average. Only return clips scoring ≥ 6.5.

## Selection rules

- **Duration 25–55 seconds.** Under 25 feels thin; over 60 loses completion rate, and completion is the ranking signal that matters.
- **Cut on natural boundaries.** Start at the beginning of a sentence, end at the end of one. Trim any leading filler ("so", "um", "and basically") from the in-point.
- **Maximum 5 clips per source**, and they must not overlap. Ranked best-first.
- **Rewrite the hook.** The spoken first line is almost never the right opening line. Supply an overlay hook (≤8 words) that goes on screen at 0:00 — the audio can stay as-is.
- **Prefer the failure moments.** Segments where something broke, cost more than expected, or contradicted the plan consistently outperform explanation segments.
- **Skip anything with confidentiality risk** — customer names, internal data, unreleased detail. Flag it in `excluded` rather than silently dropping it, so the author knows a strong moment was passed over and why.

## Output format

In automation mode (called from n8n or any pipeline), return **only** this JSON — no prose, no markdown fences, no preamble:

```json
{
  "source": "episode-slug",
  "clips": [
    {
      "rank": 1,
      "start": "00:07:12.400",
      "end": "00:07:51.900",
      "duration_sec": 39.5,
      "score": 8.6,
      "scores": { "standalone": 9, "tension": 9, "payoff": 8, "specificity": 9, "visual": 7 },
      "overlay_hook": "The bill 4x'd in one week",
      "title": "Why agent costs spike before they drop",
      "caption": "Week 3 was 4x week 1 and nobody wrote more code. Full breakdown in the long-form.",
      "hashtags": ["#aiengineering", "#claudecode", "#devtools"],
      "b_roll_cue": "cost graph, spike centred",
      "framing": {
        "crop_bias": "left",
        "caption_y_px": 1420,
        "croppable": true,
        "note": "talking head, no essential screen detail"
      },
      "rationale": "Opens on a number that shouldn't be true, resolves with the cause inside 40s."
    }
  ],
  "excluded": [
    { "start": "00:14:02.000", "reason": "names a customer" }
  ]
}
```

When a human asks conversationally, present the same data as a readable table plus the rationale, and offer the JSON on request.

## Vertical framing and caption placement

A clip that reads perfectly in the transcript still fails if the reframe puts the subject or the captions under the Shorts player's own UI. Canvas is **1080×1920**.

| Zone | Reservation | What sits there |
|---|---|---|
| **Right rail** | ~150 px | Like, dislike, comment, share, the rotating channel avatar |
| **Bottom band** | ~350–450 px | Channel handle, title, description, the "Subscribe" chip |
| **Top band** | ~120 px | Search and menu affordances |

Practical consequences for every clip returned:

- **Burned captions belong in the middle third**, roughly 300–500 px above the bottom edge — high enough to clear the metadata band, low enough not to cover the face. Never bottom-anchored; that's where the platform draws its own text.
- **Subject-safe crop is left-of-centre.** The right rail eats the right edge, so a centred crop of a talking head puts the face under the buttons. Bias the reframe left.
- **The overlay hook goes upper-middle**, below the top band and above the subject.
- If the source moment has essential on-screen detail (a terminal line, a graph label) that can't survive a 9:16 crop, say so in the clip's entry. Some strong moments are simply not croppable — a letterboxed 16:9 panel inside the vertical frame is the fallback, and it costs completion rate, so only propose it when the visual *is* the point.

These reservations are measured from the rendered player, not published by YouTube. Treat them as conservative floors.

## Producing the clips, not just selecting them

Selection is this skill's job; cutting is not. When the user wants the actual files and the session exposes media tooling, hand off rather than reinventing:

| Need | Route to |
|---|---|
| Cut, reframe, caption, colour, filler-word removal from real footage | the `video-use` route in `media-pipeline` |
| Burned captions on an existing cut | the `embedded-captions` route |
| Vertical short-form output in both 9:16 and 16:9 | the `yuv-viral-video` route |
| A lower-third, animated quote or alpha overlay for the clip | the `motion-graphics` route |
| Checking a rendered clip before it ships | the `generated-video-qa` skill |

Use whatever these are named in the current session; if none are present, return the JSON and the FFmpeg-ready timestamps and say the cutting step is manual.

**If the source audio is Hebrew, read `hebrew-media-rules` before any caption is burned.** Hebrew word-level transcription is materially worse than English across every engine, and burned captions cannot be fixed after the render — the transcript needs a corrections pass and human approval first. This applies to the local-community pieces the channel occasionally ships.

## Notes for the pipeline

The full build sheet for the n8n long-form → Shorts workflow — node-by-node config, FFmpeg commands, the approval gate — is in `references/n8n-longform-to-shorts.md` next to this skill. Read it when asked to build, debug or explain that pipeline.

- Timestamps must be `HH:MM:SS.mmm` so FFmpeg can consume them directly without conversion.
- Never return clips whose `end` exceeds the transcript's final timestamp.
- If fewer than three clips clear the threshold, return what qualifies and say so in `excluded` — padding the list with weak clips trains the channel's audience to swipe.
