---
description: Pull an idea from the backlog and write its video brief
argument-hint: "[idea number, slug, or a topic in your own words]"
---

Read the `channel-context` skill first, then write a complete video brief.

Target: $ARGUMENTS

If that names a backlog number or slug, pull it from `content/idea-backlog.md`. If it's a raw topic, check it against the pillars first and say so if it doesn't fit one cleanly.

Fill every section of the brief template that ships with the `script-writer` skill (`templates/video-brief.md`) — especially **Receipts**, **The failure**, and the **Confidentiality check**. Leave nothing as a placeholder: if a receipt doesn't exist yet, say what evidence needs to be captured and where it would come from.

Write the finished brief to `content/episodes/<slug>/brief.md`, creating the folder. Then state in one line whether this is ready to package or what's missing.
