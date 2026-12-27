# Pyrogram & Kurigram: Ecosystem, Architecture, and Client Lifecycle

## 1. Pyrogram Fork Ecosystem (Dec 2026)

| Project | Repo & Status | Latest Version | Python | MTProto Layer | Notes |
| --- | --- | --- | --- | --- | --- |
| **Kurigram** (Recommended) | `kurigram-org/kurigram` (Active) | `v2.2.28` (Nov 2026) | `>=3.10` | **Layer 233** | Drop-in `import pyrogram`. Adds Topics/Forums, Stories, Business, Stars/Gifts, Paid Media, `ButtonStyle`, `send_rich_message` (Bot API 10.2/10.3), fake-TLS MTProxy, `uvloop` auto-select, `kuricrypt`. |
| **Pyrogram** (Legacy) | `pyrogram/pyrogram` (Stalled) | `v2.0.106` (Apr 2023) | `>=3.7` | Layer 158 | Unmaintained; missing modern TL types and Bot API 7-10 features. |
| **Pyrofork** | `Mayuri-Chan/pyrofork` (Archived) | `2.3.69` (Dec 2025) | `>=3.10` | Older layer | Archived on GitHub; superseded by Kurigram. |

## 2. Installation Commands

```bash
# Always remove conflicting packages that share the `pyrogram` namespace
pip uninstall -y pyrogram pyrofork tgcrypto

# Standard install
pip install -U kurigram

# Recommended fast install (kuricrypt Rust AES-IGE + uvloop on Linux/macOS)
pip install -U "kurigram[fast]"

# Optional QR login support
pip install -U "kurigram[qrcode]"
```

## 3. `Client` Architecture (Bot Mode vs Userbot Mode)

```python
from pyrogram import Client, enums

# Bot mode
bot = Client(
    name="my_bot",
    api_id=123456,
    api_hash="your_api_hash",
    bot_token="123456:ABC...",
    plugins=dict(root="plugins"),
    parse_mode=enums.ParseMode.HTML,
    workers=16,
    max_concurrent_transmissions=4,
    sleep_threshold=20,
)

# Userbot mode (stateless container with session_string)
userbot = Client(
    name="my_account",
    api_id=123456,
    api_hash="your_api_hash",
    session_string="BQA...",
    in_memory=True,
)
```

Exporting a session string once:
```python
async with Client("temp", api_id=API_ID, api_hash=API_HASH) as app:
    print(await app.export_session_string())
```

## 4. Event Loop & Lifecycle Modes

Kurigram `v2.2.27+` automatically selects **`uvloop`** on Linux/macOS when installed, falling back to standard `asyncio`.

- **Single client (sync entrypoint)**: `app.run()`
- **Async context manager (one-off scripts)**: `async with Client(...) as app:`
- **Manual lifecycle with `idle()`**:
  ```python
  import asyncio
  from pyrogram import Client, idle

  async def main():
      app = Client("bot", api_id=..., api_hash=..., bot_token=...)
      await app.start()
      await idle()
      await app.stop()

  asyncio.run(main())
  ```
- **Multi-client (`compose`)**:
  ```python
  import asyncio
  from pyrogram import Client, compose

  async def main():
      clients = [
          Client("bot", api_id=..., api_hash=..., bot_token=...),
          Client("user", api_id=..., api_hash=..., session_string=..., in_memory=True),
      ]
      await compose(clients)

  asyncio.run(main())
  ```

## 5. Smart `plugins` Project Structure

```text
my_kurigram_bot/
├── main.py                 # Creates Client(plugins=dict(root="plugins")) and calls app.run()
├── config.py
└── plugins/
    ├── gatekeeper.py       # @Client.on_message(..., group=-1)
    ├── start.py            # @Client.on_message(filters.command("start"))
    ├── admin.py
    └── join_requests.py    # @Client.on_chat_join_request(...)
```

You can restrict loaded plugins with `plugins=dict(root="plugins", include=["start", "admin"], exclude=["debug"])`.
