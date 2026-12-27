---
name: telegram-telebot
description: Complete architecture, SDK reference, sync TeleBot and async AsyncTeleBot patterns, Bot API 10.5 Rich Messages and styled buttons, custom filters, class-based FSM with Redis/Pickle/Memory storage, middlewares, media/albums, Stars payments, inline mode, Telegram Business, forum topics, reactions/boosts, and FastAPI/uvicorn webhooks for pyTelegramBotAPI (telebot v4.38+). Use whenever building, debugging, upgrading, or migrating Telegram bots with pyTelegramBotAPI or import telebot.
license: MIT
---
# pyTelegramBotAPI (telebot) - Complete Bot Engineering Guide

Master engineering guide for building, debugging, and operating production Telegram bots with **pyTelegramBotAPI (`telebot` v4.38.1+, Bot API 10.5, Python >=3.11)**.

## Reference Library (Load Only What You Need)

1. `references/architecture-and-sync-async.md`: Sync `TeleBot` (threaded) vs `AsyncTeleBot` (`aiohttp`/`asyncio`), polling vs built-in FastAPI/uvicorn webhooks, modular project layout, and optional extras.
2. `references/sdk-handlers-filters-keyboards.md`: Exact `TeleBot` init parameters, all 30+ handler decorators, `allowed_updates`, built-in & custom filters (`SimpleCustomFilter`, `AdvancedCustomFilter`, `StateFilter`), `InlineKeyboardMarkup`, `quick_markup`, `CallbackData`, and Bot API 9.4-10.5 styled buttons & `send_rich_message`.
3. `references/fsm-middlewares-media-payments.md`: Class-based FSM (`StatesGroup`, `State`, `StateContext`, `StateMiddleware`, `StateRedisStorage`), `BaseMiddleware` (`use_class_middlewares=True`), `InputFile`/`InputMedia*`/`send_media_group`, Telegram Stars (`XTR`), and `ApiTelegramException` error handling.
4. `references/production-patterns-and-webhooks.md`: Runnable templates for minimal bot, modular handlers, FSM wizard, forced subscription + `chat_join_request` + `chat_member`, flood-safe broadcast, FastAPI/uvicorn webhooks, and practitioner traps.
5. `references/complete-api-reference.md`: Categorized full `TeleBot`/`AsyncTeleBot` method catalog plus runnable examples for Inline Mode, Telegram Business, Forum Topics, Paid Media & Gifts, Reactions & Boosts, and scoped Bot Commands.

## Architectural Decision Matrix

| Decision | Best Choice | Why |
| --- | --- | --- |
| **Execution model** | `AsyncTeleBot` for I/O-heavy or high-concurrency bots; sync `TeleBot` for small/simple bots | Sync `TeleBot` uses `requests` + worker threads (`num_threads=2`); `AsyncTeleBot` uses `aiohttp` + `asyncio` with much higher concurrency. |
| **Multi-step wizard state** | `StatesGroup` + `StateContext` + `StateMiddleware` with `StateRedisStorage` (prod) or `StatePickleStorage` (single-node) | `register_next_step_handler` uses in-memory storage by default and loses all active user flows on restart. |
| **Keyboard creation** | `quick_markup` for fast inline menus; `InlineKeyboardMarkup` + `CallbackData` for structured payloads | `CallbackData` cleanly packs/parses structured callback payloads and integrates with `CallbackDataFilter`. |
| **Rich UI / Dashboards** | `bot.send_rich_message(..., rich_message=InputRichMessage(...))` (Bot API 10.1-10.5) | Native tables, headings, quotes, and in-message buttons; use `send_message(..., parse_mode="HTML")` when link previews are needed. |
| **Production ingress** | `bot.run_webhooks(...)` (FastAPI + uvicorn) or reverse-proxied FastAPI endpoint | Eliminates long-polling overhead; supports `secret_token` header verification. |

## Core Engineering Workflow

1. **Install the right extras**
   - Base: `pip install -U pyTelegramBotAPI`
   - Production extras: `pip install -U "pyTelegramBotAPI[redis,fastapi,uvicorn,json]"` (optional: `[PIL]`, `[watchdog]`, `[coloredlogs]`).
   - Requires Python `>=3.11`.

2. **Initialize `TeleBot` or `AsyncTeleBot` properly**
   - Always pass `parse_mode="HTML"` (never legacy `"Markdown"` which breaks on `_` and `*`).
   - Whenever using `BaseMiddleware` or `StateMiddleware`, **always** pass `use_class_middlewares=True` in the constructor (omitting it causes middlewares to be silently ignored).
   - Pass persistent `state_storage=StateRedisStorage(...)` for production FSM.

3. **Register middlewares, filters, and handlers in strict order**
   - Register `bot.setup_middleware(StateMiddleware(bot))` and any custom `BaseMiddleware`.
   - Register custom filters via `bot.add_custom_filter(custom_filters.StateFilter(bot))` (or `asyncio_filters.StateFilter(bot)` for `AsyncTeleBot`).
   - Remember `telebot` tests handlers in **declaration order** and stops at the **first matching handler**. Put specific commands/states before catch-all handlers.

4. **Enable `allowed_updates` when using `chat_member` or reactions**
   - Telegram does not send `chat_member` updates by default. Pass `allowed_updates=telebot.util.update_types` (or an explicit list including `"chat_member"` and `"chat_join_request"`) to `infinity_polling()` or `run_webhooks()`.

5. **Handle `ApiTelegramException` explicitly**
   - `telebot` has no dedicated subclasses for 429 or 403. Catch `telebot.apihelper.ApiTelegramException` and inspect `e.error_code` (`429` -> read `e.result_json.get("parameters", {}).get("retry_after")`, `403` -> user blocked bot).

## Critical Gotchas

- **`use_class_middlewares=True` is mandatory**: Without it, `StateMiddleware` and `BaseMiddleware` subclasses never run and fail silently.
- **`register_next_step_handler` is volatile**: Loses state on restart unless `next_step_backend=FileHandlerBackend(...)` is configured; prefer class-based FSM for anything beyond trivial scripts.
- **Sync `threaded=True` race conditions**: Default `TeleBot` runs handlers across worker threads (`num_threads=2`). Never mutate shared Python dicts or share a single non-thread-safe SQLite connection without locks/pools.
- **Never block the event loop in `AsyncTeleBot`**: Never call `requests`, `time.sleep`, or sync DB drivers inside `async def` handlers; always `await` every `AsyncTeleBot` method.
- **Missing `chat_member` updates**: If `@bot.chat_member_handler()` never fires, check that `allowed_updates` includes `"chat_member"` and the bot is an admin in the chat.
