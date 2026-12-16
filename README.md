# Wrapped Fusión

**English** · [Español](README.es.md)

A private, 100% offline music recap generated from your **Navidrome** listening history and packaged into a single HTML file.

![Wrapped cover](docs/cover.jpg)

> Screenshots use the author's real listening history to show how it works.

## What's inside

- **10 chapters**: summary, songs, artists, albums, habits, late night, discoveries, genres, library and a shareable card.
- **Period selector** by year and by month.
- **Player** with 10-second previews, the real waveform of each clip, and playback controls.
- **Listening calendar**: every active day opens its details and supports in-day search.
- **Interactive rankings** of artists and albums, with their top songs and monthly evolution.
- **Story mode** full screen, with keyboard and swipe gestures.
- **1080 × 1920 PNG card** rendered in the browser and ready to download.
- **Responsive design** from 320 px to desktop, with reduced motion, RTL and keyboard navigation.
- **Offline**: CSS, JavaScript, cover art, audio and data all live inside the same file.

## In motion

![The vinyl spins while playing](docs/vinyl.gif)

![Touring the chapters](docs/tour.gif)

## Screenshots

| Calendar and in-day search | Song ranking |
| --- | --- |
| ![Calendar](docs/calendar-day.jpg) | ![Songs](docs/songs.jpg) |

| Share card | On mobile |
| --- | --- |
| ![Share card](docs/share-card.jpg) | ![Mobile](docs/mobile.jpg) |

## How it works

1. Reads the Navidrome database (`navidrome.db`) **in read-only mode**: plays, tracks, albums, artists, genres and favourites.
2. Groups the history by year and month and computes totals, rankings, streaks, hours and discoveries.
3. Uses **ffmpeg** to extract a 10-second clip from the featured tracks and draws its waveform.
4. Shrinks cover art with **Pillow** to keep the page light.
5. Injects the data into the template and writes a self-contained HTML file with `0600` permissions.

The page makes no external requests: its CSP allows only `data:` and inline content.

## Requirements

- Linux (uses `xdg-user-dir` to find the Desktop).
- Python 3.11 or newer.
- `ffmpeg` available in `PATH`.
- `Pillow` and `mutagen`.
- A Navidrome database with recorded plays.

## Usage

```bash
chmod +x generar-wrapped
./generar-wrapped
```

By default it writes `Wrapped - Fusión.html` to the Desktop. Options:

| Option | Description |
| --- | --- |
| `--user` | Navidrome user (`NAVIDROME_USER`). |
| `--db` | Path to `navidrome.db` (`NAVIDROME_DB`). |
| `--library` | Root of the music library (`NAVIDROME_LIBRARY`). |
| `--spotify` | Optional Spotify imports JSON (`WRAPPED_SPOTIFY`). |
| `--dest` | Output folder; defaults to the Desktop. |

Example:

```bash
./generar-wrapped \
  --user my_user \
  --db ~/navidrome/data/navidrome.db \
  --library ~/Music \
  --dest ~/Desktop
```

Environment variables work too, which is handy for `cron` or a service:

```bash
NAVIDROME_USER=my_user NAVIDROME_DB=~/navidrome/data/navidrome.db ./generar-wrapped
```

The script only overwrites files that carry its owner marker in the first lines.

## Structure

```text
generar-wrapped     Full generator (data + template + styles + logic)
docs/               Screenshots and GIFs used by these READMEs
README.md           English README
README.es.md        Spanish README
LICENSE             MIT
THIRD-PARTY.md      Third-party attributions and licences
```

## Privacy and rights

The generated HTML contains the listening history, cover art and audio clips of the songs. It is not versioned in this repository: `.gitignore` excludes HTML files, databases and audio.

Cover art and clips belong to their respective owners and are used here only as a local demonstration. If you publish your own version, review first which data and which material you want to expose.

## License

Code under [MIT](LICENSE). Credits and palette attribution in [THIRD-PARTY.md](THIRD-PARTY.md).
