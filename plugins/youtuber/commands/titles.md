---
description: Beat-synced word drops or titles burned onto an existing video
argument-hint: "[path to the video, plus the words if you have them]"
---

Read the `channel-context` skill, then use `kinetic-text`.

Target: $ARGUMENTS

Do the measurements **before** rendering anything — a wrong render teaches nothing that couldn't have been computed:

1. **Timing.** Estimate tempo and read the confidence. If there's no steady pulse, sync to points where a low-band audio impact and a visual motion peak agree within 0.20s. Irregular spacing is correct when the music is irregular.
2. **Legibility.** Measure max luminance in the intended text band at each word's timestamp. If it's near the text colour, the text will vanish there — fix it with a dark edge, not by moving the text.
3. **Placement.** Text may cross the subject's body, never the face.

Confirm the word list, the sync points and the output filename with the user before the first render. Write `final_*_V<N+1>.mp4` — never overwrite.

After rendering, verify by differencing against the source to isolate the text (counting bright pixels lies), check every splice for a pop, and run the delivery checklist. Then **ship a contact sheet or side-by-side** — do not just report that it's done.
