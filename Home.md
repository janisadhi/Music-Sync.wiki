<<<<<<< HEAD
Welcome to the Music-Sync wiki!
=======
# Music Sync GitHub Wiki

Welcome to the **Music Sync** official documentation wiki. This wiki provides technical guides, setup instructions, architecture deep-dives, and troubleshooting tips for maintaining your self-hosted Music Sync instance.

---

## 📚 Wiki Overview

- **[Installation & Deployment](Installation-&-Deployment)**: Docker Compose setup, environment configuration (`.env`), and custom host volume mounts.
- **[Configuration Guide](Configuration-Guide)**: Detailed breakdown of watch modes, continuous sync scheduler, worker concurrency, and retry policies.
- **[Architecture & Data Flow](Architecture-&-Data-Flow)**: Pipeline breakdown (Watcher → DB Reconciler → Downloader → Lyrics Service) and directory layouts.
- **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)**: Solutions for common issues including `yt-dlp` updates, Docker permissions, and password resets.

---

## Key Highlights

- 🔄 **Automated Playlist Monitoring**: Synchronizes YouTube playlists automatically on a configurable schedule.
- ⚡ **Flexible Watch Modes**: Switch between full playlist monitoring (**Whole Playlist**) or fast delta syncing (**Last N Songs**).
- 🎵 **High-Fidelity Audio Extraction**: Uses `yt-dlp` and `FFmpeg` to extract audio encoded in Opus format with embedded ID3 metadata tags.
- 🎤 **Synchronized Lyrics (.lrc)**: Fetches timestamped lyrics automatically via [LRCLIB API](https://lrclib.net/).
- 🔐 **Secure Authentication**: Native JWT authentication with PBKDF2-HMAC-SHA256 password hashing.
- 📊 **Interactive Web Dashboard**: React 19 UI featuring live playback, interactive lyric viewer, task control switches, and real-time logs.
- 🐳 **Docker-Native**: Easy single-command deployment with Docker Compose orchestrating PostgreSQL, FastAPI backend, and Nginx frontend.
>>>>>>> 9561672 (Add GitHub Wiki documentation pages)
