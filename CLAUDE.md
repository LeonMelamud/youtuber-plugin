# Repo instructions

This repo holds the `youtuber` plugin and the channel's working content.

**The channel's editorial rules are not in this file.** They live in `plugins/youtuber/skills/channel-context/SKILL.md` so they travel with the plugin. Read that skill before producing anything for the channel — briefs, packaging, scripts, thumbnails, clips.

## Layout

- `plugins/youtuber/` — the plugin. Edit skills and commands here; nothing channel-specific belongs outside `channel-context`.
- `content/idea-backlog.md` — ranked ideas. Pull from the top, don't invent new ones mid-session.
- `content/episodes/<slug>/` — `brief.md`, `packaging.md`, `script.md`, `thumbnails.md`, `clips.json`.

## Changing the plugin

After editing anything under `plugins/`, run `claude plugin validate .` from the repo root, then restart the session to pick up the changes (installed plugins are cached).
