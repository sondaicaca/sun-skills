---
name: youtube-transcript-extractor
description: "Turns a YouTube URL into a cleaned transcript, metadata, 5-bullet summary, hook, and competitor analysis."
---

# youtube-transcript-extractor

Turn a YouTube URL into a **complete, cited research package**: cleaned full transcript, video metadata, a 5-bullet summary, the verbatim 0–30s hook, and (in competitor mode) a structural outline with CTAs and engagement hooks. Standalone — no chain needed; the user copies the result straight into their notes, brief, or content pipeline.

> **Tier B — claude-sonnet.** Mechanical extraction plus structured summarization. No financial or security reasoning.

## Local floor (runtime-adapter)
The free YouTube timedtext caption API (via yt-dlp) is the CEILING, not a dependency. When captions are
absent, gated, or unavailable, FLOOR: **download audio with yt-dlp (`--extract-audio`) and transcribe LOCALLY with
whisper.cpp / faster-whisper offline** — same cleaning + metadata pipeline, no key, no network beyond the public
video fetch. Routed by `capability_router.py` (probe → best reachable → degrade to local whisper). Pattern:
`runtime-adapter-mandate` + `local-model-fallback`; cite `_tools/LOCAL-FLOOR.md` (Speech/TTS + Research rungs).
Degraded output is honest (ASR transcript flagged as machine-transcribed, lower fidelity), never a hard fail.

