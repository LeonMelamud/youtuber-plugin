---
description: Diagnose a retention curve and turn it into three fixes for the next video
argument-hint: "[episode slug — attach the retention graph screenshot]"
---

Read the `channel-context` skill, then use `retention-analyst`.

Episode: $ARGUMENTS

If a retention graph screenshot is attached, look at it directly. If not, ask for one — plus the view count and the traffic-source split, since the diagnosis is unreliable without them.

State the confidence level before the diagnosis. Under ~500 views or under 24 hours old, say the curve isn't readable yet rather than inventing causes.

Open `content/episodes/<slug>/script.md` and name the actual content at each inflection point. A diagnosis that doesn't cite what was on screen at that timestamp is a horoscope — don't produce one.

Finish with at most three ranked fixes and any >100% spike handed off to `clip-selector` as Shorts material. Save to `content/episodes/<slug>/retention.md`.
