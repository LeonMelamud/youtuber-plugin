---
description: Copy-paste upload package — title, description, chapters, tags, cards, pinned comment
argument-hint: "[episode slug, or a path to the transcript/script]"
---

Read the `channel-context` skill, then use `upload-metadata`.

Episode: $ARGUMENTS

Load `content/episodes/<slug>/script.md` and `packaging.md`. Chapters must come from the **final export's** timestamps — if only the script is available, derive them from its timecodes and flag clearly that they need re-checking against the real cut before upload.

Validate the chapter set before returning it: first stamp `0:00`, at least three, each at least 10 seconds, ascending. State the check result explicitly rather than assuming it passed.

Every number shown on screen goes in the description as text, with reconstructed figures labelled. The artifact link goes on line 3, no gate.

Save to `content/episodes/<slug>/metadata.md`.
