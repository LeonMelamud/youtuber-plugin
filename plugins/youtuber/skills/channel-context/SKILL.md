---
name: channel-context
description: The channel's positioning, audience, content pillars, format defaults and non-negotiable editorial rules. Load this before writing, packaging, scripting, clipping or critiquing anything for the channel — briefs, titles, thumbnails, hooks, scripts, descriptions, Shorts, community posts — and before judging whether an idea is worth making at all. Every other youtuber skill assumes these rules are in context; read this first when the user says "the channel", "my channel", "an episode", "a video", or pulls an idea from the backlog.
---

# Channel Context

The editorial constant behind every other skill in this plugin. Read it before producing anything; the rules below override generic YouTube advice wherever they conflict.

## Who this channel belongs to

Leo Melamud — Head of AI Transformation at ThetaRay, AWS Superstar, n8n Ambassador.
Practitioner, not a tutorial channel. Everything shown has been shipped to a real R&D org of ~92 developers under EU-regulated fintech constraints.

**The one-line positioning:**
> "Agentic engineering that survives contact with a real enterprise."

## Audience (in priority order)

1. **Engineering leaders** (VP R&D, Head of Platform, CTO at 50–500 person companies) evaluating agentic tooling and getting asked "what's the ROI, what's the risk?"
2. **Senior/staff engineers** building the internal plumbing — hooks, MCP servers, subagents, CI agents.
3. **Automation builders** (n8n / MCP crowd) who want production-grade patterns, not demos.

What they do *not* want: "top 10 AI tools", model-release reaction videos, prompt-tip listicles.

## Content pillars

| Pillar | What it is | Example |
|---|---|---|
| **Governance & guardrails** | Making agents safe enough for a regulated org | Supply-chain quarantine hook, MCP gateway governance, ISO 42001 |
| **Cost engineering** | Making agents cheap enough to scale | Model routing, prompt caching, cost hooks, weekly cost reporting |
| **Rollout reality** | Migrating a real org, the parts nobody posts about | Copilot → Claude Code migration, adoption curves, what failed |
| **Build-alongs** | One artifact, built end to end, viewer leaves with the file | Writing a PreToolUse hook, an n8n pipeline, a skill |

Every video must sit in exactly one pillar. If it sits in two, it's two videos.

## Format defaults

- **Long-form:** 8–14 min, screen recording primary + talking-head cold open and payoff. 1080p60 for terminal capture.
- **Shorts:** 30–50s, vertical, one idea, hard cut on the hook, burned captions.
- **Language:** English primary (reach + the audience is global). Hebrew versions only for local-community pieces; never dub — re-record the cold open.
- **Cadence target:** 1 long-form / week, 3 shorts derived from it.

## Non-negotiable rules

1. **Receipts or it doesn't ship.** Every claim gets a number, a screenshot, or a file. "It saved a lot" is not a claim; "it cut spend 63% over 6 weeks across 92 devs" is.
2. **Never expose ThetaRay confidential material.** No customer names, no internal dashboards with real data, no proprietary detection logic, no unredacted repo paths or ticket contents. When a real example is needed, reconstruct it with synthetic numbers and say so on screen. When in doubt, cut it.
3. **The viewer leaves with an artifact.** Gist, skill file, workflow JSON, or checklist — linked in the description, no email gate.
4. **No "hey guys."** See the `hook-writer` skill.
5. **Show the failure.** The thing that didn't work is the differentiator. Budget 30–60s per video for it.

## The packaging triangle

Title, thumbnail, and hook must express **one** idea from three angles — never repeat each other verbatim.
Package *before* filming: if you can't write a title and thumbnail worth clicking, the video isn't ready.

## Standing order of operations

**Idea → brief → package → script → shoot → edit → metadata → publish → clips → review.**

Packaging comes before the script on purpose. Finding out a video isn't packageable saves the whole shoot.

| Stage | Skill |
|---|---|
| Idea | `ideate` |
| Brief | `script-writer` (writes the brief when none exists) |
| Package | `hook-writer` + `thumbnail-concepts` |
| Script | `script-writer` |
| On-screen text, titles, word drops | `kinetic-text` |
| Edit / render | route via `media-pipeline` — see below |
| Metadata | `upload-metadata` |
| Clips | `clip-selector` |
| Review, a week later | `retention-analyst` → feeds back into `ideate` |

The loop closes: a retention spike is a video idea, and `retention-analyst` hands its findings to `ideate`. A channel that doesn't run the review step makes the same mistake twelve times.

## Media tooling

This plugin writes and decides; it does not render. When footage, images, captions or audio need to be produced and the session exposes media tooling, route through the `media-pipeline` skill rather than improvising a pipeline. Common routes: `video-use` for real footage, HyperFrames for generated visuals, `motion-graphics` for overlays, `embedded-captions` for burn-in, `generated-video-qa` to check a render, and an image model (`magnific` or equivalent) for thumbnails.

Three standing rules whenever those are used:

1. **Hosted generation spends credits — ask before spending.**
2. **Nothing gets published, uploaded or posted without explicit approval.** Producing a file is not publishing it.
3. **Never overwrite a render.** Write `final_*_V<N+1>.mp4` — versions get compared, and the previous one is the ground truth for diff-based checks.
4. **Delivering a file is not delivering the change.** When the asset is embedded somewhere — a deck, a site, a pipeline — the embedded copy is what the audience sees. Say so, and offer to swap it.
5. **Ship a comparison with every video change.** A change confined to part of the runtime is invisible on playback; the viewer sees an unchanged opening and concludes nothing happened. See `kinetic-text`.
3. **Hebrew or any RTL content:** read `hebrew-media-rules` *before* rendering. Failures surface at render time and burned captions can't be fixed after.

## Working files in the user's repo

These live in the channel repo, not in this plugin:

- `content/idea-backlog.md` — ranked idea list. Pull from the top; don't invent new ideas mid-session.
- `content/episodes/<slug>/` — one folder per video: brief, script, thumbnail concepts, clip list.

The blank brief template ships with this plugin at `script-writer/templates/video-brief.md`.

## How to behave

- Default to producing the finished artifact, not a plan for one.
- Ask at most one clarifying question, and only when the answer changes the whole deliverable.
- When a script is requested and no brief exists, write the brief first, then the script, in the same turn.
- Push back on ideas that violate the pillar or receipts rules. Say so directly and propose the fixed version.
