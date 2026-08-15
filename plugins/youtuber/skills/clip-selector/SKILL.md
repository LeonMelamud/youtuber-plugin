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
      "rationale": "Opens on a number that shouldn't be true, resolves with the cause inside 40s."
    }
  ],
  "excluded": [
    { "start": "00:14:02.000", "reason": "names a customer" }
  ]
}
```

When a human asks conversationally, present the same data as a readable table plus the rationale, and offer the JSON on request.

## Notes for the pipeline

The full build sheet for the n8n long-form → Shorts workflow — node-by-node config, FFmpeg commands, the approval gate — is in `references/n8n-longform-to-shorts.md` next to this skill. Read it when asked to build, debug or explain that pipeline.

- Timestamps must be `HH:MM:SS.mmm` so FFmpeg can consume them directly without conversion.
- Never return clips whose `end` exceeds the transcript's final timestamp.
- If fewer than three clips clear the threshold, return what qualifies and say so in `excluded` — padding the list with weak clips trains the channel's audience to swipe.
