# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single bash script (`download`) that downloads video/audio from YouTube, X/Twitter, and 1000+ other platforms using `yt-dlp` and `ffmpeg`.

## Running the script

```bash
./download <URL>                         # Best quality MP4
./download -a <URL>                      # Audio only (MP3)
./download -q 720 <URL>                  # Specific quality
./download -o ~/Desktop <URL>            # Custom output dir
./download -f mkv <URL>                  # Different container
./download -p <URL>                      # Download full playlist
./download -s <URL>                      # Include subtitles
./download -v <URL>                      # Verbose yt-dlp output
```

## Dependencies

- `yt-dlp` — handles platform detection and downloading
- `ffmpeg` — merges separate video/audio streams

Install via Homebrew: `brew install yt-dlp ffmpeg`

## Architecture

Everything lives in the single `download` script:

- **Platform detection** — `detect_platform()` matches URL patterns to a human-readable platform name
- **Format selection** — `build_format_string()` maps quality flags to yt-dlp format selectors (prefers mp4+m4a streams)
- **Output organisation** — files land in `~/Downloads/<Platform>/` subfolders, named `<title> [<id>].<ext>`
- **Platform tweaks** — per-platform `case` block in `main()` adds extra yt-dlp flags where needed (e.g. retries for Instagram/TikTok)

## Extending

To add a new platform pattern, add a `case` entry in `detect_platform()`. To add platform-specific yt-dlp flags, add a matching `case` in the `args+=(...)` block inside `main()`.

yt-dlp format selector docs: `yt-dlp --help | grep -A5 '\-f '`
