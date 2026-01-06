# Project Context

## Purpose
Jackettio is a self-hosted Stremio addon that resolves video streams by searching torrents via Jackett (a proxy for hundreds of trackers) and making them playable through Debrid services (Real-Debrid, AllDebrid, etc.). It bridges the gap between private/public trackers and the Stremio ecosystem, providing a high-performance, customizable streaming experience.

## Tech Stack
- **Runtime**: Node.js (ES Modules)
- **Web Framework**: Express.js
- **Database/Caching**: SQLite3 (via `cache-manager-sqlite`)
- **Template Engine**: Plain HTML with client-side Vue.js (for `/configure`)
- **Proxy/Deployment**: Docker, Traefik, LocalTunnel
- **Key Libraries**:
  - `express-rate-limit`: API protection
  - `xml2js`: Parsing Jackett's Torznab API
  - `showdown`: Markdown to HTML conversion
  - `compression`: HTTP response compression

## Project Conventions

### Code Style
- **Modules**: Uses ES Modules (`import`/`export`).
- **File Naming**: Kebab-case or camelCase (mostly camelCase for JS files in `lib/`).
- **Formatting**: No explicit Prettier/ESLint config found in root, but code follows a clean, semi-colon-heavy style with 2-space indentation.
- **Variables**: `const` by default, `let` where necessary.

### Architecture Patterns
- **Service-Oriented Libs**: Core logic is split into functional modules under `src/lib/`:
  - `debrid/`: Provider-specific implementations (Real-Debrid, AllDebrid, etc.).
  - `meta/`: Metadata providers (Cinemeta, TMDB).
  - `jackett.js`: Jackett API interaction logic.
  - `config.js`: Centralized environment variable management.
- **Redirection-based Streaming**: The addon provides stream links that redirect to the final Debrid-generated URL or to local error/info videos.
- **User Config in URL**: Stremio user configurations are Base64 encoded (atob) and passed directly in the URL path (e.g., `/:userConfig/manifest.json`).

### Testing Strategy
- **Current State**: No visible automated test suite (e.g., Jest, Mocha) in the repository.
- **Manual Verification**: Likely relies on manual testing within Stremio or via direct API calls.

### Git Workflow
- **Branching**: Likely follows standard GitHub flow (feature branches to main).
- **Commits**: Descriptive messages (inferred from common practice, no `git log` checked yet).

## Domain Context
- **Stremio Addon Protocol**: Follows the Stremio Addon SDK manifest and resource structures (`stream`, `manifest`).
- **Debrid Services**: Acts as a middleman to "unrestrict" torrent links into direct streaming links.
- **Torznab**: Communicates with Jackett using the Torznab XML/JSON API.
- **Private Trackers**: Special handling for passkeys and private tracker requirements.

## Important Constraints
- **Self-Hosted**: Designed to be run by the end-user (Docker/Node).
- **Rate Limiting**: Aggressive rate limiting is implemented to protect against scraping and abuse.
- **Persistence**: Requires a persistent `DATA_FOLDER` for caching and temporary torrent information.

## External Dependencies
- **Jackett**: Mandatory external service for searching trackers.
- **Debrid Services**: Real-Debrid, AllDebrid, Debrid-Link, Premiumize (requires user account).
- **Metadata**: Cinemeta (Stremio default) or TMDB (via API Key).
- **Stremio**: The primary client interface.
