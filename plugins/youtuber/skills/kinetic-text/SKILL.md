---
name: kinetic-text
description: Put words on top of video — beat-synced word drops, hype/power words, lower thirds, burned-in titles and end cards. Use whenever text is being animated onto existing footage, when the user says "titles", "text on the video", "hype words", "power words", "kinetic text", "captions like YouTubers do", or when on-screen text is landing at the wrong moment, sitting in the wrong place, or is hard to read. Read this BEFORE the first render — every rule here was paid for by a re-render.
---

# Kinetic Text

Putting words on footage looks trivial and is not. The three ways it goes wrong are **timing**, **wording** and **legibility**, and each has a specific cause and a specific measurement that catches it. Measure before rendering; a render cycle is minutes and a wrong one teaches you nothing you couldn't have computed.

Read `channel-context` first for the register. Route rendering through `media-pipeline` when the session has it.

---

## 1. Timing

### Establish whether the music has a pulse at all

Do **not** assume a beat grid. Estimate tempo by autocorrelating the onset envelope, then look at the **confidence**, not just the number:

- Strong, regular pulse → lock to the bar grid. Every 4 beats is the usual word cadence.
- **Weak confidence (grid strength under ~0.3) → there is no steady pulse.** Cinematic beds, ambient scores and hero openers usually have none.

Forcing an even grid onto music without a pulse is the single most common cause of "the words aren't on time". The words land on silence, and the regularity makes the mismatch *more* obvious, not less.

### When there's no pulse, sync to events

Find where **a low-frequency audio impact and a visual motion peak agree** — within ~0.20s of each other. Those are the moments a viewer perceives as a hit.

- Split the spectrum. **20–200 Hz** carries impacts (the thing you feel). Mid and high carry body and whooshes and produce far more false positives.
- Get visual motion from mean absolute frame difference; take the peaks.
- Intersect the two lists. Agreement is the signal.

Resulting spacing will be **irregular**. That is correct. Irregular spacing that follows the content beats regular spacing that ignores it.

### Anticipate the animation

The word must be **fully formed on the beat**, which means the animation starts *before* it:

```
appear at (hit − rise)   →   full opacity exactly at (hit)
```

A 0.25s rise starting *on* the beat means the word completes a quarter-second late — clearly late to the eye even when the beat itself is right. Keep the rise short (0.10–0.12s) for single words.

A 5% scale settling to 100% over ~0.18s after the hit makes the word read as *landing* rather than appearing. It is not "hype" at that magnitude, and it is what sells the sync.

### Sanity limits

| Thing | Value |
|---|---|
| Minimum gap between words | ~1.5s, or they read as a crossfade |
| Minimum legible hold, single word | ~0.7s |
| Typical | rise 0.10 · hold 1.05 · fade 0.30 |
| Hard stop | nothing may overlap an end card's fade-in |

---

## 2. Words

**Power words are single words.** "NOT ANSWERS." is a slogan; "DELEGATE" is a power word. If a phrase is unavoidable keep it to three short words.

**Never open on a negation.** A negation forces the viewer to hold two ideas — the thing and its rejection — before you have earned either. Openers state, they don't deny.

**Know which sourcing mode you're in, and say so:**

| Mode | Rule | When |
|---|---|---|
| **Verbatim** | Every word appears in the approved script or transcript | Default. Satisfies the truth contract; nothing to argue about |
| **Benefit words** | Words describe what the product actually does, drawn from real capability | Only when the author explicitly asks. Flag the shift once — it is a real change of standard, not an oversight |

Benefit words that carry weight for a senior audience name **what the viewer gets**: DELEGATE, INDEPENDENT, PROACTIVE, HOURS BACK. Words that describe the *tool* rather than the *outcome* land softer.

Watch for thin words. An abstract single word like "CLEAN" reads weak beside concrete ones; prefer the specific version ("NO REWORK", "BOARD-READY").

---

## 3. Design

### The legibility check that must happen before rendering

Measure the **maximum luminance in the text band** at each word's timestamp. If it approaches the text colour's luminance, the text will disappear there.

The classic failure: cream text over a subject wearing **cream**. Measured max was 236–250 against text at 236 — invisible, and no amount of repositioning fixes it.

### Position does not solve legibility

When the subject fills the frame top to bottom — anyone standing, most talking heads — **there is no clean band**. Moving text lower changes composition, not contrast. The **edge** does the legibility work:

- Light text needs a **dark** stroke. 3px at 68px type.
- A white border on cream text is invisible — the two are ~5% apart. If someone asks for a white border, they want the letters to *pop*; give them white fill with a dark edge and show the comparison.
- A soft scrim helps, but **size it to the word**, not a fixed band, or short words get a wide bar. Feather hard (Gaussian ~44px) so it reads as light falloff rather than a box.

### Placement

- Text may cross the subject's **body**. It may never cross the **face**.
- Keep ~30px off every frame edge; for YouTube also keep the bottom-right ~100×30 clear for the duration stamp.
- Vertical/Shorts: captions in the middle third, ~300–500px off the bottom, clear of the right ~150px action rail.

### Type

Match the family already in the piece — pull the actual colour by sampling the existing wordmark rather than guessing a hex. Single words can go large (~68px at 720p); phrases need to come down. One accent element (a rule, a keyline) is enough.

---

## 4. Fastest way to validate

Full recipes with runnable code: `references/validation.md`. The essentials:

### Isolate the overlay by differencing against the source

To check *when* text appears, do **not** count bright pixels in the frame — the subject's own colour corrupts the measurement. Diff the rendered file against the pre-text source over the text band:

```
signal(t) = mean |V_with(t) − V_without(t)|   over the text band
```

That is a pure text signal. This exact mistake produced a false "0.375s late" reading on a word that was, when measured properly, **0.000s off**. Chasing that phantom would have made the timing worse.

### Check continuity at every splice

Where untouched frames hand off to rebuilt ones, compare the motion curve of old vs new (frame-difference luminance per frame). Matching curves = clean; a spike at the boundary = a one-frame pop that will be visible.

### Standing delivery checklist

| Check | Expect |
|---|---|
| Frame count and duration | identical to source, exactly |
| `pix_fmt` | `yuv420p` — **`yuv444p` stutters or refuses to play** in QuickTime, Safari and embedded PowerPoint |
| Loudness | −14 LUFS / −1 dBTP; stream-copy the audio when it was already correct |
| Sample rate | 48 kHz |
| Decode test | `ffmpeg -v error -i out.mp4 -f null -` returns nothing |
| Regions that must not change | diff them; expect only codec noise (~1–2/255) |

### Show the change, don't describe it

When a change touches only part of the runtime, the viewer will play the file, see the untouched opening, and conclude nothing happened. **Always ship a comparison**: a contact sheet of every beat, or a side-by-side clip of the changed section. One image prevents a whole round trip.

### Never overwrite

Write `final_*_V<N+1>.mp4`. Renders get compared, and the previous version is the only ground truth for diff-based validation.
