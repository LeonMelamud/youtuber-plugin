# n8n Pipeline — Long-form → Shorts

Build sheet for the workflow that turns a finished long-form export into three scheduled Shorts with zero manual clipping.

## Flow

```
Google Drive Trigger (new file in /raw-exports)
        ↓
Download file  →  Extract audio (FFmpeg, exec node)
        ↓
Transcribe (Whisper API, word-level timestamps)
        ↓
Claude — clip-selector skill  →  JSON: up to 5 clips
        ↓
Split Out (one item per clip)
        ↓
FFmpeg cut + vertical reframe (1080×1920, subject-safe crop)
        ↓
Captions (Submagic API — or burn-in via FFmpeg from the Whisper word timings)
        ↓
Upload to Drive /shorts-ready
        ↓
Approval gate (Slack message with preview link + Approve / Reject buttons)
        ↓
Schedule (Buffer / Ayrshare — staggered 48h apart)
        ↓
Log row to Sheets: clip, score, hook, publish time, later: views/retention
```

## Node-by-node

| # | Node | Key config |
|---|---|---|
| 1 | Google Drive Trigger | Watch folder `/raw-exports`, poll 5 min. Filter `.mp4` only. |
| 2 | Google Drive Download | Binary output. Guard on file size — abort over 4 GB and notify. |
| 3 | Execute Command | `ffmpeg -i in.mp4 -vn -ac 1 -ar 16000 -c:a pcm_s16le out.wav` — mono 16 kHz is what Whisper wants and it cuts upload time hard. |
| 4 | HTTP Request → Whisper | `response_format=verbose_json`, `timestamp_granularities[]=word`. Store full response; word timings are reused for captions in step 8. |
| 5 | HTTP Request → Anthropic | System prompt = the body of the `clip-selector` SKILL.md (the file this reference sits under). User message = the transcript. Add `"Return only valid JSON."` Model: Sonnet is sufficient and materially cheaper than Opus for this. |
| 6 | Code | `JSON.parse` with a try/catch. On parse failure, retry once with a repair prompt, then route to the Slack error branch — never fail silently. |
| 7 | Split Out | Field `clips`. Everything downstream runs per clip. |
| 8 | Execute Command | Cut: `ffmpeg -ss {{start}} -to {{end}} -i in.mp4 -c copy clip.mp4`. Reframe: scale + crop to 1080×1920. For talking-head sources a static centre crop is fine; for screen recordings use a 60/40 stacked layout (screen top, face bottom) rather than cropping the terminal to illegibility. |
| 9 | HTTP Request → Submagic | Upload + caption template. Fallback: burn captions with FFmpeg `subtitles=` from an SRT generated off the step-4 word timings. |
| 10 | Google Drive Upload | `/shorts-ready/{{episode-slug}}/` |
| 11 | Slack | Message with preview link, `overlay_hook`, score and rationale. Interactive Approve / Reject. **Keep this gate.** Fully autonomous publishing to a personal brand channel is not worth the tail risk. |
| 12 | Scheduler | Buffer or Ayrshare. Stagger 48h. Caption = `caption` + `hashtags` from the JSON. |
| 13 | Google Sheets | Append: episode, rank, score, hook, publish time. Backfill views/retention weekly — this is what tells you whether `clip-selector`'s scoring correlates with reality. |

## Cost per episode (rough, 12-minute source)

| Step | Estimate |
|---|---|
| Whisper transcription | ~$0.07 |
| Claude clip selection | ~$0.03–0.08 |
| Captions (Submagic) | subscription, not per-clip |
| FFmpeg / n8n compute | self-hosted, negligible |

Under $0.20 per episode for the intelligence layer. The binding constraint is filming, not automation.

## Failure handling

- **Whisper timeout on long files** — chunk at 10-minute boundaries with 5s overlap, merge with an offset applied to timestamps.
- **Clip boundaries mid-word** — snap in/out points to the nearest word boundary from the Whisper word timings before cutting.
- **`-c copy` producing a black first frame** — keyframe misalignment. Re-encode that clip with `-c:v libx264 -preset fast` instead of stream-copying.
- **Fewer than 3 clips returned** — do not lower the threshold. Notify in Slack; a weak episode should produce fewer Shorts, not worse ones.

## Feedback loop (build this in month two)

Once ~20 clips have published, join the Sheets performance data back to the stored scores and check whether `clip-selector`'s composite score predicts retention. If it doesn't, the weights in the skill are wrong — adjust them there, not in the workflow. Keeping the scoring logic in the skill file rather than embedded in an n8n node is the whole reason it's tunable.
