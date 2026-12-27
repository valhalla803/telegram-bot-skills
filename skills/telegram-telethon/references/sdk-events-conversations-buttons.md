# Telethon: Events, Modular Handlers, Conversations, and Buttons

## 1. Event System (`telethon.events`)

All event builders accept `chats=None`, `blacklist_chats=False`, and `func=None` (`func` may be `async def`):

- `events.NewMessage(chats=..., from_users=..., incoming=..., outgoing=..., forwards=..., pattern=..., func=...)`
- `events.MessageEdited(...)` (subclasses `NewMessage`)
- `events.MessageDeleted(...)`
- `events.CallbackQuery(chats=..., data=..., pattern=..., func=...)`
- `events.InlineQuery(...)`
- `events.ChatAction(...)` (joins, invites, leaves, kicks, title/photo changes, pins)
- `events.UserUpdate(...)` (typing, online/offline, last seen)
- `events.Album(...)` (groups incoming media album messages into `event.messages`)
- `events.MessageRead(...)`
- `events.Raw(types=..., func=...)` (raw MTProto `Update` objects)

### Propagation & Modular Registration
- Unlike `aiogram`/`telebot`, Telethon runs **every** matching handler unless a handler executes `raise events.StopPropagation`.
- Modularize handlers without importing `client` via `@events.register(...)`:

```python
# handlers/ping.py
from telethon import events

@events.register(events.NewMessage(pattern=r"^/ping$"))
async def ping_handler(event):
    await event.reply("pong")
    raise events.StopPropagation

# main.py:
# client.add_event_handler(ping_handler)
```

## 2. Conversations (`client.conversation`)

Native multi-step dialog context manager:

```python
import asyncio
from telethon import events

@client.on(events.NewMessage(pattern=r"^/register$"))
async def register(event):
    try:
        async with client.conversation(event.chat_id, timeout=60, exclusive=True) as conv:
            await conv.send_message("Enter your name:")
            name_msg = await conv.get_response()
            await conv.send_message("Enter your email:")
            email_msg = await conv.get_response()
            await conv.send_message(f"Saved: {name_msg.text} ({email_msg.text})")
    except asyncio.TimeoutError:
        await event.respond("Timed out. Send /register to try again.")
```

Additional `conv` methods: `send_file()`, `get_edit()`, `get_reply()`, `wait_event(events.CallbackQuery(...))`, `cancel()`, `cancel_all()`.

## 3. Buttons (`telethon.tl.custom.Button`) & HTML Formatting

`Button` supports `style` and `icon` starting in **Telethon v1.43+**:

```python
from telethon import Button

buttons = [
    [Button.inline("Approve", b"ok", style="success"), Button.inline("Reject", b"no", style="danger")],
    [Button.url("Open Docs", "https://docs.telethon.dev", style="primary")],
]
await client.send_message(chat_id, "<b>Choose an action:</b>", buttons=buttons, parse_mode="html")
```

- Other builders: `Button.text(text, resize=True, single_use=False, persistent=True, placeholder=...)`, `Button.request_phone(...)`, `Button.request_location(...)`, `Button.auth(...)`, `Button.buy(...)`, `Button.clear()`, `Button.force_reply(...)`.
- Never mix inline buttons (`Button.inline`/`Button.url`) with reply keyboard buttons (`Button.text`) in the same message.
- HTML formatting supports `<pre><code class="language-python">...</code></pre>`, `<tg-emoji emoji-id="...">` (`v1.41+`), and `<blockquote expandable>` (`v1.43+`).
