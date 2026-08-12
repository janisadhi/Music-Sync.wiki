# Troubleshooting & FAQ

Frequently asked questions and step-by-step troubleshooting procedures for Music Sync.

---

## FAQ & Troubleshooting

### ❓ Downloads fail or return `yt-dlp` errors
- **Cause**: YouTube frequently updates their backend player APIs, causing older versions of `yt-dlp` to fail.
- **Solution**: Rebuild the backend container image to force pulling the latest `yt-dlp` release:
  ```bash
  docker compose build --no-cache app
  docker compose up -d app
  ```

### ❓ Reset admin password / account recovery
- **Cause**: Currently there is no self-service password reset UI.
- **Solution**: Execute a query inside the PostgreSQL container to remove the admin account; the backend will re-initialize the default user on startup:
  ```bash
  docker compose exec postgres psql -U music_sync -d music_sync -c "DELETE FROM users WHERE username='admin';"
  docker compose restart app
  ```

### ❓ Permission denied when writing audio files
- **Cause**: Docker container UID/GID permissions mismatch with host `./data` directory.
- **Solution**: Adjust folder ownership or permissions on host:
  ```bash
  sudo chmod -R 777 ./data
  ```
