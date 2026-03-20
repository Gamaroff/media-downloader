# media-downloader

A single-script media downloader for YouTube, X/Twitter, Instagram, TikTok, and 1000+ other platforms. Wraps `yt-dlp` with a friendly interface, interactive resolution picker, and consistent kebab-case filenames.

## Requirements

- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [ffmpeg](https://ffmpeg.org)

```bash
brew install yt-dlp ffmpeg
```

## Usage

```
./download [OPTIONS] <URL>
```

### Options

| Flag | Long form | Description |
|------|-----------|-------------|
| `-a` | `--audio-only` | Extract audio only (MP3, best quality) |
| `-q <res>` | `--quality <res>` | Skip picker and force a resolution: `best`, `1080`, `720`, `480`, `360` |
| `-f <ext>` | `--format <ext>` | Output container: `mp4` (default), `mkv`, `webm` |
| `-s <time>` | `--start <time>` | Trim start time (e.g. `00:01:30` or `90`) |
| `-e <time>` | `--end <time>` | Trim end time (e.g. `00:03:00` or `180`) |
| `-t` | `--transcript` | Download subtitles/transcript alongside video |
| `-p` | `--playlist` | Download entire playlist (default: single video only) |
| `-v` | `--verbose` | Pass verbose flag through to yt-dlp |
| `-h` | `--help` | Show help and exit |

### Examples

```bash
# Interactive resolution picker (default)
./download https://youtube.com/watch?v=...

# Force 720p
./download -q 720 https://youtube.com/watch?v=...

# Best quality
./download -q best https://youtube.com/watch?v=...

# Audio only (MP3)
./download -a https://youtube.com/watch?v=...

# Download a clip (1:30 to 3:00)
./download -s 00:01:30 -e 00:03:00 https://youtube.com/watch?v=...

# Download with subtitles
./download -t https://youtube.com/watch?v=...

# Download entire playlist
./download -p https://youtube.com/playlist?list=...

# MKV container at 1080p
./download -q 1080 -f mkv https://vimeo.com/...

# X/Twitter video, audio only
./download -a https://x.com/user/status/...
```

## Output

Files are saved to `./downloads/` relative to the script, using the naming pattern:

```
downloads/NN-kebab-case-title-YYYYMMDD.ext
```

- `NN` — sequential two-digit counter
- `kebab-case-title` — sanitised title, max 60 characters
- `YYYYMMDD` — upload date (or today's date if unavailable)

**Example:**
```
downloads/01-how-to-build-a-keyboard-20240315.mp4
downloads/02-my-favourite-songs-playlist-20231201.mp3
```

## Supported Platforms

Explicitly detected (with platform-specific tweaks):

- YouTube
- X (Twitter)
- Instagram ¹
- TikTok
- Reddit
- Vimeo
- Dailymotion
- Twitch
- Facebook
- SoundCloud
- Bilibili

Plus any of the [1000+ sites supported by yt-dlp](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

¹ Instagram may require authentication. If a download fails, try:
```bash
yt-dlp --cookies-from-browser chrome <URL>
```

## Interactive Resolution Picker

When no `-q` flag is given, the script queries available formats and presents a numbered menu:

```
  Available resolutions:
    [1] 1080p
  ▶ [2] 720p        ← default
    [3] 480p
    [4] 360p
    [5] best (no cap)
    [6] audio only (MP3)

  Select [1-6] (default 2 — 720p):
```

Press Enter to accept the default (720p when available). In non-interactive environments (piped input), 720p is used automatically.

## Trimming

Use `-s` and `-e` to download a clip. Both flags accept `HH:MM:SS`, `MM:SS`, or plain seconds:

```bash
./download -s 30 -e 90 <URL>           # seconds 30–90
./download -s 00:00:30 -e 00:01:30 <URL>  # same, HH:MM:SS format
./download -s 00:01:00 <URL>           # from 1:00 to end
./download -e 00:02:00 <URL>           # from start to 2:00
```

Trimming uses `--force-keyframes-at-cuts` for frame-accurate cuts.

## Extending

**Add a new platform** — add a `case` entry in `detect_platform()`:
```bash
*newsite.com/*) echo "NewSite" ;;
```

**Add platform-specific yt-dlp flags** — add a matching entry in the `case "$platform"` block inside `build_base_args()`:
```bash
"NewSite") YTDLP_ARGS+=(--extractor-retries 5) ;;
```

**Format selector reference:**
```bash
yt-dlp --help | grep -A5 '\-f '
```
