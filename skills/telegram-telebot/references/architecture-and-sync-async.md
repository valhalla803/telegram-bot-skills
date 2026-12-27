# pyTelegramBotAPI (telebot): Architecture, Sync vs Async, and Project Layout

## 1. Release & Compatibility Baseline (Dec 2026)

- **Repository**: `eternnoir/pyTelegramBotAPI` (GPL-2.0)
- **Latest Release**: `4.38.1` (Dec 2026; Bot API **10.5** added in `4.38.0`)
- **Python**: `>=3.11` (3.11-3.15, PyPy 3)
- **Core Dependencies**: `requests`, `aiohttp`
- **Optional Extras**:
  - `[redis]` (`redis>=3.4.1`) - Redis FSM state storage
  - `[fastapi]`, `[uvicorn]` - Built-in `run_webhooks()` ASGI server
  - `[json]` (`ujson`) - Faster JSON serialization
  - `[PIL]` (`Pillow`) - Image helpers
  - `[watchdog]` - `restart_on_change=True` auto-reload during development
  - `[coloredlogs]`, `[psutil]` - Diagnostics and colored logging

## 2. Sync `TeleBot` vs Async `AsyncTeleBot`

| Feature | `TeleBot` (`from telebot import TeleBot`) | `AsyncTeleBot` (`from telebot.async_telebot import AsyncTeleBot`) |
| --- | --- | --- |
| **HTTP Client** | `requests` (blocking) | `aiohttp` (non-blocking) |
| **Concurrency** | Thread pool (`threaded=True`, `num_threads=2` default) | Single-thread `asyncio` event loop |
| **Handlers** | `def handler(message):` | `async def handler(message):` |
| **Filters module** | `telebot.custom_filters` | `telebot.asyncio_filters` |
| **Storage module** | `telebot.storage` | `telebot.asyncio_storage` |
| **Middleware base** | `telebot.handler_backends.BaseMiddleware` | `telebot.asyncio_handler_backends.BaseMiddleware` |
| **State middleware** | `telebot.states.sync.middleware.StateMiddleware` | `telebot.states.asyncio.middleware.StateMiddleware` |
| **State context** | `telebot.states.sync.context.StateContext` | `telebot.states.asyncio.context.StateContext` |
| **Polling call** | `bot.infinity_polling(skip_pending=True)` | `await bot.infinity_polling(skip_pending=True)` |

## 3. Recommended Modular Project Layout

`telebot` does not have a built-in `Router` class like `aiogram`. Modularize cleanly by registering handlers through explicit `register_handlers(bot)` functions:

```text
my_telebot/
├── bot.py                  # Entrypoint: creates bot, registers middlewares, filters, handlers
├── config.py               # Env vars (BOT_TOKEN, REDIS_URL, ADMIN_IDS)
├── states.py               # StatesGroup definitions
├── middlewares/
│   └── ban_check.py        # BaseMiddleware subclasses
├── filters/
│   └── admin.py            # SimpleCustomFilter / AdvancedCustomFilter subclasses
├── keyboards/
│   └── menus.py            # InlineKeyboardMarkup, quick_markup, CallbackData factories
├── handlers/
│   ├── __init__.py         # Calls register_* in priority order
│   ├── start.py
│   ├── admin.py
│   └── join_requests.py
└── services/
    └── db.py               # Thread-safe or async DB layer
```

## 4. Polling vs Webhooks

### Long Polling (`infinity_polling`)
Best for development, internal bots, and low-to-medium traffic bots without public HTTPS:

```python
from telebot import util

bot.infinity_polling(
    timeout=20,
    long_polling_timeout=20,
    skip_pending=True,
    allowed_updates=util.update_types,
)
```

### Built-in FastAPI/Uvicorn Webhooks (`run_webhooks`)
Requires `pip install "pyTelegramBotAPI[fastapi,uvicorn]"`. Backed by `SyncWebhookListener` (`telebot.ext.sync.webhooks`) or `AsyncWebhookListener` (`telebot.ext.aio.webhooks`):

```python
bot.run_webhooks(
    listen="0.0.0.0",
    port=8443,
    webhook_url="https://bot.example.com/webhook",
    url_path="/webhook",
    secret_token="my-strong-secret-token",
    allowed_updates=util.update_types,
    drop_pending_updates=True,
)
```
