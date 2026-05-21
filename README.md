# voice-over-to-video

A Claude Code skill that turns a voice-over recording into a finished animated video. You hand Claude an audio file; you get back an MP4 where the visuals are timed to the narration.

The skill is the **conductor**, not a renderer. It drives two sibling Claude Code skills — [`whisper-transcribe`](https://github.com/drewharvey/claude-whisper-transcribe-skill) (audio → timestamped transcript) and [`html-animation`](https://github.com/drewharvey/claude-html-animation-skill) (HTML/CSS/JS animations + MP4 export via [`h2v`](https://github.com/drewharvey/html-to-video)) — plus `ffmpeg` for the final assembly. All four pieces must be installed for the end-to-end pipeline to work.

The workflow is **iterative by design**. You don't drop an audio file and walk away; you and Claude move through three approval gates together, and at any of them you can redirect the work.

## What it does

When you ask Claude to "make a video from this voice-over" (or anything similar — see the trigger list in `SKILL.md`), the skill activates and guides you through three artifacts:

1. **Textual storyboard.** Claude transcribes the audio silently, clusters the transcript into scenes, and writes a one-paragraph animation brief for each. You iterate on the briefs and the scene boundaries — *not* on raw Whisper output — until the storyboard reads right.
2. **Rendered animations.** Claude generates one HTML animation per approved scene, then opens two previews for you: `h2v review` for per-scene iteration, and a custom **soundtrack preview** that pairs the audio with the animations in sequence so you can hear the pacing. The soundtrack preview has scene-jump buttons; no scrubbing, but you can click straight to the part you're working on.
3. **Export.** A real fork: silent per-scene MP4s (for use in your own NLE), or the full muxed video with the original audio track. Claude estimates the render cost up front before committing.

The skill avoids the slow `h2v` MP4 render until the export gate — everything before that happens in the browser against HTML files, which is much cheaper to iterate against.

## Requirements

Three CLIs on `$PATH`:

- **`whisper`** — `pip install -U openai-whisper`. The local OpenAI Whisper CLI for transcription.
- **`h2v`** — clone and `npm install -g` from [html-to-video](https://github.com/drewharvey/html-to-video). The HTML-to-MP4 recorder. Requires Node 18+.
- **`ffmpeg`** — system package manager (`brew install ffmpeg`, `apt install ffmpeg`, `choco install ffmpeg`, etc.). Used for final assembly and audio mux. Also a Whisper prerequisite for audio decoding.

Two sibling Claude Code skills, installed alongside this one:

- **[`whisper-transcribe`](https://github.com/drewharvey/claude-whisper-transcribe-skill)** — drives the `whisper` CLI.
- **[`html-animation`](https://github.com/drewharvey/claude-html-animation-skill)** — drives `h2v` and authors the animation HTML.

This skill assumes both siblings are present in the same Claude Code session. Without them, Claude doesn't have the upstream contracts (model selection, animation template, multi-animation visual continuity rules, `h2v-duration` semantics) and the output quality drops sharply.

## Install

The skill's `name:` field is `voice-over-to-video`, so it must be installed at `~/.claude/skills/voice-over-to-video/` regardless of what this repo's directory is called.

These instructions assume macOS or Linux with a POSIX shell. On Windows, use WSL or substitute the equivalent PowerShell commands.

If you've never installed a Claude Code skill before, the skills directory may not exist yet. Create it once:

```bash
mkdir -p ~/.claude/skills
```

### For personal use (all projects)

Clone directly into your skills directory with the correct target name:

```bash
git clone https://github.com/drewharvey/claude-voiceover-to-video-skill.git ~/.claude/skills/voice-over-to-video
```

If you want to edit the skill while it's installed, clone anywhere and symlink it into the skills directory. **The `cd` step matters** — without it, `$(pwd)` won't point at the cloned repo and the symlink will be broken:

```bash
git clone https://github.com/drewharvey/claude-voiceover-to-video-skill.git
cd claude-voiceover-to-video-skill
ln -s "$(pwd)" ~/.claude/skills/voice-over-to-video
```

Or with an absolute path (no `cd` required):

```bash
ln -s /absolute/path/to/claude-voiceover-to-video-skill ~/.claude/skills/voice-over-to-video
```

Either way, the symlink means edits to `SKILL.md` take effect immediately — Claude Code reads the file fresh each time the skill is invoked.

To verify the symlink, run `ls -la ~/.claude/skills/voice-over-to-video/` — you should see `SKILL.md` listed. If you get "No such file or directory," the symlink is broken; `rm` it and try again.

### For a specific project

Put the skill inside your project's `.claude/skills/` directory. Anyone who clones the repo gets the skill automatically:

```bash
mkdir -p your-repo/.claude/skills/voice-over-to-video
cp SKILL.md your-repo/.claude/skills/voice-over-to-video/
```

### Don't forget the siblings

Install the other two skills the same way before testing — pipeline doesn't work without them:

```bash
git clone https://github.com/drewharvey/claude-whisper-transcribe-skill.git ~/.claude/skills/whisper-transcribe
git clone https://github.com/drewharvey/claude-html-animation-skill.git ~/.claude/skills/html-animation
```

### After installing

**Start a new Claude Code session.** Skills are registered when a session starts — an existing session won't pick up a new install. Once registered, edits to `SKILL.md` take effect on the next skill invocation without needing another restart.

## Update

**Symlinked install** — pull in your clone; the symlinked install picks up the new `SKILL.md` immediately:

```bash
cd /path/to/claude-voiceover-to-video-skill
git pull
```

**Direct clone into skills directory** — pull from inside the install location:

```bash
cd ~/.claude/skills/voice-over-to-video
git pull
```

**Project-scoped install** — copy the updated file in and commit:

```bash
cp SKILL.md /path/to/your-repo/.claude/skills/voice-over-to-video/
```

## Uninstall

**Symlinked install** — remove the link only (your clone stays put):

```bash
rm ~/.claude/skills/voice-over-to-video
```

**Direct clone into skills directory** — delete the installed copy:

```bash
rm -rf ~/.claude/skills/voice-over-to-video
```

**Project-scoped install** — delete the skill directory from the project and commit:

```bash
rm -rf your-repo/.claude/skills/voice-over-to-video
```

## Verify it works

Start a new Claude Code session in a directory with a short voice-over file (anything from 15 seconds up will do for a smoke test). Then try:

```
Make a video from voiceover.mp3
```

Claude should:

1. Confirm `whisper`, `h2v`, and `ffmpeg` are installed.
2. Transcribe the audio silently.
3. Show a textual storyboard with scenes, timestamps, narration sentences, and prose briefs. **Stop here** and ask for your feedback.

If Claude jumps straight into generating HTML or rendering MP4s without showing the storyboard first, the skill isn't activating — check that `~/.claude/skills/voice-over-to-video/SKILL.md` exists and that you started a fresh session.

## The three gates, in more detail

### Gate 1 — Textual storyboard

The transcript is preparatory work; the storyboard is the artifact. Each scene gets the narration sentence(s) it covers, its timestamp range to sub-second precision, and a prose brief describing what the viewer should see. You iterate on the briefs — tightening descriptions, re-clustering scene boundaries, fixing transcription mistakes that show up in briefs — until the storyboard reads like a script you'd be happy to direct.

### Gate 2 — Rendered animations

Claude generates one HTML file per approved scene, using a single shared palette, typography, and motion language across the whole set (the `html-animation` skill's multi-animation conventions handle this). You preview in two passes:

1. **Per-scene** with `h2v review <directory>` — embeds each animation as an iframe on a single page with reload/replay controls. Catches *does this animation work on its own*.
2. **Soundtrack preview** — a custom HTML file Claude writes to `./.vo2v/preview.html` that pairs the original audio with the scene animations. An `<audio controls>` element plus a scene-jump button strip; clicking a scene seeks the audio and restarts that scene's animation. Catches *does this animation land at the right beat in the narration*.

No MP4s are rendered at this gate — everything is HTML in the browser, which is much faster to iterate against.

### Gate 3 — Export

Before any rendering, Claude estimates the cost (e.g. *"12 scenes totaling 60s: roughly 6 minutes of rendering at concurrency 4"*) and asks which output you want:

- **Silent per-scene MP4s** — one file per scene, no audio. The right output if you're assembling the final video in your own editor.
- **Full muxed video** — `h2v` renders all scenes, `ffmpeg` concatenates them, then muxes the original audio over the silent track. The audio's actual duration is the canonical timeline, so any sub-frame timing drift across scenes gets absorbed.

## What this skill doesn't do

- **Live or streaming transcription** — Whisper is offline-only here.
- **Subtitles or captions** — the original audio is the narration; if you want subtitles, ask `whisper-transcribe` directly for an SRT/VTT.
- **Stock footage, B-roll, or photographic content** — every visual is a Claude-generated HTML animation. If you need a clip of a person walking, this isn't the right tool.
- **Music or sound effects** — the audio track is the original voice-over, untouched.
- **Single-animation work** — that's `html-animation`'s job. This skill won't trigger if you just want one animation.

## Development

### File structure

```
claude-voiceover-to-video-skill/
├── SKILL.md       # The skill instructions (the only file required at install)
├── README.md      # This file
└── LICENSE        # MIT
```

Only `SKILL.md` ends up at `~/.claude/skills/voice-over-to-video/` when installed.

### Editing the skill

Edit `SKILL.md` directly. If you installed via symlink, changes take effect in your current Claude Code session without restarting.

Areas you might want to customize:

- **Default Whisper model** — currently `base`. Bump to `small` or `medium` as the default if you're routinely transcribing accented or noisy audio.
- **Soundtrack preview UX** — the scene-jump-only design is deliberate (audio time and animation time stay aligned at scene boundaries), but you could extend it with a "playback rate" control or a per-scene loop button.
- **Export defaults** — Claude asks "silent or muxed" at gate 3. If you almost always want the muxed video, you can bias the default there.
- **State directory** — defaults to `./.vo2v/`. Rename if it clashes with anything in your projects.

### Triggering

The skill's `description` field in the YAML frontmatter controls activation. The current description triggers on "make a video from this voice-over", "turn this narration into an animated video", "audio in, video out" variants, and excludes single-animation and transcription-only requests (those go to the sibling skills). Edit the description if it triggers too often or not enough.

## Forking and sharing your own version

Push your fork, then share the install command — substitute your GitHub username:

```bash
git clone https://github.com/<your-username>/claude-voiceover-to-video-skill.git ~/.claude/skills/voice-over-to-video
```

For offline distribution, zip the repo:

```bash
zip -r claude-voiceover-to-video-skill.zip claude-voiceover-to-video-skill/
```

Recipients unzip and rename to match the skill name:

```bash
unzip claude-voiceover-to-video-skill.zip
mv claude-voiceover-to-video-skill ~/.claude/skills/voice-over-to-video
```

## Limitations

This skill closes the gap on planning and orchestration, but it doesn't give Claude eyes. The soundtrack preview helps you *hear* the pacing in the browser, but you still need to listen and judge whether scene 4 lands too early. For best results, listen end-to-end at gate 2 before approving the export — finding a timing issue in the HTML preview is cheap; finding it after rendering 12 scenes to MP4 isn't.

Long voice-overs (>10 minutes) take real wall time to render. The skill will tell you the estimate up front and ask before kicking off; if you've got 60 scenes, expect coffee-break-scale wait times.

## License

MIT
