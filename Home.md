# Music Sync — Technical Wiki

**Music Sync** is an automated, self-hosted service that synchronizes YouTube Music playlists with a local music library. It downloads high-quality Opus audio via `yt-dlp`, embeds artwork and metadata, fetches synchronized `.lrc` lyrics from LRCLIB.net, and exposes a React 19 web dashboard for management.

---

## 📖 Navigation

### System Overview
- [System Overview](System-Overview.md) — Business purpose, capabilities, and deployment model

### Architecture
- [Architecture Overview](Architecture/Architecture-Overview.md) — High-level system design, module boundaries, and Mermaid diagram
- [Component Architecture](Architecture/Component-Architecture.md) — Detailed breakdown of each subsystem
- [Runtime Architecture](Architecture/Runtime-Architecture.md) — Lifespan management, daemon threads, and thread safety
- [Data Flow](Architecture/Data-Flow.md) — Sequence diagrams for sync, download, lyrics, and retry workflows
- [Authentication & Authorization](Architecture/Authentication-and-Authorization.md) — JWT implementation, password hashing, auth boundaries
- [External Integrations](Architecture/External-Integrations.md) — YouTube Music (yt-dlp) and LRCLIB API integration details

### Codebase Guide
- [Repository Structure](Codebase-Guide/Repository-Structure.md) — Directory tree with purpose annotations
- [Module Responsibilities](Codebase-Guide/Module-Responsibilities.md) — File-level responsibility mapping
- [Core Domain Logic](Codebase-Guide/Core-Domain-Logic.md) — State machines, status transitions, path resolution
- [Important Workflows](Codebase-Guide/Important-Workflows.md) — Step-by-step workflow traces

### Database
- [Database Overview](Database/Database-Overview.md) — Dual-model architecture, connection configuration
- [Schema](Database/Schema.md) — Complete table and column documentation
- [Relationships](Database/Relationships.md) — ER diagram, foreign keys, constraints, indexes
- [Data Lifecycle](Database/Data-Lifecycle.md) — Migration history, auto-seeding, schema evolution

### API
- [API Overview](API/API-Overview.md) — REST conventions, router prefixes, content types
- [Endpoints](API/Endpoints.md) — Complete endpoint catalog with methods and auth requirements
- [Authentication](API/Authentication.md) — Bearer token format, token lifecycle
- [Error Handling](API/Error-Handling.md) — Status codes, error response format

### Development
- [Local Setup](Development/Local-Setup.md) — Prerequisites, Docker and manual setup instructions
- [Configuration](Development/Configuration.md) — Environment variables and database settings reference
- [Testing](Development/Testing.md) — Running tests, test module catalog

### Operations
- [Build](Operations/Build.md) — Backend and frontend Docker image build process
- [Deployment](Operations/Deployment.md) — Docker Compose stacks, CI/CD pipeline
- [Monitoring](Operations/Monitoring.md) — Health checks, dashboard status, logging

### Security & Decisions
- [Security](Security.md) — Security architecture, implemented controls, known gaps
- [Architecture Decisions](Architecture-Decisions.md) — Key design decisions and trade-offs
- [Technical Debt & Known Issues](Technical-Debt-and-Known-Issues.md) — Bugs, debt, and improvement opportunities
