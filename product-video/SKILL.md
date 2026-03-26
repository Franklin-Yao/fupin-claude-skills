---
name: product-video
version: 1.0.0
description: |
  Polish a raw product video recording: installs dependencies (ffmpeg full binary,
  Whisper, ImageMagick), downloads royalty-free background music from Pixabay,
  boosts voice volume, mixes in subtle background music, transcribes speech, and
  burns subtitles directly into the video. Use when asked to "polish my video",
  "add music and subtitles", or "product video".
allowed-tools:
  - Bash
  - Read
  - Write
  - WebFetch
  - WebSearch
  - Agent
  - AskUserQuestion
---

# Product Video Polisher

Takes a raw video recording and produces a polished version with background music
and burned-in subtitles.

## ARGUMENTS

The user will provide a video file path. If not provided, ask for it.

```
ARGS: {{args}}
```

## Step 1 — Identify input video

If ARGS is empty, ask:

> Which video file should I polish? Please provide the full path or filename.

Set `INPUT_VIDEO` to the provided path. If only a filename is given, look for it
in `~/Downloads/` and the current directory.

```bash
# Verify the file exists
ls "$INPUT_VIDEO" 2>/dev/null && echo "FOUND" || echo "NOT_FOUND"
```

If NOT_FOUND, tell the user and stop.

## Step 2 — Install dependencies

Check and install all required tools. Run these checks in parallel:

```bash
# Check ffmpeg (system)
which ffmpeg && ffmpeg -version 2>/dev/null | head -1 || echo "MISSING_FFMPEG"

# Check full-featured ffmpeg binary (with libass/freetype for subtitle burning)
[ -x /tmp/ffmpeg_full/ffmpeg ] && /tmp/ffmpeg_full/ffmpeg -filters 2>/dev/null | grep -q "subtitles" && echo "FFMPEG_FULL_OK" || echo "FFMPEG_FULL_MISSING"

# Check whisper
which whisper && echo "WHISPER_OK" || echo "WHISPER_MISSING"

# Check ImageMagick
which convert && echo "IMAGEMAGICK_OK" || echo "IMAGEMAGICK_MISSING"
```

Install anything missing:

```bash
# Install system ffmpeg if missing
if ! which ffmpeg >/dev/null 2>&1; then
  brew install ffmpeg
fi

# Install ImageMagick if missing
if ! which convert >/dev/null 2>&1; then
  brew install imagemagick
fi

# Install Whisper if missing
if ! which whisper >/dev/null 2>&1; then
  brew install openai-whisper
fi

# Download full-featured ffmpeg binary (with libass/libfreetype) if missing
if [ ! -x /tmp/ffmpeg_full/ffmpeg ] || ! /tmp/ffmpeg_full/ffmpeg -filters 2>/dev/null | grep -q "subtitles"; then
  echo "Downloading full-featured ffmpeg..."
  curl -L "https://evermeet.cx/ffmpeg/getrelease/ffmpeg/zip" -o /tmp/ffmpeg_full.zip
  mkdir -p /tmp/ffmpeg_full
  unzip -o /tmp/ffmpeg_full.zip -d /tmp/ffmpeg_full/
  chmod +x /tmp/ffmpeg_full/ffmpeg
  echo "Done: $(/tmp/ffmpeg_full/ffmpeg -version 2>/dev/null | head -1)"
fi
```

## Step 3 — Download background music from Pixabay

Search Pixabay for a royalty-free product launch / corporate music track.

Use WebSearch or WebFetch to find a direct MP3 download link from:
`https://pixabay.com/music/search/product%20launch/`

Criteria:
- Instrumental (no vocals)
- Upbeat, modern, corporate/tech feel
- At least 60 seconds long
- Free to use (Pixabay Content License)

To find a direct download URL, fetch the Pixabay search page and look for tracks.
Pixabay MP3 direct links follow the pattern:
`https://cdn.pixabay.com/audio/YYYY/MM/DD/audio_XXXXXXXX.mp3`

