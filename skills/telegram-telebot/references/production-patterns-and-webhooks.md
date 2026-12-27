# pyTelegramBotAPI (telebot): Production Patterns, Webhooks, and Traps

## 1. Forced Subscription + Join Request + Cleanup on Approval/Leave

```python
from telebot import types, util
from telebot.apihelper import ApiTelegramException

CHANNEL_ID = -1001234567890
PENDING_REQUESTS: set[int] = set()  # Replace with SQLite/Redis in production

@bot.chat_join_request_handler()
def on_join_request(req: types.ChatJoinRequest):
    if req.chat.id == CHANNEL_ID:
        PENDING_REQUESTS.add(req.from_user.id)

@bot.chat_member_handler()
def on_chat_member(update: types.ChatMemberUpdated):
    if update.chat.id == CHANNEL_ID:
        # Remove from pending requests once approved, left, or kicked
        PENDING_REQUESTS.discard(update.new_chat_member.user.id)

def is_subscribed(user_id: int) -> bool:
    try:
        member = bot.get_chat_member(CHANNEL_ID, user_id)
        if member.status in {"creator", "administrator", "member"}:
            PENDING_REQUESTS.discard(user_id)
            return True
        if member.status == "restricted" and getattr(member, "is_member", False):
            PENDING_REQUESTS.discard(user_id)
            return True
        if member.status == "kicked":
            PENDING_REQUESTS.discard(user_id)
            return False
    except ApiTelegramException:
        pass
    return user_id in PENDING_REQUESTS

# Remember: pass allowed_updates=util.update_types to infinity_polling()!
```

## 2. Flood-Safe Broadcast (AsyncTeleBot)

```python
import asyncio
from telebot.apihelper import ApiTelegramException

async def broadcast(bot, user_ids: list[int], from_chat_id: int, message_id: int):
    sent = failed = 0
    for uid in user_ids:
        try:
            await bot.copy_message(uid, from_chat_id, message_id)
            sent += 1
            await asyncio.sleep(0.04)  # ~25 msg/sec ceiling
        except ApiTelegramException as e:
            if e.error_code == 429:
                wait = e.result_json.get("parameters", {}).get("retry_after", 5)
                await asyncio.sleep(wait + 1)
                await bot.copy_message(uid, from_chat_id, message_id)
                sent += 1
            else:
                failed += 1
    return sent, failed
```

For very large broadcasts (>100k users), Bot API supports `allow_paid_broadcast=True` (up to 1000 msg/s at 0.1 Telegram Stars per message).

## 3. Custom FastAPI Webhook Integration (AsyncTeleBot)

```python
import os
from contextlib import asynccontextmanager
from fastapi import FastAPI, Header, HTTPException, Request
from telebot.async_telebot import AsyncTeleBot
from telebot import types, util

BOT_TOKEN = os.environ["BOT_TOKEN"]
WEBHOOK_URL = os.environ["WEBHOOK_URL"]
SECRET_TOKEN = os.environ["WEBHOOK_SECRET"]

bot = AsyncTeleBot(BOT_TOKEN, parse_mode="HTML")

@asynccontextmanager
async def lifespan(app: FastAPI):
    await bot.set_webhook(
        url=WEBHOOK_URL,
        secret_token=SECRET_TOKEN,
        allowed_updates=util.update_types,
        drop_pending_updates=True,
    )
    yield
    await bot.close_session()

app = FastAPI(lifespan=lifespan)

@app.post("/webhook")
async def telegram_webhook(
    request: Request,
    x_telegram_bot_api_secret_token: str | None = Header(default=None),
):
    if x_telegram_bot_api_secret_token != SECRET_TOKEN:
        raise HTTPException(status_code=403, detail="Invalid secret token")
    update = types.Update.de_json(await request.json())
    await bot.process_new_updates([update])
    return {"ok": True}
```

## 4. Top Practitioner Traps

1. **Forgetting `use_class_middlewares=True`**: `StateMiddleware` and `BaseMiddleware` silently do nothing unless this flag is set on `TeleBot` / `AsyncTeleBot`.
2. **Relying on `register_next_step_handler` in production**: Loses all pending user steps on restart unless `FileHandlerBackend` is explicitly configured; migrate to `StatesGroup` + `StateRedisStorage`.
3. **Shared mutable state with `threaded=True`**: Default sync `TeleBot` dispatches updates across worker threads. Guard shared in-memory state with `threading.Lock` or use a proper database.
4. **Missing `allowed_updates=util.update_types`**: `chat_member` and `message_reaction` updates are never delivered unless explicitly requested.
5. **Unawaited calls in `AsyncTeleBot`**: Every API call returns a coroutine; forgetting `await` silently drops the request.
