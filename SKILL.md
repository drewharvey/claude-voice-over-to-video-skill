---
name: voice-over-to-video
description: Turn a voice-over audio file (mp3, wav, m4a, flac, etc.) into a finished MP4 where animated visuals are timed to the narration. Trigger when the user asks to make a video from a voice-over, turn a narration or recording into an animated video, build a video around an audio track, produce an animated explainer from audio, or any "audio in, complete video out" request. Do not trigger when the user only wants a transcript (use whisper-transcribe instead) or only wants a single standalone animation (use html-animation instead). Also trigger on meta-questions about the skill itself — "what can this skill do", "how does voice-over-to-video work", "how do I use this skill" — and answer from this file's contents.
---

# Voice-Over to Video Skill

Orchestrate a voice-over recording into a finished MP4: timestamped transcript → textual storyboard → rendered animations → assembled video with the original audio track. This skill is the conductor; it composes two upstream skills (`whisper-transcribe`, `html-animation`) plus `ffmpeg` rather than re-implementing them.

The default workflow is **iterative, not one-shot**. A complete run progresses through three approval gates and produces three artifacts in order:

1. **Textual storyboard** — the first thing the user sees
2. **Rendered animations** — same layout as the storyboard, with each scene now an HTML animation
3. **Export** — either silent per-scene MP4s or the full muxed video with audio

Stay at each gate until the user explicitly approves moving on. Do not advance gates automatically.

## How this skill composes with others

This skill assumes two sibling skills are installed and active in the conversation: `whisper-transcribe` (drives the local Whisper CLI) and `html-animation` (produces h2v-ready HTML animations). Their guidance is loaded automatically when their triggers fire, so the natural flow is:

- Hand transcription work to `whisper-transcribe`'s contract — canonical command, model selection, JSON output, `--output_dir` hygiene
- Hand animation generation to `html-animation`'s contract — file template, `h2v-duration` meta, `### Multi-animation runs` visual continuity, controls bar
- Layer the orchestration on top: storyboarding, gate management, ffmpeg assembly

If either sibling skill is missing, tell the user before starting — output quality drops sharply without them. Don't try to re-implement either from memory.

## Before running: check dependencies

Three CLIs are required end-to-end. Check each before the first run in a session:

```bash
command -v whisper   # transcription
command -v h2v       # HTML → MP4
command -v ffmpeg    # assembly, audio mux (also Whisper's audio decoder)
```

If any are missing, point at the right installer:

- `whisper` — `pip install -U openai-whisper` (see `whisper-transcribe` for full guidance)
- `h2v` — clone and `npm install -g` from https://github.com/drewharvey/html-to-video (see `html-animation` for full guidance)
- `ffmpeg` — system package manager (`brew install ffmpeg`, `apt install ffmpeg`, etc.)

Don't install without confirmation — every step mutates the user's environment.

## Gate 1 — Textual storyboard

The first artifact the user sees. Transcription and segmentation happen silently as preparatory work — don't surface the raw transcript or ask the user to review Whisper's output word by word.

**Behind the scenes:**

1. Run Whisper per `whisper-transcribe`'s contract. Default to `--model base`; bump to `small` / `medium` only when the user mentions accuracy, non-English audio, accents, or noisy recordings. Always `--output_format json`, always pass `--output_dir` (use a hidden directory like `./.vo2v/` so the working tree stays clean).
2. Cluster Whisper's sentence-ish segments into **scenes**. A scene is a semantic unit: one concept = one scene, even if it spans 30s and ten Whisper segments. Cover the audio with no gaps and no overlaps.
3. For each scene, write a one-paragraph prose brief — the *idea* of the animation, not HTML.

**Storyboard format** (this is what you show the user):

```
Scene 1 — 0:00.0 – 0:04.7 (4.7s)
"Imagine you're trying to ship a feature, but every commit has to wait for the staging branch to free up."
Brief: A queue of three pull requests stacked vertically. The top one labeled "MERGING" with a slow progress bar; the others sit in muted gray with "WAITING" labels. The bar stalls about two-thirds of the way and holds, underscoring the bottleneck.

Scene 2 — 0:04.7 – 0:11.3 (6.6s)
"What if every PR could spin up its own isolated environment, in parallel?"
Brief: The same stack of PRs, now each fanning out horizontally into its own labeled bubble ("env-1", "env-2", "env-3") with simultaneous green checkmarks. Staggered entrance, all bubbles resolving within ~2s.
```

Surface the full storyboard at once — not scene by scene. Then ask for feedback. Common iterations: refine a brief, re-cluster scene boundaries, fix a misheard transcript word that landed in a brief. Stay on this gate until the user signs off.

## Gate 2 — Rendered animations

Generate one HTML file per approved scene, following `html-animation`'s conventions. Critical:

