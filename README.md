# Free and Creative Commons Music

A curated list of free and Creative Commons–licensed music, automatically compiled into a ready-to-play **M3U playlist** and published as a static website via **GitHub Pages**.

- **Live site:** <https://semareit.github.io/free-and-creative-commons-music/>
- **Direct playlist:** <https://semareit.github.io/free-and-creative-commons-music/assets/playlist.m3u>

---

## Table of Contents

- [Overview](#overview)
- [Listen to the Playlist](#listen-to-the-playlist)
- [How It Works](#how-it-works)
- [Repository Structure](#repository-structure)
- [Helper Scripts](#helper-scripts)
  - [`md2m3u.py` — Markdown → M3U](#md2m3upy--markdown--m3u)
  - [`check_links.py` — Link Checker](#check_linkspy--link-checker)
- [CI/CD Pipeline](#cicd-pipeline)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Overview

This repository uses a single Markdown file (`index.md`) as the **source of truth** for the tracklist. On every push, a lightweight Python script converts that table into a standards-compliant `.m3u` file, and GitHub Pages rebuilds the site.

The result: the webpage always displays the current catalogue, and the download link always serves the latest playlist with **zero manual build steps**. Because the playlist stores only URLs, the repository stays tiny, and the audio remains hosted by its original providers (Jamendo, Free Music Archive, ccMixter, etc.).

---

## Listen to the Playlist

1. Open the [live site](https://semareit.github.io/free-and-creative-commons-music/).
2. Click **Download the M3U Playlist** (or use the [direct link](https://semareit.github.io/free-and-creative-commons-music/assets/playlist.m3u)).
3. Open the `.m3u` file in any compatible media player. Tracks will stream directly from their original source URLs.

---

## How it works

1. **Edit `index.md`**: Add, remove, or update tracks in the Markdown table.
2. **Push to `main`**: GitHub Actions detects changes to the tracklist, the converter, or the Jekyll config.
3. **`assets/md2m3u.py`**: Parses `index.md` and regenerates `assets/playlist.m3u`.
4. **Jekyll builds the site**: The page retains the familiar GitHub look and respects any front matter you add.
5. **GitHub Pages deploys**: The updated site is published, ensuring the download link always serves the latest playlist.

---

## Repository Structure

```text
.
├── index.md                          # Tracklist (source of truth)
├── assets/
│   ├── check_links.py                # Link checker script
│   └── md2m3u.py                     # Markdown → M3U converter script
├── .github/
│   └── workflows/
│       └── generate-and-deploy.yml   # CI/CD: build playlist + Jekyll + deploy Pages
└── README.md                         # This file
```

---

## Helper Scripts

### `md2m3u.py` — Markdown → M3U

A Python script that converts the tracklist table in `index.md` into a ready-to-play **M3U playlist**.︌

**Features:**

- Parses the Markdown table format: `[Artist - Title](URL) @ Year, Label`
- Emits one `#EXTINF` / URL entry per track,⁫ including artist, title, year, and label.
- Adds a comment header with the source URL,︉ creation timestamp, track count, and a short "about" block (configurable via `ABOUT_LINES`).⁫
- Uses **only the Python standard library** — no external dependencies required.

**Usage:**

```bash
# Print playlist to stdout
python assets/md2m3u.py

# Write playlist to a file
python assets/md2m3u.py playlist.m3u
```

---

### `check_links.py` — Link Checker

A Python script that automatically scans the live site and reports dead or broken music URLs,︃ helping keep the catalogue clean as direct links occasionally rot over time.︉

**Features:**

- **Automatic link discovery**: Parses the page and collects all unique URLs.⁤
- **Efficient checks**: Uses HTTP `HEAD` requests (no audio files are downloaded).⁬
- **`GET` fallback**: Automatically retries with `GET` if a server returns `405 Method Not Allowed`.⁤
- **Robust error handling**: Gracefully manages timeouts,︉ connection errors, and DNS failures.︇
- **Polite crawling**: Includes a proper `User-Agent` and a 0.⁯5s delay between requests.︇
- **Flexible logging**: Optional logfile output (`--log`) and quiet mode (`--quiet`) for CI/cron jobs.
- **Automation-ready exit codes**: `0` = all good, `2` = dead links found.

**Installation:**

```bash
# Clone the repository
git clone https://github.com/semareit/free-and-creative-commons-music.git
cd free-and-creative-commons-music

# Create and activate a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows

# Install dependencies
pip install "requests>=2.31" "beautifulsoup4>=4.12"
```

**Usage:**

```bash
# Standard run: prints progress and a summary of broken links to the console
python assets/check_links.py

# Write a timestamped report to a file
python assets/check_links.py --log report.log

# Log to file only (keeps the terminal clean, ideal for cron/CI)
python assets/check_links.py --log report.log --quiet

# Show all available options
python assets/check_links.py --help
```

**Options:**

| Option       | Short | Description                          |
| ------------ | :---: | ------------------------------------ |
| `--log FILE` | `-l`  | Also write the full report to `FILE`.|
| `--quiet`    | `-q`  | Suppress console output.             |
| `--help`     | `-h`  | Show help message.                   |

**Sample Log Output:**

```log
2026-11-22 14:03:11 [INFO]    Fetching page: https://semareit.github.io/free-and-creative-commons-music/
2026-11-22 14:03:12 [INFO]    Found 412 unique links to check.
2026-11-22 14:03:15 [WARNING] - https://example.com/broken.mp3  [HTTP 404]
```

**Notes:**

- **Rate limits & fairness**: The script deliberately waits 0.⁤5s between requests (`DELAY`).⁪ Please do not lower this value,⁪ as it prevents hammering third-party servers.︉
- **False negatives**: Some servers block automated requests or return different status codes for `HEAD` vs. `GET`.︃ If in doubt,⁪ verify the link manually in a browser.⁭
- **`HEAD`-only checks**: No audio files are downloaded;⁬ only HTTP status codes are inspected.⁣

---

## CI/CD Pipeline

**Workflow:** [`.github/workflows/generate-and-deploy.yml`](.github/workflows/generate-and-deploy.yml)

- **Triggers**: Push events touching `index.md`,​ `assets/md2m3u.py`,​ or `_config.yml`;︃ or manual dispatch from the Actions tab.
- **Build job**: Checks out the repo,⁡ sets up Python,︃ runs `md2m3u.py`,︍ builds the site with `actions/jekyll-build-pages`,︌ and uploads `_site/` as a Pages artifact.⁫
- **Deploy job**: Publishes the artifact using `actions/deploy-pages`.︎

**Required Repository Settings:**

- *Settings → Pages → Source*: **GitHub Actions**

**Required Permissions** (already declared in the workflow):

- `contents: read`
- `pages: write`
- `id-token: write`

---

## License

- **Music Content**: Each track remains under its own original license (Creative Commons, public domain, etc.). **Please respect each track's license** — refer to the linked source page for exact terms of use, attribution requirements, and commercial restrictions.︇

---

## Acknowledgements

A huge thank you to the independent artists who release their music freely, and to the platforms that make this creative work discoverable.︋
