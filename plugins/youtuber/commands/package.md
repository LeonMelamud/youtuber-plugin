---
description: Title + thumbnail text + hook packages, scored, with a recommendation
argument-hint: "[episode slug, or leave blank for the current episode]"
---

Read the `channel-context` skill, then use `hook-writer` to package this video.

Episode: $ARGUMENTS

Load the brief from `content/episodes/<slug>/brief.md`. If no brief exists, write one first (see the `/youtuber:brief` flow) — packaging a video with no receipts produces clickbait.

Produce two complete packages in `hook-writer`'s exact output format: title, thumbnail text, hook, score out of 12, and a one-line recommendation.

Then apply the packaging gate honestly: if neither package is worth clicking, say the video isn't ready and name what's missing rather than shipping the better of two weak options.

Save the result to `content/episodes/<slug>/packaging.md`.
