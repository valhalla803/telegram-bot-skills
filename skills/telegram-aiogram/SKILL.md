---
name: telegram-aiogram
description: Complete architecture, SDK reference, Router tree and dependency injection, Magic Filters (F), typed Pydantic CallbackData, FSMContext with RedisStorage, outer and inner BaseMiddleware, Bot API 10.5 Rich Messages and styled buttons, MediaGroupBuilder, Stars payments, inline mode, Telegram Business, forum topics, i18n, pytest testing, and aiohttp webhooks for aiogram v3 (v3.34+). Use whenever building, debugging, upgrading, or migrating Telegram bots with aiogram v3.
license: MIT
---
# aiogram v3 - Complete Bot Engineering Guide

Master engineering guide for building, architecting, and operating production Telegram bots with **aiogram v3 (`v3.34.0+`, Bot API 10.5, Python `>=3.11,<3.16`)**.

## Reference Library (Load Only What You Need)

1. `references/architecture-routers-di.md`: Async `Bot` + `Dispatcher` + `Router` tree, `DefaultBotProperties`, dependency injection, lifecycle hooks (`startup`/`shutdown`), polling vs webhooks, and `aiogram` v2->v3 & v3.33/v3.34 breaking changes.
2. `references/sdk-filters-keyboards-rich.md`: All 30+ `Router` observers, `resolve_used_update_types()`, Magic Filters (`F`), `Command`/`CommandStart(deep_link=True)`, `ChatMemberUpdatedFilter`, `BaseFilter`, `InlineKeyboardBuilder`, typed `CallbackData`, and Bot API 9.4-10.5 styled buttons & `send_rich_message`.
3. `references/fsm-middlewares-media-payments.md`: `FSMContext`, `StatesGroup`, `MemoryStorage` vs `RedisStorage` + `RedisEventIsolation`, outer vs inner `BaseMiddleware`, `FSInputFile`/`URLInputFile`/`BufferedInputFile`, `MediaGroupBuilder`, Stars (`XTR`), and `aiogram.exceptions` + `ErrorEvent`.
4. `references/production-patterns-and-webhooks.md`: Runnable templates for modular `Router` architecture, FSM wizard, forced subscription + `chat_join_request` + `chat_member`, flood-safe broadcast, `SimpleRequestHandler` / `TokenBasedRequestHandler` webhooks, and practitioner traps.
5. `references/complete-api-reference.md`: Categorized full `Bot` method catalog plus runnable examples for Inline Mode, Telegram Business, Forum Topics, Paid Media & Gifts, Reactions & Boosts, `aiogram.utils.i18n`, and `pytest-asyncio` testing.

## Architectural Decision Matrix

| Decision | Best Choice | Why |
| --- | --- | --- |
| **Bot defaults (parse_mode, link_preview)** | `Bot(token, default=DefaultBotProperties(parse_mode=ParseMode.HTML))` | Passing `parse_mode` directly to `Bot(...)` was removed in aiogram 3.7+. |
| **Code organization** | Modular `Router()` files included via `dp.include_routers(...)` | Clean separation of concerns, per-router middlewares/filters, and predictable resolution order. |
| **Callback routing** | Subclass `aiogram.filters.callback_data.CallbackData` (Pydantic) | Type-safe packing/unpacking and automatic filter matching (`MyCB.filter(F.action == "buy")`). |
| **FSM storage (production)** | `RedisStorage.from_url(...)` + `RedisEventIsolation` | Survives restarts and prevents concurrent race conditions per user/chat. |
| **Filtering & access control** | Outer middleware for global auth/ban/throttling; `BaseFilter` / `F` for routing | Outer middlewares run before filters on every update; inner middlewares run only after filters pass. |
| **Update subscriptions** | `allowed_updates=dp.resolve_used_update_types()` | Automatically subscribes to `chat_member`, `chat_join_request`, `message_reaction`, etc. based on registered handlers. |

## Core Engineering Workflow

1. **Install with recommended production extras**
   - Base: `pip install -U aiogram`
   - Production fast stack: `pip install -U "aiogram[fast,redis]"` (`uvloop` + `aiodns` + `redis[hiredis]`).
   - Optional extras: `[mongo]`, `[proxy]` (`aiohttp-socks`), `[i18n]` (`Babel`), `[signature]` (`cryptography`), `[cli]`.

2. **Structure handlers as a `Router` tree**
   - Create one `router = Router(name=...)` per feature module (`start.py`, `admin.py`, `payments.py`).
   - Register routers on `Dispatcher` in priority order (`dp.include_routers(admin.router, user.router)`).
   - Inject shared dependencies (`db_pool`, `config`, `redis`) via `Dispatcher(db=pool)` or outer middleware `data["db"] = pool` so handlers declare only the parameters they need.

3. **Use `DefaultBotProperties` and Pydantic models correctly**
   - `Message` and all Telegram types are immutable Pydantic v2 models.
   - Prefer bound helpers (`await message.answer(...)`, `await message.reply(...)`, `await callback.answer(...)`) over manual `bot.send_message(message.chat.id, ...)`.

4. **Handle errors cleanly with typed exceptions and `@router.error()`**
   - Catch `TelegramRetryAfter` (`.retry_after`), `TelegramForbiddenError` (bot blocked), and `TelegramBadRequest` (e.g., message not modified).
   - Register a global `@dp.error()` handler receiving `ErrorEvent(update, exception)` for structured logging/alerting.

5. **Use `resolve_used_update_types()` in polling and webhooks**
   - Always pass `allowed_updates=dp.resolve_used_update_types()` to `dp.start_polling(bot, ...)` or `bot.set_webhook(...)` so `chat_member` and reaction observers actually receive updates.

## Critical Gotchas

- **`Bot.get_me()` / `Bot.me()` return `BotFullInfo` in v3.34.0+**: Not `User` - it has `full_name`, `url`, `mention_html()`, `active_usernames`, etc., but **no `last_name`**.
- **Sync filters returning coroutines raise `TypeError` in v3.33.0+**: Always declare async filters with `async def`.
- **v2 -> v3 breaking changes**: `executor.start_polling` and `Bot(token, parse_mode=...)` do not exist in v3; use `await dp.start_polling(bot)` and `DefaultBotProperties`.
- **Callback query `message` can be `None`**: Inline-mode callbacks (and `set_my_settings(callback_query_mode=...)` in Bot API 10.5) may carry `inline_message_id` instead of `message`. Always guard `if callback.message:`.
- **Token redaction in v3.33.0+**: Network error messages redact bot tokens as `<bot id>:***` (original exception on `.original`).