**The job this skill exists to do well:** most "transcribe this video" output is thin because it dumps raw VTT with timestamps and stutters, or summarizes without citing what the video actually said. This skill is opinionated about *depth* — every package carries verified metadata (so the user knows whether they're reading a 2019 / 500-view clip or a 2025 / 2M-view hit), a deduplicated readable transcript (rolling-caption stutter removed), and at least three quoted lines with timestamps. If the output could have been written without ever fetching the actual captions, it failed.

---

## When to use / when not to

**Use it** whenever a user drops a YouTube URL and asks anything about its content — what it argues, how it opens, what its hook is, how a competitor structures their video, or just "what does this say". Trigger on casual phrasing too ("read this for me", "tldr this video").

**Don't use it** for: live-streaming or unreleased videos (no captions yet → `browser-automation`), audio-only podcasts not on YouTube (→ a dedicated podcast transcriber), translating non-English captions into a polished script (→ `translation-pipeline` after this skill).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `url`, `mode`, `language`. Anything missing → infer-and-proceed: default `mode=summary`, `language=en`, `cleanup=true`. Never stall on `mode` — produce a summary package and note that competitor/pipeline modes are available.

**Step 2 — Validate the URL.** Confirm it matches `youtube.com/watch`, `youtu.be/`, or `youtube.com/shorts/`. If it's a playlist URL → ask the user for a single video, or confirm batch (one-at-a-time loop).

**Step 3 — Install yt-dlp if absent.** Check with `yt-dlp --version 2>/dev/null || pip install yt-dlp --break-system-packages -q`. Never assume presence.

**Step 4 — Extract captions (auto first, manual fallback).** See *Extraction craft*. If both fail → report the restriction; offer `browser-automation` with a signed-in cookie jar.

**Step 5 — Clean the VTT into a readable transcript.** Run the dedup pipeline (see *Cleaning craft*) — rolling-caption duplicates are the #1 reason raw transcripts read as stutter.

**Step 6 — Pull metadata.** Title, channel, views, duration, upload date — always required, never optional. Downstream skills behave badly without it.

**Step 7 — Build the mode-specific output.** Summary mode → 5-bullet digest + 3 quoted lines. Competitor mode → hook verbatim + structural outline + CTA + engagement hooks. Pipeline mode → cleaned full text to `/tmp/transcript_<video_id>.md` for the next skill. Full-text mode → cleaned transcript inline (truncate display, save full to disk).

**Step 8 — Quality check + cleanup.** Run the checklist below. On pass: copy `/tmp/transcript_*.md` to the user's output dir if requested, then delete temp files (`rm -f /tmp/yt_*.vtt /tmp/yt_*.json`). If any check fails, fix before delivery.

---

## Extraction craft

### Auto-captions first (zero-auth, fastest)

```bash
yt-dlp --write-auto-sub --sub-lang en --skip-download \
  --sub-format vtt --output "/tmp/yt_%(id)s.%(ext)s" \
  "VIDEO_URL"
```

Check `/tmp/` for the `.vtt`. **If the file is under 100 bytes, treat as failed extraction** — age-gated, private, or members-only videos silently produce empty VTTs or 403s. Fall through to the manual track.

### Manual subtitle fallback

```bash
yt-dlp --write-sub --sub-lang en --skip-download \
  --sub-format vtt --output "/tmp/yt_%(id)s.%(ext)s" \
  "VIDEO_URL"
```

If both auto and manual produce nothing usable → stop, report to user, suggest `browser-automation` (2.19) with a logged-in cookie jar.

### Language guard (silent substitution is the trap)

`--sub-lang en` falls back to the video's primary language if English captions don't exist — and yt-dlp doesn't warn loudly. **After cleaning, scan the first 200 chars of the transcript for non-ASCII characters**; if found, surface a clear warning ("English captions unavailable — transcript is in [detected language]"), and offer to translate or proceed in source.

---

## Cleaning craft

VTT format is built for video playback, not reading. Three things need to be stripped before the transcript is readable:

1. **Header + timestamps** — every `WEBVTT`, `00:00:01.000 --> 00:00:03.000`, and bare-digit cue index line.
2. **Inline HTML tags** — `<c>`, `<i>`, color tags, etc.
3. **Rolling-caption duplicates** — auto-captions overlap: each cue repeats the last 2–3 words of the previous one. Without dedup, the output reads as stutter every 5–10 words.

```python
import re, glob
vtt_files = sorted(glob.glob("/tmp/yt_*.vtt"))
raw = open(vtt_files[0], encoding="utf-8").read()
lines = raw.split('\n')
transcript_lines = []
seen = set()
for line in lines:
    line = line.strip()
    if not line or line.startswith('WEBVTT') or '-->' in line or line.isdigit():
        continue
    clean = re.sub(r'<[^>]+>', '', line)
    if clean and clean not in seen:
        transcript_lines.append(clean)
        seen.add(clean)
transcript = ' '.join(transcript_lines)
```

The `seen` set is what kills the stutter. If you skip it, the output is broken — fix it before delivery, do not ship.

### Metadata extraction (always, never optional)

```bash
yt-dlp --dump-json "VIDEO_URL" | python3 -c "
import json,sys; d=json.load(sys.stdin)
print(f'Title: {d[\"title\"]}')
print(f'Channel: {d[\"channel\"]}')
print(f'Duration: {d[\"duration_string\"]}')
print(f'Views: {d.get(\"view_count\",\"N/A\")}')
print(f'Upload: {d[\"upload_date\"]}')
"
```

A transcript without title + channel + upload date is a footgun — downstream analysis can't tell a 500-view 2019 clip from a 2M-view 2025 hit, and conclusions flip.

---

## Mode craft

| Mode | What the output is | When to pick it |
|---|---|---|
| `summary` (default) | 5 bullets + 3 quoted lines + hook verbatim | User asked "what does this say / cover" |
| `competitor` | Hook verbatim + beat-by-beat structure + CTA + engagement hooks | User is researching how a successful video is built |
| `pipeline` | Full cleaned transcript saved to disk + path returned | Output is feeding `retention-architecture` / `content-research-writer` |
| `full-text` | Cleaned full transcript inline (display-truncated, full saved to disk) | User explicitly wants the whole thing |

For `competitor` mode, the structural outline names each beat with its timestamp range — `Hook (0:00–0:30)`, `Promise (0:30–1:10)`, `Proof 1`, `Proof 2`, etc. — and ends with the exact CTA wording. This is what makes the analysis usable for the user's own scripting.

---

## Output format

Always deliver all sections, in this order. Never deliver an outline in place of the package.

```
## YOUTUBE TRANSCRIPT — [title]

### 1. METADATA
Title · Channel · Duration · Views · Upload date · URL

### 2. MODE
summary | competitor | pipeline | full-text

### 3. TRANSCRIPT SUMMARY
- [key point 1]
- [key point 2]
- [key point 3]
- [key point 4]
- [key point 5]

### 4. HOOK (0:00–0:30)
[verbatim opening — exact words]

### 5. STRUCTURE  (competitor mode only)
- 0:00–0:30 HOOK — [what happens]
- 0:30–1:10 PROMISE — [...]
- ...
- final 15% CTA — "[exact ask]"
Engagement hooks: [list]

### 6. KEY QUOTES
- "[quote]" ~mm:ss
- "[quote]" ~mm:ss
- "[quote]" ~mm:ss

### 7. FULL TRANSCRIPT PATH
/tmp/transcript_<video_id>.md  (or "inline above" / "not saved")

### 8. QUALITY CHECK
[the checklist, each line ticked or fixed]
```

---

## Worked example

**Input:** *"get transcript from this YouTube video https://youtu.be/Q06XIV2AB3w and tell me what the hook is"* — mode: summary (default), language: en.

### 1. METADATA
Title: **"The Hole So Deep They Got Scared and Stopped"** · Channel: *Deep Earth Docs* · Duration: 0:58 · Views: 2,140,000 · Upload date: 2025-03-14 · URL: https://youtu.be/Q06XIV2AB3w

### 2. MODE
summary

### 3. TRANSCRIPT SUMMARY
- In 1970, Soviet scientists started the Kola Superdeep Borehole in the Arctic with the goal of drilling as deep as humanly possible.
- After 19 years they reached 7.5 miles down — deeper than the deepest point of any ocean.
- At that depth the rock hit 356 °F, hotter than predicted, and behaved plastically — squeezing the borehole shut.
- They also found unexpected free water at depths where it was not supposed to exist.
- The project was abandoned when heat exceeded equipment tolerance; the hole was welded shut and remains the deepest physical point humans have reached.

### 4. HOOK (0:00–0:30)
> "There's a hole so deep, the people digging it got scared — and stopped. In 1970, Soviet scientists started drilling in the Arctic. The goal was simple: go as deep as humanly possible. They didn't tell anyone how strange it would get down there."

### 5. STRUCTURE
*(not requested — `competitor` mode)*

### 6. KEY QUOTES
- "The hole reached 7.5 miles straight down. That's deeper than the ocean." ~0:18
- "Down there, the rock was 356 degrees. The stone turned plastic, like soft clay." ~0:27
- "The deepest point humans have ever reached is now a sealed hole in the Arctic — and we've still only scratched 0.2% of the way to Earth's center." ~0:48

### 7. FULL TRANSCRIPT PATH
Not saved (summary mode). To save the full cleaned transcript, re-run with `mode=full-text` or `mode=pipeline`.

### 8. QUALITY CHECK
- Metadata complete (title, channel, views, duration, date) ✅
- Transcript deduplicated — no rolling-caption stutter ✅
- First 200 chars are ASCII — English captions confirmed ✅
- Hook is verbatim from the first 30s ✅
- At least 3 quoted lines with timestamps ✅
- Temp `/tmp/yt_*.vtt` removed after extraction ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped after the structural pass | Step 8 forbids shipping an outline — always produce all sections fully written, including 5 summary bullets and 3 quoted lines |
| Empty / 403 transcript from age-gated or private video | yt-dlp silently produces an empty `.vtt` | After Step 4 check file size; <100 bytes → treat as failed and offer `browser-automation` with cookies |
| Transcript reads as stutter ("the the the people people digging digging") | Rolling-caption dedup skipped or broken | Always run the `seen` set in the cleaning step; verify by scanning output for triple-repeated tokens |
| Non-English transcript returned with no warning | `--sub-lang en` silently falls back to source language | Scan first 200 chars for non-ASCII; surface a clear warning and offer translation or source-language proceed |
| Downstream skill gets the transcript but no title/date | Metadata extraction (Step 6) skipped | Metadata is mandatory — never pass transcript alone to `retention-architecture` or `content-research-writer` |
| Summary written without ever quoting the actual video | Model summarized from the topic, not the captions | At least 3 KEY QUOTES with timestamps are mandatory — they are the proof the captions were read |
| Temp `.vtt` and `.md` files accumulate in `/tmp/` | Cleanup step skipped across sessions | Step 8 always runs `rm -f /tmp/yt_*.vtt /tmp/yt_*.json`; if full transcript was saved, copy to user output dir first |
| User wanted competitor analysis, got generic summary | Mode defaulted to `summary` silently | When the user's intent is clearly competitor research ("how does this video open / structure / hook"), promote `mode=competitor` and note the override |

---

## Quality check

- Metadata block contains title, channel, duration, views, and upload date — none `N/A` unless yt-dlp returned `N/A`
- Transcript has no rolling-caption duplicates (no token triple-repeats)
- First 200 chars are ASCII (or a language-warning is surfaced)
- HOOK section quotes the actual first 30 seconds verbatim
- At least 3 KEY QUOTES with `~mm:ss` timestamps
- In `competitor` mode: structural outline names every beat with a timestamp range and ends with the exact CTA wording
- Temp files cleaned (or full transcript copied out then deleted) per the `cleanup` flag

---

## Integration

**Standalone** — produces a complete research package alone. Optionally:
- Fed by `topic-trend-research` (4.14) — supplies competitor video URLs to extract.
- Feeds into `retention-architecture` (4.15), `content-research-writer` (5.13), `video-script-engine` — paste the FULL TRANSCRIPT path or the STRUCTURE section directly as reference input.
- Pairs with `browser-automation` (2.19) as a fallback path when captions are gated.
