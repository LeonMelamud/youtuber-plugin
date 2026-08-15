---
name: upload-metadata
description: Produce the complete copy-paste upload package for a finished video — title, description, chapters, tags, cards, end screens, pinned comment and Shorts metadata. Use whenever the user is about to upload, says "metadata", "description", "chapters", "timestamps", "tags", "what do I put in the description", "upload package", or has a finished script/export and needs everything YouTube Studio asks for. Also use to fix an already-published video's metadata.
---

# Upload Metadata

The last mile. A finished video with lazy metadata gets fewer impressions than a worse video with good metadata, because chapters and description text are what the recommendation system reads to decide what the video is *about*.

Read `channel-context` first — the receipts rule and the artifact rule both land in the description.

## Chapters — the hard rules

YouTube silently refuses to render chapters if any of these is violated. Check all five before returning:

1. **The first timestamp must be `0:00`.** Not `0:01`, not `0:15`. This is the single most common failure.
2. **At least three timestamps.** Fewer and chapters don't activate at all.
3. **Each chapter ≥ 10 seconds.** A 6-second chapter kills the whole set, not just itself.
4. **Ascending order**, colons not commas — `1:23`, never `1,23`.
5. **Format:** `0:00 Title` or `0:00 - Title`. Both work.

**Practical count:** 5–15 chapters regardless of runtime. Past ~20 it reads as clutter and helps nothing.

**Name the topic, not the conclusion.** Chapter titles are indexed as searchable text, so they should read the way a viewer would describe the section to a colleague. `Why we left Copilot` beats `The migration decision`. Use the audience's vocabulary — this channel's viewers search "AI agents" and "MCP", not "LLM autonomy".

Chapter titles are also a confidentiality surface. Run the same check as the script: no customer names, no internal system names.

### Edge cases

| Situation | What to do |
|---|---|
| Video under ~40s | Chapters are impossible (3 × 10s + headroom). Omit them; don't ship a broken set. |
| Shorts | No chapters. No cards, no end screens. See the Shorts section below. |
| Long dense build-along | Cap at 15. Group setup steps into one chapter rather than one per command. |
| A chapter would run 6–9s | Merge it into its neighbour. Never round the timestamp to fake 10s — the stamp must match the real cut. |
| Re-upload / fixed version | Chapters must be re-derived from the new export; timestamps shift even on a small recut. |

## Title

≤ 60 characters so it isn't truncated in search and on mobile. Front-load the load-bearing words — the tail is what gets cut. Use the title chosen during packaging (`hook-writer`); if it exceeds 60, tighten it here rather than inventing a new promise the video doesn't pay off.

## Description

```
[Line 1] The claim, restated. This is what shows above "…more" — treat it as the second hook.
[Line 2] Who it's for and what they leave with.
[Line 3] The artifact link. No email gate.

[blank]
CHAPTERS
0:00 ...

[blank]
Numbers cited in this video:
- [every on-screen figure, with its source or "reconstructed"]

[blank]
[Related video links, channel links]
```

The first ~150 characters are the only part most viewers see. Do not open with "In this video I..." — that spends the visible portion on nothing.

**Channel-specific requirement:** every number shown on screen appears here in text, and any reconstructed figure is labelled as reconstructed. That's the receipts rule applied to the description.

## Tags

Low weight in ranking now — YouTube's own guidance is that tags mainly help with common misspellings of the topic. Ship 8–12 anyway; they cost nothing:

- 2–3 exact-topic tags (`claude code hooks`, `mcp governance`)
- 2–3 broader category tags (`ai engineering`, `devtools`)
- 2–3 audience tags (`engineering leadership`, `platform engineering`)
- Any genuine misspelling risk

Don't tag competitor channel names or unrelated trending terms. It doesn't work and it's a policy risk.

## Cards and end screens

- **Cards:** 1–2 maximum, placed at a moment where the tangent is *mentioned*, not at a random interval. A card during the value peak costs more retention than it earns clicks.
- **End screen:** last 20 seconds, and the script must have footage that accommodates it — a talking-head payoff with dead space on one side, not a hard cut to black. If the script didn't plan for it, say so; that's a note for the next shoot, not something to fake.
- **Subscribe CTA:** the channel runs **one** CTA per video. See `script-writer` for placement — the end screen is a location, not a second ask.

## Pinned comment

One per video, written at upload. Best uses, in order: the artifact link again (top comment is more clickable than the description), the caveat that didn't fit on screen, or a genuine question that invites the specific expertise in the audience. Not "let me know what you think".

## Shorts metadata

Different game:

- Title carries almost the whole load — it's the searchable surface and it shows over the video. ≤ 40 characters.
- 3–5 hashtags, in the title or the first description line. `#Shorts` is no longer required and doesn't help.
- No chapters, no cards, no end screens.
- Description is nearly invisible; put the long-form link on line 1 anyway for the fraction who expand it.

## Hebrew versions

For local-community pieces, read the `hebrew-media-rules` skill before writing anything RTL. Do not machine-translate the English description — the claim is re-argued, not restated, and chapter titles must match the re-recorded audio's actual cuts.

## Output format

ALWAYS return a single copy-paste block per field, in YouTube Studio's own order, so nothing needs reformatting:

```
## TITLE (n/60 chars)
...

## DESCRIPTION
...

## TAGS (comma-separated)
...

## CHAPTERS — validated
✓ starts 0:00  ✓ n chapters  ✓ all ≥10s  ✓ ascending
...

## CARDS
[mm:ss] → [target], because ...

## END SCREEN
...

## PINNED COMMENT
...

## Flags
- [confidentiality, missing artifact link, anything needing a decision]
```

Save to `content/episodes/<slug>/metadata.md`.
