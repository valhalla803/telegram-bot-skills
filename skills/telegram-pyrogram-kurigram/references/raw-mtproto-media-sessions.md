# Pyrogram & Kurigram: Media I/O, Raw MTProto, Peers, and Errors

## 1. Media Upload, Download, Streaming, and Cancellation

- **Path support**: Kurigram `v2.2.26+` accepts `pathlib.Path` across all file upload parameters (`send_photo`, `send_document`, `send_video`, etc.).
- **Progress callbacks & cancellation**: Raising `pyrogram.StopTransmission` inside a progress callback cleanly cancels both uploads and downloads (`v2.2.27+`).

```python
from pathlib import Path
from pyrogram import StopTransmission

async def progress(current: int, total: int, max_bytes: int):
    if total and total > max_bytes:
        raise StopTransmission
    if total:
        print(f"{current * 100 / total:.1f}%")

# Download with progress
saved = await message.download(
    file_name=Path("downloads") / "video.mp4",
    progress=progress,
    progress_args=(50 * 1024 * 1024,),
)

# Stream media chunks directly without saving to disk
async for chunk in client.stream_media(message):
    process_chunk(chunk)
```

## 2. Raw MTProto API (`client.invoke`)

When high-level methods do not expose a Telegram feature, invoke raw TL functions directly:

```python
from pyrogram import raw

peer = await client.resolve_peer(chat_id)
full_user = await client.invoke(raw.functions.users.GetFullUser(id=peer))

# Example: raw channel full info
channel_peer = await client.resolve_peer(-1001234567890)
full_chat = await client.invoke(raw.functions.channels.GetFullChannel(channel=channel_peer))
```

## 3. Peer Resolution & Session Internals

- Every MTProto peer requires an `access_hash` cached in the session SQLite DB (`peers` table; `peers.type` became `TEXT` in Kurigram `v2.2.27`).
- In Kurigram `v2.2.27+`, `SQLiteStorage` supports disabling automatic vacuuming for faster startup on large peer databases.
- Always warm peer cache before accessing raw numeric IDs on a new session (`await client.get_chat(username_or_id)` or iterating `client.get_dialogs()`).

## 4. Error Handling (`pyrogram.errors`)

Key exceptions:
- `FloodWait` (`e.value` = seconds to wait; sleeps automatically if `e.value <= sleep_threshold`)
- `FLOOD_SKIP_FAILED_WAIT` (420, added in `v2.2.27`)
- `RPCError` (in `v2.2.27+`, `.value` was split into `.parameter` and `.raw_error`)
- `PeerIdInvalid`, `UserIsBlocked`, `UserNotParticipant`, `ChatAdminRequired`, `ChannelPrivate`, `MessageNotModified`, `AuthKeyUnregistered`, `SessionRevoked`, `MessageIdsEmpty`, `MESSAGE_IDS_MISMATCH`
