---
description: Pull ranked Shorts out of a long-form transcript
argument-hint: "[path to transcript, or paste it after the command]"
---

Read the `channel-context` skill, then use `clip-selector`.

Source: $ARGUMENTS

If that's a file path, read it. If a transcript was pasted, use it directly. If neither is present, look for a transcript in `content/episodes/<slug>/`.

Return up to five non-overlapping clips of 25–55s scoring ≥ 6.5, ranked best-first, with rewritten overlay hooks. Present the readable table plus rationale for a human, and include the raw JSON block so it can be dropped straight into the n8n pipeline.

Anything with confidentiality risk goes in `excluded` with a reason — never silently dropped. Save to `content/episodes/<slug>/clips.json`.
