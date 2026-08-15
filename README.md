# YouTube Studio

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
| `/youtuber:brief 1` | Backlog idea #1 filled into a complete brief, with receipts and a confidentiality check |
| `/youtuber:package` | Two title/thumbnail/hook packages, scored, with a recommendation |
| `/youtuber:script` | Full shootable script — timecodes, shot list, description draft |
| `/youtuber:thumbnails` | Three visual directions + generation prompts + the shot to capture while filming |
| `/youtuber:clips transcript.txt` | Ranked JSON of 25–55s Shorts with hooks and captions |

Plain English works too — the skills carry their own triggers, so "why does this video's retention drop early?" reaches `hook-writer` without a command.

## Standing order of operations

**Brief → package → script → shoot → edit → transcript → clips.**

Packaging comes *before* the script on purpose. If a title and thumbnail worth clicking can't be written, the video isn't ready — and finding that out before filming saves the whole shoot.

## Structure

```
youtuber/
├── .claude-plugin/marketplace.json     single-plugin marketplace
├── plugins/youtuber/
│   ├── .claude-plugin/plugin.json
│   ├── commands/                       brief · package · script · thumbnails · clips
│   └── skills/
│       ├── channel-context/            positioning, pillars, non-negotiable rules
│       ├── hook-writer/                first 15s + title + thumbnail text
│       ├── script-writer/              brief → shootable script
│       │   └── templates/video-brief.md
│       ├── thumbnail-concepts/         three visual directions
│       └── clip-selector/              transcript → Shorts JSON
│           └── references/n8n-longform-to-shorts.md
└── content/
    ├── idea-backlog.md                 12 ranked ideas, receipts already exist
    └── episodes/                       one folder per video
```

## Assumptions baked in

Three calls, all changeable in `plugins/youtuber/skills/channel-context/SKILL.md`:

- **Niche:** agentic engineering for regulated enterprises — governance, cost, rollout reality, build-alongs.
- **Language:** English primary, Hebrew reserved for local-community pieces.
- **Format:** screen recording led, talking-head cold open and payoff.
