# aiogram v3: Architecture, Router Tree, Dependency Injection, and Lifecycle

## 1. Release & Compatibility Baseline (Dec 2026)

- **Repository**: `aiogram/aiogram` (MIT)
- **Latest Release**: `v3.34.0` (Nov 2026; Telegram Bot API **10.5**)
- **Python**: `>=3.11,<3.16`
- **Core Dependencies**: `aiohttp`, `pydantic>=2.8.0`, `magic-filter`, `aiofiles`, `certifi`, `typing-extensions`
- **Optional Extras**: `[fast]` (`uvloop`, `aiodns`), `[redis]` (`redis[hiredis]`), `[mongo]`, `[proxy]` (`aiohttp-socks`), `[i18n]` (`Babel`), `[signature]` (`cryptography`), `[cli]`

## 2. Core Components

- **`Bot`**: Async HTTP client (`AiohttpSession` by default) with `DefaultBotProperties`:
  ```python
  from aiogram import Bot
  from aiogram.client.default import DefaultBotProperties
  from aiogram.enums import ParseMode

  bot = Bot(
      token=BOT_TOKEN,
      default=DefaultBotProperties(
          parse_mode=ParseMode.HTML,
          link_preview_is_disabled=True,
          protect_content=False,
      ),
  )
  ```
- **`Dispatcher`**: Root `Router` managing update polling/webhook dispatch, FSM `storage`, `events_isolation`, and global workflow `data`.
- **`Router`**: Composable sub-router with its own observers (`message`, `callback_query`, `chat_member`, etc.), filters, and middlewares.

```text
my_aiogram_bot/
├── main.py                 # Entrypoint (polling or aiohttp webhook app)
├── config.py               # Pydantic Settings
├── middlewares/
│   ├── db.py               # Injects DB session into data["session"]
│   └── ban.py              # Outer middleware blocking banned users
├── filters/
│   └── role.py             # Custom BaseFilter (IsAdmin)
├── states/
│   └── forms.py            # StatesGroup definitions
├── keyboards/
│   ├── callbacks.py        # Pydantic CallbackData factories
│   └── builders.py         # InlineKeyboardBuilder / ReplyKeyboardBuilder
└── routers/
    ├── __init__.py         # Aggregates routers
    ├── admin.py
    ├── user.py
    └── membership.py       # chat_join_request & chat_member
```

## 3. Dependency Injection (DI)

`aiogram` inspects each handler's function signature and automatically injects matching keys from workflow `data`:
- Built-in injected keys: `bot`, `dispatcher`, `router`, `state` (`FSMContext`), `raw_state`, `event_from_user`, `event_chat`, `command` (`CommandObject` when using `Command`/`CommandStart`).
- Custom keys: pass kwargs to `Dispatcher(db=pool)` or `dp.start_polling(bot, db=pool)`, set `data["repo"] = Repo(...)` in a middleware, or return a `dict` from a `BaseFilter` (`return {"user_record": row}`).

## 4. Lifecycle Hooks (`startup` / `shutdown`)

```python
@dp.startup()
async def on_startup(bot: Bot):
    me = await bot.get_me()  # Returns BotFullInfo in v3.34.0+
    print(f"Started @{me.username} ({me.full_name})")

@dp.shutdown()
async def on_shutdown(bot: Bot):
    await bot.session.close()
```

## 5. Key Breaking Changes (v2 -> v3 & v3.33-3.34)

- **v3.34.0**: `Bot.get_me()` and `Bot.me()` return `BotFullInfo` (not `User`; no `.last_name`).
- **v3.33.0**: Sync filters returning a coroutine now raise `TypeError` instead of passing silently; minimum `pydantic` is `2.8.0`; webhook bodies strictly decode as UTF-8.
- **v3.7+**: `Bot(token, parse_mode=...)` removed; use `DefaultBotProperties`.
- **v3.0+**: `executor.start_polling` removed; use `await dp.start_polling(bot, allowed_updates=dp.resolve_used_update_types())`.
