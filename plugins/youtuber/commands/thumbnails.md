---
description: Three thumbnail directions with generation prompts and the shot to capture
argument-hint: "[episode slug, or leave blank for the current episode]"
---

Read the `channel-context` skill, then use `thumbnail-concepts`.

Episode: $ARGUMENTS

Load the brief and packaging from `content/episodes/<slug>/`. The thumbnail must not restate the chosen title — it supplies the visual evidence the title can't.

Produce three genuinely different directions (evidence / human / conflict) in the skill's exact output format, each with focal subject, supporting element, text overlay, colour key, the exact shot to capture during filming, the squint test at 168×94, and an image-generation prompt.

Save to `content/episodes/<slug>/thumbnails.md`, and list the shots to capture as a checklist the shoot can work from.
