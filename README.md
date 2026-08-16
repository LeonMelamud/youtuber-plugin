# YouTube Studio

![YouTube Studio](assets/banner.jpg)

A Claude Code plugin that runs a technical YouTube channel end to end — idea to published video to derived Shorts — plus the channel's own working content.

This repo is two things at once:

- **`plugins/youtuber/`** — the distributable plugin (skills + commands). Ships nothing channel-specific except the editorial rules in `channel-context`.
- **`content/`** — the actual working files: the idea backlog and one folder per episode. Yours, not the plugin's.

## Install

```bash
claude plugin marketplace add ~/projects/youtuber
claude plugin install youtuber@youtube-studio
```

Restart the session. Skills appear namespaced as `youtuber:<skill>`, commands as `/youtuber:<command>`.

## Daily use

| Command | You get |
|---|---|
| `/youtuber:ideate 6` | Six ranked, on-pillar ideas + the rejects + a "needs a receipt first" capture list |
| `/youtuber:brief 1` | Backlog idea #1 filled into a complete brief, with receipts and a confidentiality check |
| `/youtuber:package` | Two title/thumbnail/hook packages, scored, with a recommendation |
| `/youtuber:script` | Full shootable script — timecodes, shot list, CTA placement, description draft |
| `/youtuber:thumbnails` | Three visual directions + generation prompts + safe-zone check + the shot to capture |
| `/youtuber:titles video.mp4` | Beat-synced word drops burned onto footage — measured, not eyeballed |
| `/youtuber:metadata` | Copy-paste upload package — title, description, validated chapters, tags, cards, pinned comment |
| `/youtuber:clips transcript.txt` | Ranked JSON of 25–55s Shorts with hooks, captions and vertical framing |
| `/youtuber:retention` | Curve diagnosis → three ranked fixes, plus any rewatch spike handed to `clips` |

Plain English works too — the skills carry their own triggers, so "why does this video's retention drop early?" reaches `retention-analyst` without a command.

## Standing order of operations

**Idea → brief → package → script → shoot → edit → metadata → publish → clips → review.**

Packaging comes *before* the script on purpose. If a title and thumbnail worth clicking can't be written, the video isn't ready — and finding that out before filming saves the whole shoot.

The loop closes at the end: `retention-analyst` hands rewatch spikes to `clip-selector` and its findings to `ideate`. A channel that skips the review step makes the same mistake twelve times.

## Media stack

This plugin decides and writes; it doesn't render. When the session has the media stack installed, the skills route to it instead of improvising: `video-use` for real footage, HyperFrames for generated visuals, `motion-graphics` for overlays, `embedded-captions` for burn-in, `generated-video-qa` for checking a render, and an image model (`magnific` or equivalent) for actually generating thumbnails.

Every integration is optional-if-present — the plugin degrades to writing prompts and shot lists when the tools aren't there. Two rules hold whenever they are: hosted generation spends credits, so it asks first, and nothing is ever published without explicit approval.

Hebrew pieces route through `hebrew-media-rules` before any render — RTL failures surface at render time and burned captions can't be fixed afterwards.

## Structure

```
youtuber/
├── .claude-plugin/marketplace.json     single-plugin marketplace
├── plugins/youtuber/
│   ├── .claude-plugin/plugin.json
│   ├── commands/                       ideate · brief · package · script · thumbnails ·
│   │                                   titles · metadata · clips · retention
│   └── skills/
│       ├── channel-context/            positioning, pillars, non-negotiable rules
│       ├── ideate/                     ranked on-pillar ideas, backlog refill
│       ├── hook-writer/                first 15s + title + thumbnail text
│       ├── script-writer/              brief → shootable script, CTA placement
│       │   └── templates/video-brief.md
│       ├── thumbnail-concepts/         three directions, safe zones, image check
│       ├── kinetic-text/               word drops: timing, words, design, validation
│       │   └── references/             validation.md · repair-and-delivery.md
│       ├── upload-metadata/            title, description, validated chapters, tags
│       ├── clip-selector/              transcript → Shorts JSON + vertical framing
│       │   └── references/n8n-longform-to-shorts.md
│       └── retention-analyst/          curve diagnosis → three fixes
└── content/
    ├── idea-backlog.md                 12 ranked ideas, receipts already exist
    └── episodes/                       one folder per video
```

## Assumptions baked in

Three calls, all changeable in `plugins/youtuber/skills/channel-context/SKILL.md`:

- **Niche:** agentic engineering for regulated enterprises — governance, cost, rollout reality, build-alongs.
- **Language:** English primary, Hebrew reserved for local-community pieces.
- **Format:** screen recording led, talking-head cold open and payoff.
