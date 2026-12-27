# Telethon: High-Level Client Methods, Raw TL API, Media, and Errors

## 1. High-Level `TelegramClient` Methods

- **Messaging**:
  - `send_message(entity, message, *, reply_to=None, parse_mode=(), link_preview=True, file=None, buttons=None, silent=None, schedule=None, comment_to=None, send_as=None, effect=None)`
  - `edit_message(entity, message, text, *, parse_mode=(), buttons=None, file=None)`
  - `delete_messages(entity, message_ids, *, revoke=True)` (auto-chunks >100 IDs)
  - `forward_messages(entity, messages, from_peer=None, *, drop_author=None, drop_media_captions=None, as_album=None)`
  - `iter_messages(entity, limit=None, *, search=None, filter=None, from_user=None, reverse=False, reply_to=None)`
- **Uploads & Downloads**:
  - `send_file(entity, file, *, caption=None, force_document=False, progress_callback=None, attributes=None, thumb=None, voice_note=False, video_note=False, supports_streaming=False, mime_type=None, buttons=None, send_as=None, effect=None)` — pass a list of files for albums.
  - **In-memory images (`v1.31+`)**: Set `buf = BytesIO(data); buf.name = "photo.jpg"` so Telegram detects the image format.
  - `download_media(message, file=None, *, thumb=None, progress_callback=None)` — pass `file=bytes` to download directly into memory; `progress_callback(received, total)` may be `async def`.
- **Entities, Dialogs & Admin**:
  - `get_input_entity(peer)` (cached, 0 API calls) vs `get_entity(peer)` (always network call).
  - `iter_dialogs(limit=None, *, archived=None, folder=None)`
  - `iter_participants(entity, limit=None, *, search="", filter=None)`
  - `get_permissions(entity, user=None)`, `edit_admin(entity, user, ...)`, `edit_permissions(entity, user, until_date=..., view_messages=False)`

## 2. Raw TL API & Utilities

```python
from telethon import functions, types, utils

peer = await client.get_input_entity("telegram")
full = await client(functions.channels.GetFullChannelRequest(channel=peer))
print(full.full_chat.about)

# Convert peer to Bot-API-style marked ID (-100... for channels/supergroups)
marked_id = utils.get_peer_id(peer, add_mark=True)

# Pack/resolve Bot API file_id
file_id = utils.pack_bot_file_id(message.media)
```

## 3. Error Hierarchy (`telethon.errors`)

- `FloodWaitError` (`.seconds`), `SlowModeWaitError`, `PeerFloodError`
- `SessionPasswordNeededError` (2FA required on user login)
- `AuthKeyDuplicatedError` (same session used concurrently from two locations)
- `UserDeactivatedBanError`, `UserIsBlockedError`, `UserNotParticipantError`
- `ChatAdminRequiredError`, `ChannelPrivateError`, `MessageNotModifiedError`, `PhoneCodeExpiredError`
