# Configuration & Settings Guide

All synchronization settings in Music Sync are stored in PostgreSQL and configurable directly via the **Settings GUI** (`http://localhost:3000/settings`) without requiring service restarts.

---

## Setting Parameters Breakdown

| Setting Parameter | Description | Default | Recommended Range |
| :--- | :--- | :--- | :--- |
| `auto_start_scheduler` | Automatically starts the periodic background sync engine upon container startup. | `false` | `true` for production |
| `sync_interval_seconds` | Interval (in seconds) between automatic background sync cycles. | `3600` (1h) | `1800` (30m) – `86400` (24h) |
| `playlist_watch_mode` | Mode used for scraping YouTube playlists: `whole` vs `last_n`. | `whole` | `last_n` for large playlists |
| `playlist_watch_limit` | Number of tracks (*N*) evaluated per scan when operating in `last_n` mode. | `20` | `10` – `50` |
| `max_concurrent_downloads` | Maximum parallel download workers managed by `yt-dlp`. | `3` | `1` – `5` |
| `max_concurrent_lyrics` | Maximum parallel LRCLIB API lyric search workers. | `5` | `2` – `10` |
| `max_download_retries` | Maximum download attempts before marking a track permanently failed. | `3` | `1` – `5` |
| `download_retry_delay_seconds` | Base delay (in seconds) for exponential backoff retries. | `5` | `2` – `30` |

---

## Watch Modes Detailed

1. **Whole Playlist (`whole`)**:
   - Scans the entire playlist from start to finish on every sync cycle.
   - Ensures zero missing tracks, but takes longer on large playlists (e.g. 500+ items).

2. **Last N Songs (`last_n`)**:
   - Scans only the top *N* and bottom *N* tracks of the playlist.
   - Significantly reduces API payload size and execution time for frequently updated active playlists.
