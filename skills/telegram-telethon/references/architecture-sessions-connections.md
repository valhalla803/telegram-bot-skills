# Telethon: Architecture, Sessions, Connections, and Runtime Options

## 1. Release & Ecosystem Baseline (Dec 2026)

- **Upstream Repo**: Moved from `github.com/LonamiWebs/Telethon` to `https://codeberg.org/Lonami/Telethon` (Feb 2026).
- **Latest PyPI Release**: **`1.46.0`** (Nov 17, 2026; **MTProto Layer 233**).
- **Telethon v2 Status**: Still pre-release (`2.0.0a0` docs using `Client` + `interactive_login()`); no stable v2 release on PyPI yet. Use v1.x for production.
- **License**: MIT.
- **Key Recent v1 Features**:
  - `v1.46.0`: Layer 233.
  - `v1.43.0`: `Button.inline`/`url`/`text` `style` & `icon` support, expandable HTML `<blockquote>`, `python-socks` warning.
  - `v1.41.0`: `send_as`, `effect`, `mime_type` on `send_file`, `<tg-emoji>` in HTML, optional `isal` compression.
  - `v1.40.0`: `send_as`, `effect` on `send_message`.
  - `v1.39.0`: `drop_media_captions` on `forward_messages`.

## 2. Installation & Optional Dependencies

```bash
# Core + C-accelerated AES encryption (strongly recommended)
pip install -U "telethon[cryptg]"

# Optional extras for media, proxies, and compression
pip install pillow hachoir aiohttp "python-socks[asyncio]" isal
```

- `cryptg`: C AES acceleration (turns ~100 KB/s `pyaes` into MB/s transfers).
- `pillow`: Auto-resizes large images so Telegram does not reject them.
- `hachoir`: Extracts audio/video duration, dimensions, title, and artist metadata.
- `aiohttp`: Downloads `WebDocument` files.
- `python-socks[asyncio]`: Native asyncio proxy support.
- `isal`: Faster compression (`v1.41+`).

## 3. `TelegramClient` Constructor & Execution Parameters

```python
from telethon import TelegramClient
from telethon.network.connection import ConnectionTcpFull

client = TelegramClient(
    session="my_session",           # str/Path -> SQLiteSession, or StringSession(...) / MemorySession()
    api_id=123456,
    api_hash="your_api_hash",
    connection=ConnectionTcpFull,   # or ConnectionTcpAbridged / ConnectionTcpObfuscated / ConnectionHttp
    proxy=None,                     # e.g. ("socks5", "127.0.0.1", 1080) with python-socks[asyncio]
    sequential_updates=False,       # True = strict in-order update processing
    flood_sleep_threshold=60,       # Auto-sleep FloodWaitError <= 60s; set 0 to catch all manually
    receive_updates=True,           # False = wrap calls in invokeWithoutUpdates
    catch_up=False,                 # True = fetch missed updates on restart (requires SQLiteSession)
    entity_cache_limit=5000,        # Bounds in-memory entity cache RAM
)
```

## 4. Session Backends (`telethon.sessions`)

- **`SQLiteSession(path)`** (default): Persists auth key, DC info, entity `access_hash` cache, file cache, update state (`pts`/`qts`/`date`/`seq`), and `takeout_id`. Required for `catch_up=True`.
- **`StringSession(string)`**: Compact base64 auth string (`StringSession.save(client.session)`). Ideal for containers/env vars, but starts with an empty entity cache on every restart and does not store `takeout_id`.
- **`MemorySession()`**: Ephemeral in-memory session (`session=None`).
- **Custom `Session`**: Subclass `telethon.sessions.abstract.Session` and implement `get_update_states()` if you need `catch_up=True`.
