---
description: Turn a brief into a full shootable script with timecodes and shot list
argument-hint: "[episode slug, or leave blank for the current episode]"
---

Read the `channel-context` skill, then use `script-writer`.

Episode: $ARGUMENTS

Load `content/episodes/<slug>/brief.md` and `packaging.md`. If the brief is missing, write it first in this same turn. If packaging is missing, run the hook through `hook-writer` first — the hook fixes the promise the script has to pay off.

Produce the full script in `script-writer`'s exact output format: timecoded sections, VO / VISUAL / TEXT ON SCREEN / B-ROLL per beat, runtime estimate, shot list, description draft, and the `## Flags` section.

Do not skip the **failure** beat or the confidentiality pass. Save to `content/episodes/<slug>/script.md`.
