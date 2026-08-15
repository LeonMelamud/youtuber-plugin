---
name: retention-analyst
description: Diagnose a video's audience retention curve and turn it into specific fixes for the next video. Use whenever the user shares a retention graph, screenshot or analytics export, asks why viewers dropped off, mentions "retention", "drop-off", "AVD", "average view duration", "CTR but no watch time", "why did this video flop", or wants to know which part of a video to cut. Also use after a video has run a week, as the standing review step.
---

# Retention Analyst

The retention curve is the only honest feedback the channel gets. Everything else — views, likes, comments — is downstream of packaging. Retention tells you what the *content* did.

Read `channel-context` first. Fixes must stay inside the pillar and the format defaults.

## Before diagnosing anything: is there enough data?

Refuse to over-read a thin curve. State this plainly rather than inventing causes.

- **Under ~500 views:** the curve is noise. Report shape only if it's extreme (a cliff in the first 15s is real at any sample size); otherwise say "not enough data yet, check again at 1k views."
- **Under 24 hours old:** the early audience is subscribers, who retain far better than the eventual Browse/Suggested audience. The curve will get worse. Don't celebrate.
- **Mixed traffic sources:** Search traffic retains differently from Browse and Suggested. If Studio can split by source, read them separately — a good Search curve and a terrible Browse curve is a packaging problem, not a content problem, and the fix is the opposite one.

## Reading the shape

| Shape | What it means | The fix |
|---|---|---|
| **Steep cliff, 0:00–0:30** | The hook didn't pay off the title/thumbnail promise. This is a *packaging* failure, not a content one — the wrong people clicked, or the right people were disappointed. | Rewrite the hook against the actual title with `hook-writer`. If the title over-promised, that's the thing to change. |
| **Slow slide, 0:00–1:00** | Setup is too long. Intro, context, definitions, "before we start". | Cut to the first real beat inside 15s. Define terms in motion, later. |
| **Sharp dip mid-video** | One specific segment. Something is slow, confusing, visually flat, or out of order. | Find the timestamp, watch those 30s, name the cause. Usually it's a section with no visual change. |
| **Dip at a chapter boundary** | Often *skip-ahead*, not abandonment — viewers jumping to the part they came for. Check whether the curve recovers after the dip. | If it recovers, this is fine and the chapter titles are working. Don't "fix" it. |
| **Spike above 100%** | Rewatch. Viewers scrubbed back. This is the most valuable signal in the graph. | This is Shorts material and it tells you what the next video is about. Feed the timestamp to `clip-selector`. |
| **Flat plateau** | Healthy. Nobody is deciding to leave. | Push the plateau's start-point earlier. The goal is for it to begin at 0:30, not 2:00. |
| **Gradual even decay** | Normal. All videos decay. | Only act if the slope is steeper than the channel's own baseline. |
| **Cliff at the CTA** | Expected and acceptable if the CTA sits at the value peak. A large cliff means the ask was too long or broke the flow. | Shorten to one sentence. Never move it earlier to "catch them first" — that trades subscribers for retention and loses both. |
| **Cliff at the end-card** | Not a problem. Viewers leaving during the outro have already watched. | Ignore. Don't optimise the last 20 seconds. |

## Shorts curves are a different instrument

Do not apply the table above to Shorts.

- The decision window is **the first 1–2 seconds**, before audio registers. A Shorts curve that drops 40% by 0:02 is a first-frame problem, not a hook-script problem.
- Retention above 100% across the whole clip means **looping** — the strongest possible signal, and the reason 25–40s clips outperform 55s ones.
- Completion rate matters more than average view duration. A 30s Short at 90% beats a 55s Short at 70%.

## Procedure

1. **Get the artefact.** A screenshot of the graph is enough — read it directly. Ask for the traffic-source split and the view count if they're not visible.
2. **Establish the baseline.** Compare against this channel's own recent videos, not published averages. "50% AVD is good" is meaningless without the channel's own number.
3. **Mark every inflection** with a timestamp and classify it against the table.
4. **Open the script or the video at each timestamp** — `content/episodes/<slug>/script.md` if it exists. Name the actual content at that moment. A diagnosis without the specific segment named is a horoscope.
5. **Separate packaging failures from content failures.** High CTR + low retention = the thumbnail wrote a cheque the video didn't cash. Low CTR + high retention = the video is good and nobody clicked; re-package and consider re-uploading.
6. **Produce at most three fixes**, each tied to a timestamp and each actionable in the *next* video. Ranked.

## Output format

```
## Verdict
[One sentence: packaging problem, content problem, or healthy.]

## Confidence
[views, age, traffic split — and whether that's enough to conclude anything]

## Curve
| Time | Shape | Reading | What was on screen |
|---|---|---|---|

## The three fixes
1. [Fix] — because [timestamp + observed shape]. Applies to: [next video / this video's re-package]
2. ...
3. ...

## Shorts material
[Any >100% spike, with timestamps, ready for clip-selector]
```

## Failure modes to avoid

- **Diagnosing the curve without watching the video.** The shape says *where*, never *why*.
- **Blaming the hook for a 4-minute dip.** Early cliffs are packaging; mid dips are pacing; late dips are usually fine.
- **Reading a spike as a good segment.** A spike is a *rewatched* segment — often because it was too fast or the on-screen text was unreadable. Check which before celebrating.
- **Optimising the tail.** The last 15% of the curve is people who already converted.
