# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single bash script (`download`) that downloads video/audio from YouTube, X/Twitter, SharePoint/OneDrive/Microsoft Stream, and 1000+ other platforms using `yt-dlp` and `ffmpeg`.

## Running the script

```bash
./download <URL>                         # Best quality MP4
./download -a <URL>                      # Audio only (MP3)
./download -q 720 <URL>                  # Specific quality (best|1080|720|480|360)
./download -f mkv <URL>                  # Different container (mp4|mkv|webm)
./download -s 00:01:00 -e 00:02:30 <URL> # Trim to a time range
./download -p <URL>                      # Download full playlist
./download -t <URL>                      # Include subtitles/transcript
./download -c chrome <URL>               # Authenticate with browser cookies
./download -v <URL>                      # Verbose yt-dlp output
```

Output always lands in `<script-dir>/downloads/` (there is no output-dir flag).

### Authenticated / private content (SharePoint, OneDrive, Microsoft Stream, etc.)

Private videos behind a login need cookies from a browser you're signed in with:

```bash
./download -c chrome '<sharepoint-stream-url>'   # quote URLs with & in them
```

`-c, --cookies <browser>` accepts `chrome`, `safari`, `edge`, `firefox`, `brave`, etc.
SharePoint/OneDrive/Stream URLs are auto-detected; without `-c` the script warns that
authentication is likely required. These platforms expose an unreliable progressive
`source` format that often returns a truncated HTML error page, so `build_format_string()`
forces video-only + audio (HLS/DASH) streams for them and never falls back to `source`.

**Transcripts** — yt-dlp exposes no subtitles for Stream-on-SharePoint, so `-t` triggers a
dedicated path (`extract_sharepoint_transcript()`): it exports the browser cookie jar,
scrapes `driveId`/`itemId` from the `stream.aspx` page, calls the SharePoint media API
(`/_api/v2.1/drives/{drive}/items/{item}/media/transcripts`, cookie-authenticated), and
downloads each transcript's pre-signed `temporaryDownloadUrl`. Saves `<stem>.vtt` (native
WebVTT) and `<stem>.txt` (plain, deduped). Requires `python3` + `curl` (both standard on
macOS) and `-c <browser>`.

```bash
./download -t -c chrome '<sharepoint-stream-url>'   # video + .vtt + .txt transcript
```

**Trimming is unsupported for SharePoint-family URLs** — `-s`/`-e` route the download through
ffmpeg, which can't seek SharePoint's tokenised stream URL (produces a corrupt file). The
script hard-errors early in this case; download the full video and trim locally instead.

## Dependencies

- `yt-dlp` — handles platform detection and downloading
- `ffmpeg` — merges separate video/audio streams
- `python3` + `curl` — only for SharePoint/Stream transcript extraction (both standard on macOS)

Install via Homebrew: `brew install yt-dlp ffmpeg`

## Architecture

Everything lives in the single `download` script:

- **Platform detection** — `detect_platform()` matches URL patterns to a human-readable platform name
- **Format selection** — `build_format_string()` maps quality flags (and platform) to yt-dlp format selectors (prefers mp4+m4a streams; SharePoint-family avoids the broken `source` format)
- **Authentication** — `-c <browser>` populates the global `COOKIE_ARGS` (`--cookies-from-browser`), threaded into every yt-dlp call (metadata, format listing, download)
- **Transcript extraction** — `extract_sharepoint_transcript()` (embeds a small python3 helper) fetches Stream-on-SharePoint transcripts via the SharePoint media API, since yt-dlp exposes none; runs after a successful SharePoint/OneDrive/Stream download when `-t` is set
- **Output organisation** — files land in `<script-dir>/downloads/`, named `NN-kebab-title-YYYYMMDD.ext`
- **Platform tweaks** — per-platform `case` blocks add extra yt-dlp flags (retries in `build_base_args()`) and warnings (in `main()`)

## Extending

To add a new platform pattern, add a `case` entry in `detect_platform()`. To add platform-specific yt-dlp flags, add a matching `case` in the `args+=(...)` block inside `build_base_args()`. For platforms needing login, document `-c <browser>`.

yt-dlp format selector docs: `yt-dlp --help | grep -A5 '\-f '`
