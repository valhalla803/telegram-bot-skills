# Telethon (v1.46+, Layer 233): Complete Client API Catalog & Advanced MTProto Features

Comprehensive categorized `TelegramClient` method catalog and runnable examples for history/participant/dialog iteration, group & channel moderation, inline mode, reactions, forum topics, stories, folders, takeout, and proxies.

## 1. Complete Categorized `TelegramClient` Method Catalog

| Category | Core `TelegramClient` Methods |
| --- | --- |
| **Messages & Editing** | `send_message`, `edit_message`, `forward_messages`, `delete_messages`, `get_messages`, `pin_message`, `unpin_message`, `send_read_acknowledge`, `action` (context manager for typing/uploading) |
| **Media & Files** | `send_file` (handles photos, videos, albums via list, documents, voice, video_note, stickers), `upload_file`, `download_media`, `download_file`, `iter_download`, `download_profile_photo` |
| **Iteration & Search** | `iter_messages` / `get_messages`, `iter_participants` / `get_participants`, `iter_dialogs` / `get_dialogs`, `iter_admin_log` / `get_admin_log`, `iter_profile_photos`, `iter_drafts` |
| **Moderation & Permissions** | `edit_permissions`, `edit_admin`, `kick_participant`, `get_permissions`, `delete_dialog` |
| **Entities & Auth** | `get_me`, `get_entity`, `get_input_entity`, `start`, `connect`, `disconnect`, `sign_in`, `sign_up`, `qr_login`, `log_out`, `is_user_authorized`, `send_code_request` |
| **Conversations & Events** | `conversation`, `on`, `add_event_handler`, `remove_event_handler`, `list_event_handlers`, `catch_up`, `run_until_disconnected` |
| **Inline Mode (Userbot)** | `inline_query` (call inline bots programmatically) |
| **Takeout & Stats** | `takeout` (rate-limit-friendly bulk export session), `get_stats` |
| **Raw MTProto (Layer 233)** | `await client(functions.<namespace>.<MethodRequest>(...))` — covers 100% of Telegram Layer 233 (join requests, forum topics, reactions, stories, boosts, folders, Stars/gifts, business) |

## 2. History, Search, Dialogs & Participant Iteration

```python
from telethon.tl import types

# Iterate messages with server-side search & media filter (userbot)
async for msg in client.iter_messages(
    chat,
    limit=200,
    search="report",
    filter=types.InputMessagesFilterDocument(),
):
    print(msg.id, msg.file.name if msg.file else "")

# Iterate only admins in a group/channel (works for bots & userbots)
async for user in client.iter_participants(
    chat,
    filter=types.ChannelParticipantsAdmins(),
):
    print(user.id, user.username)

# Iterate dialogs & folders (userbot)
async for dialog in client.iter_dialogs(limit=100):
    print(dialog.id, dialog.name, dialog.unread_count)
```

## 3. Group & Channel Moderation (`edit_permissions`, `edit_admin`, `kick_participant`)

```python
from datetime import timedelta

# Mute a user for 1 hour
await client.edit_permissions(
    entity=GROUP_ID,
    user=USER_ID,
    until_date=timedelta(hours=1),
    send_messages=False,
)

# Ban a user permanently
await client.edit_permissions(GROUP_ID, USER_ID, view_messages=False)

# Unban a user
await client.edit_permissions(GROUP_ID, USER_ID, view_messages=True)

# Promote an admin with specific rights
await client.edit_admin(
    entity=CHANNEL_ID,
    user=ADMIN_ID,
    post_messages=True,
    delete_messages=True,
    invite_users=True,
    title="Moderator",
)

# Check a user's permissions
perms = await client.get_permissions(CHANNEL_ID, USER_ID)
is_admin = perms.is_admin or perms.is_creator
```

## 4. Inline Mode (`events.InlineQuery`)

```python
from telethon import events, Button

@client.on(events.InlineQuery)
async def on_inline(event: events.InlineQuery.Event):
    q = event.text.strip() or "Telethon"
    builder = event.builder
    results = [
        builder.article(
            title=f"Send: {q}",
            description="Formatted HTML card",
            text=f"<b>Result:</b> {q}",
            parse_mode="html",
            buttons=[Button.url("Open", "https://t.me/mybot")],
        )
    ]
    await event.answer(results, cache_time=10, private=True)
```

## 5. Reactions, Forum Topics, Stories, Boosts & Folders (Raw TL Layer 233)

Whenever a newer Layer 233 feature has no high-level wrapper on `TelegramClient`, invoke `functions.*` directly:

```python
from telethon.tl import functions, types

# 1. Send a reaction
await client(functions.messages.SendReactionRequest(
    peer=await client.get_input_entity(chat_id),
    msg_id=msg_id,
    reaction=[types.ReactionEmoji(emoticon="🔥")],
))

# 2. Create a forum topic
res = await client(functions.channels.CreateForumTopicRequest(
    channel=await client.get_input_entity(SUPERGROUP_ID),
    title="Support #101",
))

# 3. Approve or decline a private join request
await client(functions.messages.HideChatJoinRequestRequest(
    peer=await client.get_input_entity(CHANNEL_ID),
    user_id=await client.get_input_entity(USER_ID),
    approved=True,
))

# 4. List channel boosts
boosts = await client(functions.premium.GetBoostsListRequest(
    peer=await client.get_input_entity(CHANNEL_ID),
    offset="",
    limit=20,
))

# 5. Set bot commands (bot mode)
await client(functions.bots.SetBotCommandsRequest(
    scope=types.BotCommandScopeDefault(),
    lang_code="",
    commands=[
        types.BotCommand(command="start", description="Start the bot"),
        types.BotCommand(command="help", description="Show help"),
    ],
))
```

## 6. Takeout (Bulk Export) & Proxy Setup (`python-socks[asyncio]`)

```python
import python_socks
from telethon import TelegramClient

# Modern asyncio proxy (avoid legacy pysocks)
client = TelegramClient(
    "my_session",
    API_ID,
    API_HASH,
    proxy=(python_socks.ProxyType.SOCKS5, "127.0.0.1", 1080, True, "user", "pass"),
)

# Rate-limit-friendly bulk export via takeout (userbot)
async with client.takeout() as takeout:
    async for msg in takeout.iter_messages(chat, wait_time=0):
        pass
```

- For **voice/video calls** in userbots, Telethon handles MTProto call signaling while external WebRTC/media bridges (such as `py-tgcalls`) handle audio/video streaming.