- Pick **one palette and motion language for the whole set** — see `html-animation`'s `### Multi-animation runs` section. Carry palette, typography, surface conventions, and motion across every file so the final video reads as one piece, not five different aesthetics stitched together.
- Each file's `<meta name="h2v-duration" content="Xs">` must match the scene's transcript duration to **sub-second precision** (`4.7s`, not `5s`). Per-scene rounding drifts across long voice-overs and the audio ends up out of sync.
- For **short scenes (<2s)**, `html-animation`'s default 300–800ms entrance delay + 1–2s end hold won't fit. Compress the entrance, drop the hold, and tell `html-animation` explicitly: *"scene 4 is 1.8s — compress timing, no end hold."*
- For **long scenes (>15s)**, single-shot animations get stale. Sub-phase the motion: a primary reveal, a transformation, a settle.
- Output to a dedicated directory (e.g. `./animations/`) with descriptive filenames matching the storyboard ideas — `the-bottleneck.html`, `parallel-envs.html` — not `scene-1.html`. Filenames carry through to MP4 output and `h2v review`'s preview index.

**Don't run `h2v export` at this gate.** All previewing happens in the browser against the HTML files. This is a two-pass review:

### Per-scene review

Preview the HTML directly with `h2v review <directory>` — it embeds every animation as an iframe on one page with reload/replay controls. Present the rendered set in the same layout as the storyboard (scene number, timestamps, narration sentence) plus the now-live animation. The user iterates per-scene: *"redo scene 5, the timing feels off"*, *"scene 3 should use the secondary accent"*. This pass catches *does each animation work on its own*.

### Soundtrack preview

Once per-scene review settles, generate a **soundtrack preview** HTML so the user can hear the narration *with* the animations in sequence. This catches what `h2v review` can't: pacing against the voice-over — *"the visuals land a beat too early on scene 4."*

Write a single HTML file (e.g. `./.vo2v/preview.html`) containing:

- An `<audio controls>` element loading the original voice-over
- A scene navigator strip — one button per scene, labeled with its title and timestamp range
- An iframe slot that displays the current scene's animation
- A JS driver that:
  - Listens to the audio's `timeupdate` event; when playback crosses into a new scene's time range, swaps the iframe `src` to that scene's HTML so its animation restarts from frame 0 in sync with the audio
  - On scene-button click, sets `audio.currentTime = sceneStart` and swaps the iframe; playback continues (or starts, if paused)

No scrubbing — scene buttons are the only seek surface. That's deliberate: jumping to a scene boundary means audio time and animation time both start at 0 for that scene, which lines them up naturally. Arbitrary mid-scene seeks would require fast-forwarding the animation, which `html-animation`'s template doesn't support.

Open the preview for the user. Pacing feedback feeds back into the storyboard (re-time, re-cluster) or per-scene HTML (compress, sub-phase, hold longer). **Regenerate the preview whenever scenes change** — added, reordered, re-timed, renamed. The driver references scenes by file path and time range, so it goes stale fast.

Stay on gate 2 until the user signs off on both per-scene look *and* soundtrack pacing.

## Gate 3 — Export

Before any rendering starts, ask the user which output they want:

- **Silent per-scene MP4s** — one file per scene, no audio. The right output when the user wants to assemble the final video in their own NLE, or use individual scenes elsewhere.
- **Full muxed video** — concatenate the per-scene MP4s and mux in the original audio. The end-to-end deliverable.

This is a real fork, not a footnote. Both paths are first-class outputs.

**Estimate cost up front and confirm before kicking off either path.** Wall time is roughly *(sum of scene durations) × h2v's slowdown (default 6×) ÷ concurrency*, plus a few seconds for ffmpeg. Say it out loud: *"12 scenes totaling 60s of animation: roughly 6 minutes of rendering at concurrency 4, plus assembly. Proceed?"* See `html-animation`'s `### Running the export` for h2v's slowdown and concurrency guidance.

### Silent-MP4s path

```bash
h2v export ./animations/*.html --concurrency 4
```

Tell the user the output directory (`./output/` by default) and which files landed there.

### Full-muxed path

1. `h2v export` the set, same as silent path.
2. Concatenate with ffmpeg's `concat` demuxer. Segments share codec / resolution / fps by construction, so no re-encode:

   ```bash
   # concat.txt — one line per scene, in storyboard order:
   #   file 'output/the-bottleneck.mp4'
   #   file 'output/parallel-envs.mp4'
   #   ...
   ffmpeg -f concat -safe 0 -i concat.txt -c copy silent-stitched.mp4
   ```

