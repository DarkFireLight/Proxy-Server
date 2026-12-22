# Proxy-Server

> A local HLS proxy that rewrites `.m3u8` playlists and injects request headers (Referer, Origin, User-Agent, Sec-Fetch-Site…) before the requests leave your machine toward the CDN.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8+-green.svg)](https://www.python.org/)

**What problem does it solve?** Some HLS streams are locked behind browser-like headers (Referer, Origin, Sec-Fetch-*, User-Agent). If you attempt to play or download the HLS stream and the tool you use is not able to change default and inherited headers, your process will fail. Proxy-Server sits between your tools and the CDN: the player only has to point at http://127.0.0.1:8080/proxy/?url=... and the proxy rewrites the playlist, rewrites every segment URL, and attaches the right headers on the fly. It also retries throttled responses (429 / 403 / 5xx) honoring Retry-After, and strips the junk PNG bytes some CDNs mask in front of the real video data.

---

## Table of contents

- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Endpoints](#endpoints)
- [Using it with a player](#using-it-with-a-player)
- [Project structure](#project-structure)
- [Logs](#logs)
- [Contributing](#contributing)
- [License](#license)

---

## How it works

```
┌──────────────┐        ┌──────────────────────────────┐        ┌──────────────┐
│  Media player │ ─────▶ │   Proxy-Server (127.0.0.1)   │ ─────▶ │   HLS CDN    │
│  (VLC, mpv…) │        │   aiohttp + uvloop           │        │  (upstream)  │
└──────────────┘        └──────────────────────────────┘        └──────────────┘
                                   │
        1. rewrites .m3u8: every segment URL now points back at the proxy
        2. attaches headers (Referer, Origin, UA, Sec-Fetch-*, …)
        3. retries on 403/429/5xx honoring Retry-After
        4. strips leading "fake PNG" junk bytes from the video stream
```

1. Your player requests the `.m3u8` through `http://127.0.0.1:8080/proxy/?url=<encoded-url>`.
2. The proxy fetches the playlist upstream **with the configured headers** and rewrites it: every segment URL (including `URI="..."` entries in EXT-X-MAP) is re-encoded to go through the proxy again.
3. Segment requests then arrive back at the proxy, which streams them through — retrying on `403/429/500/502/503/504` (up to `MAX_REINTENTOS` attempts, waiting `Retry-After` when the CDN sends one).
4. On the first 200 bytes of a segment the proxy looks for a binary signature that identifies streams masked with a fake PNG header, and skips those junk bytes before handing data to the player.

> *[Placeholder: add a short GIF or a terminal capture here showing a playlist request being rewritten. Ten seconds of log output saying "request → 200 OK, playlist rewritten" sells the project better than any paragraph.]*

---

## Requirements

- **Python** 3.8+
- **aiohttp** — web server and HTTP client
- **uvloop** — fast event loop (Linux/macOS)
- **backports.zstd** — compression support

> **[Placeholder]: confirm `backports.zstd` is still needed — I couldn't find it imported in `Proxy2.py`. If it's not used, drop it from the install step.**

---

## Installation

```bash
# 1) Clone the repository
git clone https://github.com/DarkFireLight/Proxy-Server.git
cd Proxy-Server

# 2) Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3) Install dependencies
pip install aiohttp uvloop backports.zstd

# 4) Run the proxy
python3 Proxy2.py
```

On startup you'll see a banner and per-request logs. The proxy listens on `127.0.0.1:8080`.

---

## Configuration

Configuration lives at the top of `Proxy2.py`:

| Setting              | Default                     | Description |
|----------------------|-----------------------------|-------------|
| `HOST`               | `127.0.0.1`                 | Interface the proxy binds to. Keep `127.0.0.1` unless you know why you're opening it to the network. |
| `PORT`               | `8080`                      | Port the proxy listens on. |
| `REFERER`            | `https://animeav1.uns.bio/` | Base referer; adjust to the site whose streams you're playing. |
| `HEADERS`            | (see source)                | Headers attached to every upstream request. Uncomment/add `Referer`, `Origin`, `Host`, etc. per target site. |
| `MAX_REINTENTOS`     | `3`                         | Max retry attempts on 403/429/5xx responses. |
| `RETARDO_REINTENTO`  | `4` (seconds)               | Base wait between retries; overridden by `Retry-After` when present. |

> [!WARNING]
> **Bind to `127.0.0.1`.** The proxy forwards requests with *your* headers to arbitrary URLs — exposing it on a public interface would be an open egress gateway. If you ever need remote access, put it behind a VPN or tunnel, not a public port.

> [!NOTE]
> Some header values in the source point at specific third-party CDNs as examples. Review and adjust them to your target before running, and keep any working credentials or signed URL patterns out of the repo.

---

## Endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /proxy?url=<urlencoded>` | Fetches the given URL upstream with the configured headers. `.m3u8` responses are rewritten so all segment URLs route back through the proxy; other responses are streamed through (with junk-byte stripping). Signature query parameters (e.g. `...&signature=...`) are preserved verbatim. |
| `GET /encode?url=<raw-url>` | Utility: given an original URL, returns the already-encoded proxy URL (`http://127.0.0.1:8080/proxy/?url=...`) you can paste into your player. |

### Examples

```bash
# Get a rewritten playlist URL for your player
curl "http://127.0.0.1:8080/encode?url=https://example.com/path/video.m3u8?token=abc123"

# Or hit the proxy directly
curl "http://127.0.0.1:8080/proxy/?url=https%3A%2F%2Fexample.com%2Fpath%2Fvideo.m3u8%3Ftoken%3Dabc123"
```

---

## Project structure

| File | Description |
|------|-------------|
| `Proxy2.py` | The proxy server (playlist rewriting, header injection, retries, junk-byte stripping). |
| `LoggerMod.py` | Shared logging module (same one used in `video-relay`). |
| `LICENSE` | GPL-3.0 license. |

---

## Logs

`LoggerMod` writes a timestamped log per request: upstream URL, HTTP status, remote peer, TLS version and cipher (via a diagnostic `TCPConnector`), and retry/throttling events.

- Errors from malformed requests return **HTTP 418** (missing `url` param) or **500** (upstream failure).
- Logs are verbose by design — useful for debugging header issues, but review them before sharing screenshots (they contain full upstream URLs, which may embed signed tokens).

> [!TIP]
> If `LoggerMod` writes to a file, add it (and any local state) to a `.gitignore`.

---

## Contributing

1. Fork the repo.
2. Create a new branch for your change: `git checkout -b my-change`
3. Test the flow against a real HLS stream.
4. Commit with a clear message: `git commit -m "describe the change"`
5. `git push origin my-change` and open a **pull request**.

**Bug reports:** use [Issues](https://github.com/DarkFireLight/Proxy-Server/issues).

---

## License

Distributed under the **GPL-3.0** license. See [LICENSE](./LICENSE).

---

## Author

**David Padilla** — Costa Rica 🇨🇷
