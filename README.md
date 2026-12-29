# Open CoreUI — Rust Backend Fork (with STT support)

A lightweight, self-contained Rust implementation of an Open WebUI-compatible backend, with an embedded Svelte frontend and SQLite storage.

This repository is based on the old Rust backend from [`xxnuo/open-coreui`](https://github.com/xxnuo/open-coreui) (originally written by [knox](https://github.com/knox), later moved to the `depreacted/` folder and `legacy` branch of the upstream project). It is **not** an official Open WebUI release.

## What's changed in this fork

- **Implemented Speech-to-Text (STT) transcription** in `backend/src/routes/audio.rs`.
  - `POST /api/v1/audio/transcriptions` now parses multipart audio uploads and forwards them to an OpenAI-compatible `/audio/transcriptions` endpoint.
  - Supports `file`, `language`, `prompt`, `response_format`, `temperature`, and per-request `model`.
  - Sends `Authorization: Bearer <STT_OPENAI_API_KEY>` when a key is configured; works with local OpenAI-compatible Whisper servers too.
  - Supports `STT_ENGINE=openai`, `STT_ENGINE=whisper`, or an empty engine value.
  - Returns the upstream JSON response (for example `{"text": "..."}`), as expected by the web frontend.
  - Previous behavior returned `501 Not Implemented: STT endpoint not fully implemented yet`.

## Repository layout

```text
.
├── backend/            # Rust backend (Actix Web + SQLx/SQLite)
│   ├── src/
│   ├── examples/       # Required at compile time by some tool routes
│   ├── Cargo.toml
│   ├── Cargo.lock
│   ├── env.example
│   └── LICENSE
├── frontend/           # Svelte frontend
│   └── build/          # Required at compile time by rust-embed
├── Makefile
└── README.md
```

> The backend embeds the built frontend at compile time using `rust-embed` from `../frontend/build/`.  
> Keep `backend/` and `frontend/` as sibling directories.

## Requirements

- Rust (stable) and Cargo
- [Bun](https://bun.sh/) for building the frontend
- `make` (optional, for the Makefile targets)
- On Debian/Ubuntu, if your system needs OpenSSL/build tooling:
  ```bash
  sudo apt-get install -y build-essential pkg-config libssl-dev
  ```
  On Fedora:
  ```bash
  sudo dnf install -y gcc pkg-config openssl-devel
  ```

## Build

### Full build (backend + embedded frontend)

```bash
# 1. Build the frontend
cd frontend
bun install
bun run build
cd ..

# 2. Build the release backend
cd backend
cargo build --release
cd ..

# Resulting binary:
# backend/target/release/open-webui-rust
```

Or from the repository root:

```bash
make build-backend
# Output: bin/open-coreui-<rust-host-triple>
```

### Slim build (API-only, no embedded frontend)

```bash
cd backend
cargo build --release --no-default-features
# Output: backend/target/release/open-webui-rust
```

This mode returns an API-only response at `/` instead of serving the web UI.

## Run

```bash
# Full build example
./backend/target/release/open-webui-rust
# or, after `make build-backend`:
./bin/open-coreui-x86_64-unknown-linux-gnu
```

The server listens on `0.0.0.0:8168` by default. Open:

```text
http://localhost:8168
```

### Configuration

Copy `backend/env.example` to `.env` or export environment variables. Common options:

| Variable | Default | Description |
|---|---|---|
| `HOST` | `0.0.0.0` | Listen address |
| `PORT` | `8168` | Listen port |
| `ENABLE_RANDOM_PORT` | `false` | Choose a random free port if enabled |
| `WEBUI_SECRET_KEY` | random/development key | Secret used for signing tokens; set a stable value in production |
| `CONFIG_DIR` | `~/.config/open-coreui` | Config/data directory |
| `DATABASE_URL` | SQLite under `CONFIG_DIR` | Database URL |
| `ENABLE_SIGNUP` | `true` | Allow new user registration |
| `ENABLE_OPENAI_API` | `true` | Enable OpenAI-compatible API |
| `UPLOAD_DIR` | config data uploads directory | Uploaded file storage |
| `RUST_LOG` | `info` | Log level |

See `backend/env.example` and `CLI.md` (if included) for more options.

## STT configuration

Configure STT via environment variables or the admin audio settings page:

```bash
STT_ENGINE=openai
STT_OPENAI_API_BASE_URL=https://api.openai.com/v1
STT_OPENAI_API_KEY=sk-...
STT_MODEL=whisper-1
```

For a local OpenAI-compatible Whisper server:

```bash
STT_ENGINE=openai
STT_OPENAI_API_BASE_URL=http://127.0.0.1:8000/v1
STT_OPENAI_API_KEY=
STT_MODEL=whisper-1
```

The frontend sends recordings to:

```text
POST /api/v1/audio/transcriptions
Content-Type: multipart/form-data
Authorization: Bearer <session-token>
```

with fields such as `file` and optional `language`.

Currently this fork implements STT forwarding for OpenAI-compatible engines (`openai`/`whisper`). Other engines such as `azure` and `deepgram` are still not implemented in this route.

## Notes for publishing / contributing

- Do **not** commit `backend/target/`, `frontend/node_modules/`, `bin/`, `data/`, `.env`, or SQLite database files.
- `frontend/build/` is required to build the default (full) backend; either commit the built frontend or instruct users to run `bun run build` first.
- `backend/Cargo.lock` should be committed for reproducible builds (the old repository's `.gitignore` ignored `Cargo.lock`, so force-add it if needed: `git add -f backend/Cargo.lock`).
- Keep `backend/examples/` — some route code includes JSON files from that directory at compile time.
- Preserve the license and attribution notices below.

## License and attribution

- Rust backend: Apache License 2.0 — see [`backend/LICENSE`](backend/LICENSE).
- Based on the deprecated Rust backend from `xxnuo/open-coreui`, originally written by knox.
- Frontend and Open WebUI compatibility: derived from [Open WebUI](https://github.com/open-webui/open-webui); see the frontend's own license/attribution files.
- This fork is not affiliated with or endorsed by the original authors or Open WebUI.
