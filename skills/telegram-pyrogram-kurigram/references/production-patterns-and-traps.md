# Pyrogram & Kurigram: Production Patterns and Practitioner Traps

## 1. Forced Subscription + Join Request + Cleanup on Approval/Leave

```python
from pyrogram import Client, filters, enums
from pyrogram.errors import UserNotParticipant

CHANNEL_ID = -1001234567890
PENDING_REQUESTS: set[int] = set()  # Replace with SQLite/Redis in production

@Client.on_chat_join_request(filters.chat(CHANNEL_ID))
async def track_request(client, req):
    PENDING_REQUESTS.add(req.from_user.id)

@Client.on_chat_member_updated(filters.chat(CHANNEL_ID))
async def cleanup_request(client, update):
    user = update.new_chat_member.user if update.new_chat_member else None
    if user:
        PENDING_REQUESTS.discard(user.id)

async def is_subscribed(client: Client, user_id: int) -> bool:
    try:
        member = await client.get_chat_member(CHANNEL_ID, user_id)
        if member.status in {
            enums.ChatMemberStatus.OWNER,
            enums.ChatMemberStatus.ADMINISTRATOR,
            enums.ChatMemberStatus.MEMBER,
        }:
            PENDING_REQUESTS.discard(user_id)
            return True
        if member.status == enums.ChatMemberStatus.BANNED:
            PENDING_REQUESTS.discard(user_id)
            return False
    except UserNotParticipant:
        pass
    return user_id in PENDING_REQUESTS
```

## 2. Flood-Safe Broadcast

```python
import asyncio
from pyrogram.errors import FloodWait, UserIsBlocked, PeerIdInvalid, RPCError

async def broadcast(client, user_ids: list[int], from_chat_id: int, message_id: int):
    sent = failed = 0
    for uid in user_ids:
        try:
            await client.copy_message(uid, from_chat_id, message_id)
            sent += 1
            await asyncio.sleep(0.05)
        except FloodWait as e:
            await asyncio.sleep(e.value + 1)
            await client.copy_message(uid, from_chat_id, message_id)
            sent += 1
        except (UserIsBlocked, PeerIdInvalid, RPCError):
            failed += 1
    return sent, failed
```

## 3. Top Practitioner Traps

1. **Namespace collision (`pyrogram` vs `kurigram`)**: Always run `pip uninstall -y pyrogram pyrofork` before `pip install -U "kurigram[fast]"`.
2. **`PeerIdInvalid`**: A fresh or `in_memory=True` session cannot resolve numeric IDs it has never seen. Populate cache via `get_dialogs()` or `get_chat(username)`.
3. **`sqlite3.OperationalError: database is locked`**: Never share one `.session` file across two processes or two `Client` instances. Use `compose()` in one process or distinct `session_string`s.
4. **High `sleep_threshold` freezing interactive bots**: Setting `sleep_threshold=300` silently stalls workers for up to 5 minutes on `FloodWait`. Keep it `10-30`s and catch `FloodWait` explicitly for long waits.
5. **Userbot account safety**: Never run aggressive cold DMs, rapid channel joins, or tight scraping loops on personal accounts; strictly respect `FloodWait`.
