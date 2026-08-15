# Validation recipes

Runnable measurements. All assume `ffmpeg`/`ffprobe` plus Python with numpy, scipy and Pillow. None require librosa.

---

## Does the music have a pulse?

```python
import numpy as np, wave
w = wave.open("aud.wav"); sr = w.getframerate()
x = np.frombuffer(w.readframes(w.getnframes()), np.int16).astype(float)/32768
hop, win = 256, 1024
nf = 1 + (len(x)-win)//hop
S = np.abs(np.fft.rfft(np.stack([x[i*hop:i*hop+win]*np.hanning(win) for i in range(nf)]), axis=1))
flux = np.maximum(0, np.diff(S, axis=0)).sum(1); flux = (flux-flux.mean())/flux.std()
fe = sr/hop

dur = len(x)/sr
ac = np.correlate(flux, flux, 'full')[len(flux)-1:]
ac[:int(0.30*fe)] = 0                            # ignore lags under 0.30s
lo, hi = int(60/200*fe), int(60/60*fe)           # search 60-200 BPM
period = (lo + np.argmax(ac[lo:hi]))/fe

# phase = the grid offset whose beats best coincide with onsets;
# its mean onset strength IS the confidence number.
def grid_strength(ph):
    idx = (np.arange(ph, dur, period)*fe).astype(int)
    return flux[idx[idx < len(flux)]].mean()

phase = max(np.arange(0, period, 0.01), key=grid_strength)
strength = grid_strength(phase)
print(f"{60/period:.1f} BPM   phase {phase:.2f}s   grid strength {strength:.2f}")
```

**Read the grid strength, not just the BPM.** Under ~0.3 means there is no usable pulse — switch to event sync below. A confident number attached to weak evidence is how you end up locking words to silence.

---

## Event sync: where audio impact and picture agree

```python
# audio: low band only — 20-200 Hz is what a viewer feels
freq = np.fft.rfftfreq(win, 1/sr)
e = S[:, (freq >= 20) & (freq < 200)].sum(1)
fl = np.maximum(0, np.diff(e)); fl = (fl-fl.mean())/fl.std()
from scipy.signal import find_peaks
pk, _ = find_peaks(fl, height=4.0, distance=int(0.35*fe))
audio_hits = pk/fe
```

```python
# picture: mean absolute frame difference
prev, motion = None, []
for frame in stream(video):                       # rgb frames
    g = frame.mean(2)
    motion.append(0 if prev is None else np.abs(g-prev).mean()); prev = g
motion = np.array(motion)
mp, _ = find_peaks(motion, height=motion.mean()+motion.std(), distance=8)
visual_hits = mp/fps
```

```python
# intersect — agreement within 0.20s is a real hit
hits = [round((a+v)/2, 2) for a in audio_hits
        for v in [min(visual_hits, key=lambda z: abs(z-a))] if abs(v-a) <= 0.20]
```

Then drop hits closer than ~1.5s apart, keeping the stronger one.

---

## Did the text land on the beat?

**Wrong way** — counting bright pixels in the finished frame. The subject's own colour (a cream blazer, a white shirt, a bright screen) is counted as text and moves the apparent onset. This produced a false "+0.375s late" on a word that was exactly on time.

**Right way** — diff against the pre-text version:

```python
sig = np.array([np.abs(a[Y0:Y1] - b[Y0:Y1]).mean()
                for a, b in zip(stream(before), stream(after))])
t = np.arange(len(sig))/fps
for hit, word in beats:
    lo, hi = int((hit-0.6)*fps), int((hit+0.5)*fps)
    seg = sig[lo:hi]
    at = t[lo + int(np.nonzero(seg >= seg.max()*0.96)[0][0])]
    print(f"{word:<15}{hit:6.2f}{at:8.2f}{at-hit:+.3f}s")
```

Expect every word within one frame. Two caveats that look like errors and aren't:
- A **scale-settle** animation inflates the diff slightly after the hit — longest words show the largest apparent lag.
- A **brightening background** grows the scrim's absolute delta. Both are artifacts of the measurement, not the timing.

---

## Continuity at a splice

Where untouched frames meet rebuilt ones:

```bash
ffmpeg -ss 14.2 -t 1.2 -i V.mp4 \
  -vf "tblend=all_mode=difference,signalstats,metadata=print:key=lavfi.signalstats.YAVG:file=m.txt" \
  -f null -
```

Run for both versions and compare per-frame. Curves should track within a few tenths. A spike at the boundary is a visible one-frame pop — fix before shipping.

`metadata=print` writes at *info* level, so `-v error` silences it. Use `file=` and read it back.

---

## Is a segment frozen?

Same motion metric. A drop from ~4–6 to ~0.003 means a held frame. This matters because a frozen tail can be rebuilt from a single corrected still instead of frame-by-frame.

---

## Delivery checklist

```bash
ffprobe -v error -show_entries format=duration \
  -show_entries stream=codec_name,profile,pix_fmt,width,height,nb_frames,sample_rate \
  -of default=noprint_wrappers=1 out.mp4

ffmpeg -v error -i out.mp4 -f null -                       # silence = decodes clean
ffmpeg -i out.mp4 -af loudnorm=I=-14:TP=-1:print_format=summary -f null - 2>&1 | grep Input
```

| Field | Required |
|---|---|
| `pix_fmt` | `yuv420p`. `yuv444p` has poor hardware-decoder support — stutters or refuses in QuickTime, Safari and PowerPoint-embedded playback |
| `profile` | High, level 4.0 for 720p |
| duration / `nb_frames` | identical to source |
| `sample_rate` | 48000 |
| loudness | −14 LUFS / −1 dBTP |

Safe re-encode that fixes format without touching content:

```bash
ffmpeg -i in.mp4 -c:v libx264 -preset slow -crf 16 -pix_fmt yuv420p \
  -profile:v high -level 4.0 -c:a aac -ar 48000 -b:a 192k \
  -movflags +faststart out_V<N+1>.mp4
```

Do **not** add `-shortest` when muxing a frame sequence against a source's audio — it silently drops the last frame.

Stream-copy audio (`-c:a copy`) whenever loudness was already correct; re-encoding only loses quality.

---

## Prove the change to a human

A change confined to a few seconds is invisible on playback — the viewer sees an unchanged opening and reports "nothing happened". Ship one of these every time:

```bash
# side-by-side of the changed section (drawtext is often not compiled in;
# render label strips with Pillow and vstack them instead)
ffmpeg -ss 13.8 -i old.mp4 -ss 13.8 -i new.mp4 -i label.png \
  -filter_complex "[0:v]scale=640:360[l];[1:v]scale=640:360[r];[l][r]hstack[s];[2:v][s]vstack" \
  -an -c:v libx264 -crf 18 -pix_fmt yuv420p compare.mp4
```

A contact sheet of every beat, built with Pillow, is usually better than a clip: it is one image, it scans in seconds, and it doubles as the review artifact.
