# Pyrogram & Kurigram (v2.2.28, Layer 233): Complete Client API Catalog & Advanced MTProto Features

Comprehensive categorized `Client` method catalog and runnable examples for history/member iteration, group/channel moderation, forum topics, inline mode, reactions, stories, folders, paid media/gifts, and proxies.

## 1. Complete Categorized `Client` Method Catalog

| Category | Core `Client` Methods (all `await app.<method>(...)` or `async for ...`) |
| --- | --- |
| **Messages & Rich UI** | `send_message`, `send_rich_message` (Kurigram), `edit_message_text`, `edit_message_caption`, `edit_message_media`, `edit_message_reply_markup`, `forward_messages`, `copy_message`, `copy_media_group`, `delete_messages`, `get_messages`, `get_media_group`, `read_chat_history`, `send_chat_action` |
| **Media & Files** | `send_photo`, `send_video`, `send_animation`, `send_audio`, `send_voice`, `send_video_note`, `send_document`, `send_sticker`, `send_media_group`, `send_cached_media`, `send_paid_media`, `send_location`, `send_venue`, `send_contact`, `download_media`, `stream_media` |
| **Iteration & Search (Userbot / Admin)** | `get_chat_history`, `get_chat_history_count`, `search_messages`, `search_global`, `get_dialogs`, `get_dialogs_count`, `get_chat_members`, `get_chat_members_count`, `get_chat_event_log` |
| **Chat & Moderation** | `get_chat`, `get_chat_member`, `join_chat`, `leave_chat`, `ban_chat_member`, `unban_chat_member`, `restrict_chat_member`, `promote_chat_member`, `set_administrator_title`, `set_chat_permissions`, `pin_chat_message`, `unpin_chat_message`, `unpin_all_chat_messages`, `set_chat_title`, `set_chat_description`, `set_chat_photo`, `delete_chat_photo`, `set_slow_mode`, `set_chat_protected_content`, `create_group`, `create_supergroup`, `create_channel`, `delete_channel`, `delete_supergroup` |
| **Invite Links & Join Requests** | `export_chat_invite_link`, `create_chat_invite_link`, `edit_chat_invite_link`, `revoke_chat_invite_link`, `get_chat_invite_link`, `get_chat_admin_invite_links`, `get_chat_join_requests`, `approve_chat_join_request`, `approve_all_chat_join_requests`, `decline_chat_join_request`, `decline_all_chat_join_requests` |
| **Forum Topics** | `create_forum_topic`, `edit_forum_topic`, `close_forum_topic`, `reopen_forum_topic`, `delete_forum_topic`, `get_forum_topics`, `get_forum_topics_by_id` |
| **Inline Mode & Callbacks** | `answer_inline_query`, `answer_callback_query`, `answer_web_app_query`, `get_inline_bot_results`, `send_inline_bot_result` |
| **Polls, Reactions & Boosts** | `send_poll`, `stop_poll`, `vote_poll`, `send_dice`, `send_reaction`, `get_chat_boosts` |
| **Stories & Folders (Userbot)** | `send_story`, `edit_story`, `delete_stories`, `get_stories`, `get_all_stories`, `get_folders`, `update_folder`, `delete_folder` |
| **Stars, Gifts & Business** | `send_invoice`, `create_invoice_link`, `answer_pre_checkout_query`, `get_available_gifts`, `send_gift`, `get_star_transactions`, `refund_star_payment`, `get_business_connection` |
| **Users & Contacts** | `get_me`, `get_users`, `block_user`, `unblock_user`, `get_contacts`, `add_contact`, `delete_contacts`, `update_profile`, `set_profile_photo`, `set_username` |
| **Bot Config** | `set_bot_commands`, `get_bot_commands`, `delete_bot_commands`, `set_chat_menu_button`, `set_bot_default_privileges` |

## 2. History, Dialogs & Member Iteration

```python
from pyrogram import enums

# Iterate last 200 messages in a chat (userbot)
async for msg in app.get_chat_history(chat_id, limit=200):
    if msg.text:
        print(msg.id, msg.text[:60])

# Search messages by query and filter
async for msg in app.search_messages(chat_id, query="invoice", filter=enums.MessagesFilter.DOCUMENT):
    print(msg.document.file_name)

# Iterate all admins in a group/channel (works for bots & userbots)
async for member in app.get_chat_members(chat_id, filter=enums.ChatMembersFilter.ADMINISTRATORS):
    print(member.user.id, member.status)

# Warm peer cache on startup (userbot)
async for dialog in app.get_dialogs():
    pass
```

## 3. Group & Channel Moderation (`ChatPermissions` & `ChatPrivileges`)

```python
from datetime import datetime, timedelta
from pyrogram import types

# Mute a user for 1 hour
await app.restrict_chat_member(
    chat_id=GROUP_ID,
    user_id=USER_ID,
    permissions=types.ChatPermissions(can_send_messages=False),
    until_date=datetime.now() + timedelta(hours=1),
)

# Promote an admin with fine-grained privileges
await app.promote_chat_member(
    chat_id=CHANNEL_ID,
    user_id=ADMIN_ID,
    privileges=types.ChatPrivileges(
        can_manage_chat=True,
        can_delete_messages=True,
        can_invite_users=True,
        can_post_messages=True,
    ),
)

# Approve all pending join requests at once (Kurigram/Pyrogram MTProto advantage)
await app.approve_all_chat_join_requests(chat_id=CHANNEL_ID)
```

## 4. Forum Topics & Inline Mode

```python
from pyrogram import Client, types

# Forum topic creation & messaging
topic = await app.create_forum_topic(chat_id=SUPERGROUP_ID, title="Announcements")
await app.send_message(chat_id=SUPERGROUP_ID, message_thread_id=topic.id, text="Topic ready.")

# Inline query handler
@Client.on_inline_query()
async def on_inline(client: Client, query: types.InlineQuery):
    text = query.query.strip() or "Kurigram"
    await query.answer(
        results=[
            types.InlineQueryResultArticle(
                title=f"Send: {text}",
                input_message_content=types.InputTextMessageContent(f"<b>{text}</b>"),
                description="Tap to send",
            )
        ],
        cache_time=10,
        is_personal=True,
    )
```

## 5. Reactions, Stories, Paid Media & Gifts

```python
# Send reaction
await app.send_reaction(chat_id=chat_id, message_id=msg_id, emoji="🔥")

# Post a story (userbot / channel with boosts)
await app.send_story(chat_id="me", media="story.mp4", caption="Live update")

# Send paid media (Stars)
await app.send_paid_media(
    chat_id=chat_id,
    star_count=25,
    media=[types.InputMediaPhoto("photo.jpg")],
    caption="25 Stars pack",
)

# Send a Telegram Gift
gifts = await app.get_available_gifts()
if gifts:
    await app.send_gift(chat_id=user_id, gift_id=gifts[0].id, text="Thanks!")
```

## 6. Proxy & Multi-Account Configuration

```python
app = Client(
    "my_bot",
    api_id=API_ID,
    api_hash=API_HASH,
    bot_token=BOT_TOKEN,
    proxy=dict(
        scheme="socks5",      # "socks4", "socks5", or "http"
        hostname="127.0.0.1",
        port=1080,
        username="user",      # optional
        password="pass",      # optional
    ),
)
```

- For **voice/video calls** in userbots, Kurigram handles MTProto signaling while external media libraries (such as `py-tgcalls`) handle WebRTC/audio streaming.
