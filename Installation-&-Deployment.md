# Installation & Deployment

This guide details how to set up and deploy Music Sync using Docker Compose.

---

## Prerequisites

Before deploying Music Sync, ensure your host environment meets the following requirements:
- **Docker Engine**: v24.0+
- **Docker Compose**: v2.20+
- **Host Storage**: Dedicated disk space for music storage (Opus files average 3-7 MB per track).

---

## Quickstart (Docker Compose)

### 1. Clone the Repository
```bash
git clone https://github.com/janisadhi/Music-Sync.git
cd Music-Sync
```

### 2. Configure Environment Variables
Copy the `.env.example` template:
```bash
cp .env.example .env
```

Review and adjust variables in `.env`:
```env
# PostgreSQL Configuration
POSTGRES_DB=music_sync
POSTGRES_USER=music_sync
POSTGRES_PASSWORD=your_secure_password
DATABASE_URL=postgresql+psycopg://music_sync:your_secure_password@postgres:5432/music_sync

# Backend Options
APP_NAME=music-sync
APP_ENV=production
APP_DEBUG=false
MUSIC_ROOT=/app/downloads

# Frontend Settings
VITE_API_BASE_URL=http://localhost:8000
```

### 3. Start the Stack
Launch all services in detached mode:
```bash
docker compose up -d --build
```

### 4. Access the Application
- **Dashboard Web UI**: `http://localhost:3000`
- **FastAPI OpenAPI Documentation**: `http://localhost:8000/docs`

---

## Custom Storage Directory

By default, downloaded audio tracks and lyrics are saved locally to `./data/downloads/` on the host machine. To mount custom storage (such as a NAS share or secondary SSD):

1. Open `docker-compose.yml`.
2. Update the volume mapping under the `app` service:
   ```yaml
       volumes:
         - ./app:/app/app
         - ./alembic:/app/alembic
         - /your/custom/storage/path:/app/downloads
   ```
3. Restart the Docker Compose services:
   ```bash
   docker compose down && docker compose up -d
   ```
