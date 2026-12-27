# aiogram v3: Production Patterns, Webhooks, and Traps

## 1. Forced Subscription + Join Request + Cleanup on Approval/Leave

```python
from aiogram import Bot, Router
from aiogram.exceptions import TelegramBadRequest, TelegramForbiddenError
from aiogram.types import ChatJoinRequest, ChatMemberUpdated

CHANNEL_ID = -1001234567890
PENDING_REQUESTS: set[int] = set()  # Use PostgreSQL/SQLite/Redis in production

router = Router(name="membership")

@router.chat_join_request()
async def on_join_request(req: ChatJoinRequest):
    if req.chat.id == CHANNEL_ID:
        PENDING_REQUESTS.add(req.from_user.id)

@router.chat_member()
async def on_chat_member(update: ChatMemberUpdated):
    if update.chat.id == CHANNEL_ID:
        PENDING_REQUESTS.discard(update.new_chat_member.user.id)

async def is_subscribed(bot: Bot, user_id: int) -> bool:
    try:
        member = await bot.get_chat_member(CHANNEL_ID, user_id)
        if member.status in {"creator", "administrator", "member"}:
            PENDING_REQUESTS.discard(user_id)
            return True
        if member.status == "restricted" and getattr(member, "is_member", False):
            PENDING_REQUESTS.discard(user_id)
            return True
        if member.status == "kicked":
            PENDING_REQUESTS.discard(user_id)
            return False
    except (TelegramBadRequest, TelegramForbiddenError):
        pass
    return user_id in PENDING_REQUESTS
```

## 2. Flood-Safe Broadcast

```python
import asyncio
from aiogram import Bot
from aiogram.exceptions import TelegramRetryAfter, TelegramForbiddenError, TelegramAPIError

async def broadcast(bot: Bot, user_ids: list[int], from_chat_id: int, message_id: int):
    sent = failed = 0
    for uid in user_ids:
        try:
            await bot.copy_message(chat_id=uid, from_chat_id=from_chat_id, message_id=message_id)
            sent += 1
            await asyncio.sleep(0.04)  # Stay safely under 30 msg/s global limit
        except TelegramRetryAfter as e:
            await asyncio.sleep(e.retry_after + 1)
            await bot.copy_message(chat_id=uid, from_chat_id=from_chat_id, message_id=message_id)
            sent += 1
        except (TelegramForbiddenError, TelegramAPIError):
            failed += 1
    return sent, failed
```

## 3. Production `aiohttp` Webhook Server (`SimpleRequestHandler`)

```python
import os
from aiohttp import web
from aiogram import Bot, Dispatcher
from aiogram.client.default import DefaultBotProperties
from aiogram.enums import ParseMode
from aiogram.webhook.aiohttp_server import SimpleRequestHandler, setup_application

BOT_TOKEN = os.environ["BOT_TOKEN"]
BASE_URL = os.environ["BASE_WEBHOOK_URL"]
WEBHOOK_PATH = "/webhook"
SECRET_TOKEN = os.environ["WEBHOOK_SECRET"]

dp = Dispatcher()

@dp.startup()
async def on_startup(bot: Bot):
    await bot.set_webhook(
        f"{BASE_URL}{WEBHOOK_PATH}",
        secret_token=SECRET_TOKEN,
        allowed_updates=dp.resolve_used_update_types(),
    )

def main():
    bot = Bot(BOT_TOKEN, default=DefaultBotProperties(parse_mode=ParseMode.HTML))
    app = web.Application()
    SimpleRequestHandler(
        dispatcher=dp,
        bot=bot,
        secret_token=SECRET_TOKEN,
    ).register(app, path=WEBHOOK_PATH)
    setup_application(app, dp, bot=bot)
    web.run_app(app, host="0.0.0.0", port=8080)

if __name__ == "__main__":
    main()
```

For multi-bot SaaS platforms hosting many tokens in one process, swap `SimpleRequestHandler` for `TokenBasedRequestHandler(dispatcher=dp, bot_settings=...)`.

## 4. Top Practitioner Traps

1. **Forgetting `resolve_used_update_types()`**: `chat_member` and `message_reaction` will silently never arrive unless included in `allowed_updates`.
2. **Accessing `bot.me().last_name` on v3.34+**: `BotFullInfo` has no `last_name`; use `.full_name` or `.first_name`.
3. **Not guarding `callback.message`**: Inline callbacks can have `callback.message is None` and `callback.inline_message_id` set instead.
4. **Blocking I/O inside handlers**: Never use `requests` or sync `sqlite3` directly inside async handlers; use `aiohttp`, `aiosqlite`, `asyncpg`, or `sqlalchemy.ext.asyncio`.
5. **MemoryStorage in multi-worker deploys**: Always use `RedisStorage` + `RedisEventIsolation` when running multiple replicas or needing restart persistence.