3. Mux the original audio over the silent video. **Anchor to the audio track's duration**, not the video's — per-scene timing rounds compound across many scenes, and the audio is the canonical timeline:

   ```bash
   ffmpeg -i silent-stitched.mp4 -i original-audio.mp3 \
     -map 0:v -map 1:a -c:v copy -c:a aac -shortest final.mp4
   ```

4. Tell the user where `final.mp4` landed and report its actual duration.

If the audio is meaningfully longer or shorter than the stitched video (>200ms), surface the discrepancy before forcing `-shortest` to truncate. Usually it means a scene's `h2v-duration` doesn't match its transcript span — worth a quick audit before assembly.

## Iteration after gate 2

Common follow-ups don't require restarting the whole flow:

- **Single-scene redo** — re-generate just that HTML file with an updated brief. Don't touch the others. If you've already exported in gate 3, re-export that one scene and re-run the assembly step.
- **Audio re-record, same script** — re-transcribe, diff scene boundaries against the prior storyboard, re-time `h2v-duration` per scene. Re-generate only scenes whose duration changed materially (≥0.2s); the rest keep their HTML.
- **Audio re-record, different script** — restart from gate 1. Tell the user that's what you're doing and why.

## One-shot mode (explicit request only)

A user who says *"just make the whole video, don't ask me"* is opting out of the iteration loop. Even then:

- Confirm the total cost estimate before kicking off (transcription + N × animation generation + N × h2v render + assembly).
- Produce a storyboard internally — you need it to drive generation — but you can skip *displaying* it.
- Default the export fork to **full muxed video** unless the user specified otherwise.
- If any scene fails to render, stop and tell the user before assembly. Don't silently skip and stitch the rest.

## State

Keep storyboard, scene briefs, and timing decisions in the conversation, **not on disk**, unless the user explicitly asks to save them. Long pipelines tempt you to write `storyboard.json` "just in case" — don't. The conversation is the source of truth; disk artifacts clutter the working tree and go stale.

The only files this skill writes by default:

- Whisper's transcript JSON — in a hidden directory like `./.vo2v/`, not at the repo root
- Scene HTML files — in `./animations/` or a directory the user named
- h2v's MP4 output — `./output/` by default
- ffmpeg's final MP4 — named per the user's request

## Common mistakes to avoid

- **Skipping the storyboard gate.** Generating 12 HTML animations before the user agrees on scene segmentation wastes tokens and wall time. Always show the storyboard first.
- **Rendering MP4s at gate 2.** HTML preview via `h2v review` and the soundtrack preview is the cheap iteration surface. Save `h2v export` for gate 3.
- **Skipping the soundtrack preview.** Per-scene review catches *does this animation work*; only the audio-paired preview catches *does this animation land at the right beat in the narration*. Both matter.
- **Rounding `h2v-duration` to whole seconds.** `4.7s`, not `5s`. Drift compounds and the audio falls out of sync by the final scene.
- **Inconsistent visuals across scenes.** Drive `html-animation`'s multi-animation conventions explicitly — palette, type, surfaces — or the final video reads as a stitched anthology.
- **Persisting intermediate state to disk unprompted.** Storyboard and briefs live in the conversation unless the user asks otherwise.
- **Not anchoring the mux to audio duration.** Per-scene rounding accumulates; the audio track is the canonical timeline.
- **Defaulting to one-shot.** Most users want a guided process. Even when the user opts into one-shot, confirm the cost estimate before kicking off.
- **Surfacing the raw transcript.** Whisper's JSON is preparatory work, not a deliverable. The storyboard is the first artifact the user sees.

## Process

1. Check `whisper`, `h2v`, `ffmpeg` on `$PATH`. Confirm before installing anything.
2. Transcribe per `whisper-transcribe`'s contract. `--model base` by default, `--output_format json`, `--output_dir ./.vo2v/`. Don't surface the JSON.
3. Cluster Whisper segments into scenes. Produce the textual storyboard — sentence + timestamp + prose brief per scene.
4. Show the storyboard. Iterate until the user approves.
5. Generate HTML animations per `html-animation`'s multi-animation conventions. Set `h2v-duration` to sub-second precision for every scene.
6. Per-scene preview with `h2v review <directory>`. Iterate individual animations until each works on its own.
7. Generate the soundtrack preview HTML (audio + scene-jump navigator + sync driver). Open it for the user. Iterate on pacing — re-time, re-cluster, compress, sub-phase. Regenerate the preview whenever scenes change.
8. Once both per-scene look *and* soundtrack pacing are approved, ask the export-path question: silent per-scene MP4s, or full muxed video?
9. Estimate cost, confirm, then `h2v export` the set with appropriate `--concurrency`.
10. (Full muxed path only) `ffmpeg -f concat` to stitch, then mux audio anchored to the audio track's duration.
11. Tell the user where the artifacts landed and what the final duration is.
