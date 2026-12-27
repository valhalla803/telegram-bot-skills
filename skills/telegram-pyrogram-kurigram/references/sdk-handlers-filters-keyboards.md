# Pyrogram & Kurigram: Handlers, Filters, Keyboards, and Conversations

## 1. Handler Types (34 Modules in Kurigram `v2.2.28`)

Register via decorators (`@app.on_message(...)` or unbound `@Client.on_message(...)` inside `plugins/`) or `app.add_handler(Handler(callback, filter), group=0)`:

- **Core**: `MessageHandler`, `EditedMessageHandler`, `DeletedMessagesHandler`, `CallbackQueryHandler`, `InlineQueryHandler`, `ChosenInlineResultHandler`, `ChatMemberUpdatedHandler`, `ChatJoinRequestHandler`, `RawUpdateHandler`, `UserStatusHandler`, `PollHandler`, `PreCheckoutQueryHandler`, `ShippingQueryHandler`, `DisconnectHandler`.
- **Kurigram modern additions**: `BusinessConnectionHandler`, `BusinessMessageHandler`, `EditedBusinessMessageHandler`, `DeletedBusinessMessagesHandler`, `ChatBoostHandler` (`@app.on_chat_boost`), `MessageReactionHandler`, `MessageReactionCountHandler`, `PurchasedPaidMediaHandler`, `StoryHandler`, `GuestMessageHandler`, `ManagedBotUpdatedHandler`, `StoppedMessageGenerationHandler`, `WidgetQueryHandler`, `SharedWidgetQueryHandler`, `ConnectHandler`, `StartHandler`, `StopHandler`, `ErrorHandler`.

### Multi-Group Dispatch & Propagation Control
- Handlers are grouped by integer `group` (default `0`). Lower numbers run first (`-1` -> `0` -> `1`).
- Inside each group, only the **first** matching handler runs.
- Call `raise StopPropagation` (or `await message.stop_propagation()`) to stop all subsequent groups from running.
- Call `raise ContinuePropagation` (or `await message.continue_propagation()`) to let the next matching handler in the same group also run.

## 2. Filters (`from pyrogram import filters`)

- **Built-in filters**: `command`, `regex`, `private`, `group`, `channel`, `me`, `bot`, `user`, `chat`, `media`, `photo`, `video`, `document`, `audio`, `voice`, `animation`, `sticker`, `reply`, `forwarded`, `incoming`, `outgoing`.
- **Kurigram additions**: `business`, `linked_channel`, `topic`.
- **Logical combinators**: `&` (AND), `|` (OR), `~` (NOT).
- **Custom filters (`filters.create`)**:

```python
from pyrogram import Client, filters

async def is_admin_func(flt, client: Client, message) -> bool:
    return bool(message.from_user and message.from_user.id in flt.admins)

def admin_only(admins: set[int]):
    return filters.create(is_admin_func, name="AdminOnly", admins=admins)

@Client.on_message(filters.command("ban") & admin_only({8079813777}))
async def ban_cmd(client, message):
    await message.reply("Admin verified.")
```

## 3. Keyboards, `ButtonStyle`, and Rich Messages

```python
from pyrogram import enums
from pyrogram.types import (
    InlineKeyboardMarkup,
    InlineKeyboardButton,
    ReplyKeyboardMarkup,
    KeyboardButton,
    ReplyKeyboardRemove,
)

# Styled inline buttons (Kurigram ButtonStyle + direct str copy_text in v2.2.27+)
kb = InlineKeyboardMarkup([
    [
        InlineKeyboardButton("Confirm", callback_data="ok", style=enums.ButtonStyle.SUCCESS),
        InlineKeyboardButton("Cancel", callback_data="cancel", style=enums.ButtonStyle.DANGER),
    ],
    [
        InlineKeyboardButton("Copy Link", copy_text="https://t.me/mybot?start=xyz", style=enums.ButtonStyle.PRIMARY),
    ],
])
```

### Bot API 10.2/10.3 Rich Messages (`send_rich_message`)
Kurigram `v2.2.26+` implements `await client.send_rich_message(chat_id, rich_message=types.InputRichMessage(...), business_connection_id=...)` for native headings, tables, blockquotes, and in-message buttons.

## 4. Conversations & FSM Add-ons (2026 Ecosystem)

Core Kurigram does not include `client.ask()`. Choose one of these approaches:

1. **`pyroflow`** (`pip install pyroflow`): Modern conversation engine with `ask()`, `ask_until()`, `ask_callback_query()`, `listen_message()`, `CallbackData`, and per-user concurrency coordination (`CoordinatedDispatcher`). Always set `listen_timeout`.
2. **`kurigram-addons`** (`pip install "kurigram-addons[redis]"` or `[sqlite]`): Adds `InlineKeyboard`, `CallbackData`, middlewares, DI (`Depends`), flood-safe broadcasts, and Redis/SQLite FSM.
3. **`patchpyro`** (`pip install patchpyro`): Lightweight fork of `pyromod` monkeypatching `Client.ask` and `Client.listen`.
