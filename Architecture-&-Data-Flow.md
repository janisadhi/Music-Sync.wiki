# Architecture & Data Flow

Music Sync utilizes a decoupled modular architecture designed for background task processing and media management.

---

## Processing Pipeline

```text
  [ YouTube Playlist ]
           │
           ▼
┌──────────────────────────┐
│  1. Playlist Watcher     │  Scrapes playlist entries via yt-dlp metadata extractor
└──────────────────────────┘
           │
           ▼
┌──────────────────────────┐
│  2. DB Reconciler        │  Compares YouTube Video IDs against PostgreSQL records;
└──────────────────────────┘  queues missing entries as "pending"
           │
           ▼
┌──────────────────────────┐
│  3. Downloader Engine    │  Downloads high-fidelity Opus audio stream using yt-dlp,
└──────────────────────────┘  encodes audio file & embeds ID3 tags with FFmpeg
           │
           ▼
┌──────────────────────────┐
│  4. Lyrics Service       │  Queries LRCLIB API for timestamped synchronized lyrics,
└──────────────────────────┘  writes .lrc file into playlist directory
```

---

## Directory & File Organization

Files are saved into `/app/downloads/` inside the container, which maps by default to `./data/downloads/` on the host:

```text
data/downloads/
└── <Sanitized_Playlist_Name>/
    ├── music/
    │   ├── Song Title 1 [video_id].opus
    │   └── Song Title 2 [video_id].opus
    └── no-lyrics/
        └── Track Without Synced Lyrics [video_id].opus
```
