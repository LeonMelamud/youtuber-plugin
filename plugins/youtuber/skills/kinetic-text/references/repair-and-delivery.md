# Repairing a baked render, and getting it into the deck

Techniques for fixing a finished MP4 when no editable project exists — AI-generated footage, a render whose source is gone, a client's final export.

---

## Moving something that is baked into the pixels

Assume a logo, badge or word sits in the wrong place and there is no project file. Do **not** reach for AI inpainting first. Check whether the original content is recoverable.

### 1. Find out whether the region is static

Run the motion metric. If the underlying frame is unchanging — and title cards, end cards and held tails usually are — the content behind the overlay exists in a **neighbouring frame** where the overlay hadn't faded in yet.

Verify the match numerically rather than by eye. Compare a candidate clean frame against the target frame in a region **outside** the overlay, allowing for a brightness scalar:

```python
k = final[ring].mean() / clean[ring].mean()          # ring = annulus around the patch
residual = np.abs(final[ring] - clean[ring]*k).mean()
```

Residual under ~4/255 means the content is identical and only brightness differs — a dim ramp, a light decay. Patch away.

### 2. Patch with a feathered alpha

```python
a = np.zeros(shape[:2]); a[y0:y1, x0:x1] = 1.0
a = np.clip(gaussian_filter(a, 9.0)*1.25, 0, 1)[..., None]
plate = final*(1-a) + np.clip(clean*k, 0, 255)*a
```

Feathering is what makes the seam invisible. A hard rectangle always shows.

### 3. Derive the overlay's alpha matte exactly

If you have the frame **with** the overlay and the reconstructed plate **without** it, you can solve for the matte rather than tracing it:

```
final = plate·(1−α) + C·α        →      α = (final − plate) / (C − plate)
```

Average across channels, skipping channels where `|C − plate|` is small (unstable division). Median the strongly-matching pixels to get `C`, the overlay's true solid colour.

Clean the result: median filter to kill speckle, keep only the largest connected component, dilate slightly to recover antialiasing. You now have a pixel-exact, antialiased sprite you can composite anywhere.

### 4. Reproduce the entrance

Measure the original animation before replacing it. Track the overlay's bounding box per frame:

- Box constant, opacity rising → a fade (possibly with rotation).
- Box growing → a scale-in.

Measure mean alpha per frame over the box; it saturates at the sprite's **coverage fraction** (~0.38 for a starburst in its bounding square), not at 1.0. Normalise by that to get true opacity, then reapply at the new position.

### 5. Rebuild only what changed

Frames before the overlay's first appearance pass through untouched. Then check the splice with the motion-curve comparison in `validation.md` — that boundary is the one place this technique fails visibly.

For long clips, stream frames through pipes rather than writing a PNG per frame:

```python
dec = Popen([...,"-f","rawvideo","-pix_fmt","rgb24","-"], stdout=PIPE)
enc = Popen(["ffmpeg","-f","rawvideo","-pix_fmt","rgb24","-s","1280x720","-r","24",
             "-i","-","-i",SRC,"-map","0:v","-map","1:a", ..., OUT], stdin=PIPE)
```

403 frames of 720p is ~286 MB as PNGs and ~0 as a pipe.

---

## Swapping a video inside a PowerPoint deck

A `.pptx` is a ZIP. Embedded video lives at `ppt/media/media<N>.mp4`.

```bash
unzip -l deck.pptx | grep -iE "media|mp4"          # find it, check the size
```

**Confirm identity by hash** before replacing — size alone is not proof:

```bash
unzip -p deck.pptx "ppt/media/media1.mp4" | shasum -a 256
shasum -a 256 the_old_version.mp4
```

Back up, then replace **just that entry** rather than rebuilding the archive:

```bash
cp deck.pptx "BACKUP - deck with V7 embedded.pptx"
mkdir -p stage/ppt/media && cp new_V12.mp4 stage/ppt/media/media1.mp4
cd stage && zip -q ../deck.pptx "ppt/media/media1.mp4"
```

`zip` updates the single entry in place; every other part of the package is bit-identical. Keep the filename the same — relationships reference it by name (`ppt/slides/_rels/slideN.xml.rels`, types `.../media` and `.../video`).

### Verify after

```bash
unzip -t deck.pptx | tail -3                        # "No errors detected"
unzip -l deck.pptx | tail -2                        # entry count unchanged
unzip -p deck.pptx "ppt/media/media1.mp4" | shasum -a 256      # matches the new file
unzip -p deck.pptx "\[Content_Types\].xml" | python3 -c "import sys,xml.dom.minidom as m;m.parseString(sys.stdin.read())"
```

Escape the brackets in `[Content_Types].xml` — the shell treats them as a glob and silently reports "filename not matched".

Two things that stay valid across a swap: the **poster image** (a separate `image<N>` relationship, usually a still — unaffected unless frame 0 changed), and slide **timings**, provided the new file's duration is identical.

---

## Standing rules

- **Never overwrite.** `final_*_V<N+1>.mp4`. The previous version is the only ground truth for diff-based validation.
- **Delivering a file is not delivering the change.** If the asset is embedded in a deck, a site or a pipeline, the copy inside that container is what the audience sees. Say so explicitly, and offer to swap it.