```bash
# Download the chosen track
curl -L "CHOSEN_MP3_URL" -o /tmp/product_launch_music.mp3 --progress-bar
ffprobe -v quiet -show_entries format=duration -of csv=p=0 /tmp/product_launch_music.mp3
```

If the download fails or no suitable track is found, fall back to:
`https://assets.mixkit.co/music/124/124.mp3`

## Step 4 — Get video duration

```bash
INPUT_VIDEO="PATH_TO_VIDEO"
DURATION=$(ffprobe -v quiet -show_entries format=duration -of csv=p=0 "$INPUT_VIDEO")
echo "Video duration: ${DURATION}s"

# Check if video has existing audio
HAS_AUDIO=$(ffprobe -v quiet -show_streams -select_streams a "$INPUT_VIDEO" | grep -c codec_name || echo 0)
echo "Has audio: $HAS_AUDIO"
```

## Step 5 — Transcribe with Whisper

Extract clean audio and transcribe:

```bash
INPUT_VIDEO="PATH_TO_VIDEO"

# Extract clean mono audio for transcription
ffmpeg -i "$INPUT_VIDEO" -ar 16000 -ac 1 -c:a pcm_s16le /tmp/pv_audio.wav -y

# Transcribe with Whisper (small model for speed/accuracy balance)
whisper /tmp/pv_audio.wav --model small --output_format srt --output_dir /tmp/
cp /tmp/pv_audio.srt /tmp/pv_subs.srt

echo "Transcription complete:"
head -20 /tmp/pv_subs.srt
```

## Step 6 — Mix audio (voice + background music)

Mix the original voice (boosted) with background music (subtle):

```bash
INPUT_VIDEO="PATH_TO_VIDEO"

ffmpeg -i "$INPUT_VIDEO" \
  -stream_loop -1 -i /tmp/product_launch_music.mp3 \
  -filter_complex "[0:a]volume=2.0[a1];[1:a]volume=0.05[a2];[a1][a2]amix=inputs=2:duration=first:dropout_transition=3[aout]" \
  -map 0:v -map "[aout]" \
  -c:v copy -c:a aac -b:a 192k \
  /tmp/pv_mixed.mov \
  -y
```

- Voice at **2x** so speech is clear over music
- Music at **5%** as subtle background ambiance
- `-stream_loop -1` loops the music if the video is longer than the track

## Step 7 — Burn subtitles into video

Use the full-featured ffmpeg binary to burn subtitles directly into frames:

```bash
FFMPEG=/tmp/ffmpeg_full/ffmpeg
INPUT_VIDEO="PATH_TO_VIDEO"
BASENAME=$(basename "$INPUT_VIDEO" | sed 's/\.[^.]*$//')
OUTPUT_DIR=$(dirname "$INPUT_VIDEO")
OUTPUT="$OUTPUT_DIR/${BASENAME} - polished.mov"

$FFMPEG -i /tmp/pv_mixed.mov \
  -vf "subtitles=/tmp/pv_subs.srt:force_style='FontName=Arial,FontSize=20,PrimaryColour=&H00ffffff,OutlineColour=&H00000000,Outline=2,Shadow=1,Alignment=2,MarginV=35'" \
  -c:a copy \
  "$OUTPUT" \
  -y

echo "OUTPUT: $OUTPUT"
```

## Step 8 — Report result

Tell the user:

```
✓ Done! Saved as: <OUTPUT_PATH>

What was done:
- Background music: <TRACK_NAME> (Pixabay, royalty-free)
- Voice volume: boosted 2x for clarity
- Music volume: 5% (subtle ambiance)
- Subtitles: burned in via Whisper transcription (<N> segments)
```

Also show the first 5 subtitle entries so the user can spot-check accuracy.

If transcription quality looks poor (very short or garbled text), suggest:
> Run with a larger model: `whisper ... --model medium` for better accuracy.
