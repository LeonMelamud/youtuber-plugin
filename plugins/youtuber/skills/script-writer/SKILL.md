---
name: script-writer
description: Turn a video brief into a complete, shootable YouTube script with timecodes, on-screen cues, B-roll notes and retention checkpoints. Use this skill whenever the user asks for a video script, an outline for a video, "write the episode", a talking-head or screen-recording narration, or wants an existing script tightened or re-paced. Also use when a brief exists and the next step is production — don't hand back bullet points when a script is what's needed.
---

# Script Writer

A script here is a **shooting document**, not an essay. It gets read off a teleprompter for talking-head segments and used as a beat sheet for screen recordings. Optimise for what the mouth and the timeline need, not for what reads well on a page.

## Before writing

Require a filled video brief. Look for one in the working repo first (`content/episodes/<slug>/brief.md`); if none exists, write one from `templates/video-brief.md` next to this skill, using what's available, and flag any assumption you had to invent — a script built on a guessed audience wastes a whole shoot.

Then get the hook from the `hook-writer` skill. The hook fixes the video's promise; everything downstream must pay it off.

## Structure

```
0:00–0:15   COLD OPEN     Hook. Talking head or mid-action. No intro.
0:15–0:45   STAKES        Who this is for, why now, what breaks without it.
0:45–1:00   PROMISE       One line: what they leave with. Never list chapters.
1:00–?      BODY          3–5 beats. One idea each. See below.
            THE FAILURE   30–60s: what you tried that didn't work, and why.
            PAYOFF        The receipt. Numbers on screen, artifact linked.
            ONE CTA       A single ask, placed at the value peak. See below.
final 20s   END SCREEN    Room for the card. Not a second ask.
```

## Where the one CTA goes

The channel runs **one** ask per video. That rule doesn't change — its placement does.

Put it at the **value-delivery peak, roughly 60–75% of runtime**: the moment immediately after the receipt lands, when the promise made in the hook has visibly been paid. That's where the viewer is thinking "that was worth it," and it converts materially better than an end-of-video ask, which only reaches the viewers who were going to subscribe anyway.

Rules that follow from that:

- **One sentence.** A CTA long enough to break the flow shows up as a cliff in the retention curve. A short one shows up as a ripple.
- **Tied to the content, never generic.** "If you're the person who has to answer for the agent bill, this channel is that job" — not "smash subscribe".
- **Never both mid and end.** Two asks is the failure mode; the end screen is a *location*, not a second CTA. If the ask is mid-video, the outro just names the artifact.
- **Never before the payoff.** Asking for a subscription before the receipt is asking on credit.
- Mark the CTA's timecode explicitly in the script so `retention-analyst` can check the curve at that exact second afterwards.

For Shorts: no spoken CTA at all. It costs completion, and completion is the ranking signal.

## Body beats

Each beat is 90–150 seconds and follows: **claim → show → so-what**.

- **Claim** — one sentence, spoken to camera or over a static frame.
- **Show** — the terminal, the diff, the graph, the dashboard. Real footage, not slides, wherever possible.
- **So-what** — translate to the viewer's job. Engineering leaders need the org-level implication; engineers need the file path.

Between beats, insert a **retention checkpoint**: a re-hook that names what's coming next in concrete terms ("that fixed the cost, and broke CI — here's what that looked like"). Never a chapter card alone.

## Pacing rules

- Target **150 words per minute** of spoken narration. Calculate and state runtime per section.
- No sentence over ~25 words. Read it aloud; if you'd need a breath mid-sentence, split it.
- A visual change (cut, zoom, overlay, B-roll) at least every 15 seconds. Mark them.
- Numbers get said *and* shown. Every number on screen also appears in the description.
- Contractions everywhere. Written-English registers as stiff on camera.

## Compliance guard

This channel is run by someone with employer confidentiality obligations in regulated fintech. While drafting, actively flag anything that would expose customer names, real internal data, proprietary detection logic, unredacted repo/ticket contents, or unreleased roadmap. Replace with synthetic equivalents and add an on-screen note that figures are reconstructed. Raise these in a `## Flags` section at the end rather than silently rewriting — the author needs to know what was changed.

## Output format

ALWAYS use this exact template:

```
# [Working title]
**Runtime estimate:** X:XX · **Pillar:** [one of the four] · **Format:** [long-form / short]

---
### [0:00] COLD OPEN
**VO:** spoken words exactly as they'll be read.
**VISUAL:** what's on screen.
**TEXT ON SCREEN:** "..." (≤5 words)
**B-ROLL:** ...

### [0:15] STAKES
...
---

## Shot list
- [ ] Talking head — cold open + payoff (same setup, same shirt)
- [ ] Screen capture — ...

## Description draft
[3 lines + artifact link + timestamps]

## Flags
- [anything that needs the author's judgment before shooting]
```

## Handing off to production

The script ends at "shootable". When the user moves to footage and the session exposes media tooling, route rather than improvise — see `media-pipeline` for the current map. In short: real footage that needs cutting, filler-word removal and captions goes to `video-use`; generated visuals and animated overlays go to HyperFrames; a lower-third or animated quote is the `motion-graphics` route; a rendered cut gets checked with `generated-video-qa`.

Two things the script itself must carry for that handoff to work:

- **Mark every on-screen text cue with its intended position**, not just its wording. "TEXT ON SCREEN: `63%` (upper third, clear of the lower band)" — captions and lower-thirds collide with burned text otherwise, and that's discovered at render time.
- **Note the language.** If the piece is Hebrew, `hebrew-media-rules` must be read before anything is rendered — RTL failures surface at render, not at author time, and burned captions can't be fixed afterwards.

## Failure modes to avoid

- **Teaching before earning.** Don't define terms in the first 90 seconds; the audience is senior. Define in motion, when the term first becomes load-bearing.
- **The tour.** Walking through a tool's UI menu by menu. Show only what the claim requires.
- **Burying the failure.** The "what didn't work" beat is the credibility engine. It goes in the body, not in an afterthought at the end.
- **Multiple CTAs.** Pick one. Subscribe *or* the artifact link *or* the comment prompt.
