# aiogram v3 (v3.34+): Complete API Catalog, Advanced Bot API 9.x-10.5, i18n & Testing

Comprehensive categorized `Bot` method catalog and runnable examples for advanced Bot API 10.5 features, i18n localization, and `pytest-asyncio` testing.

## 1. Complete Categorized `Bot` Method Catalog

| Category | Core `Bot` Methods (all `await bot.<method>(...)`) |
| --- | --- |
| **Messages & Rich UI** | `send_message`, `send_rich_message`, `send_message_draft`, `send_rich_message_draft`, `forward_message`, `forward_messages`, `copy_message`, `copy_messages`, `edit_message_text`, `edit_message_caption`, `edit_message_media`, `edit_message_reply_markup`, `delete_message`, `delete_messages` |
| **Media & Paid Media** | `send_photo`, `send_video`, `send_animation`, `send_audio`, `send_voice`, `send_video_note`, `send_document`, `send_sticker`, `send_media_group`, `send_paid_media`, `send_location`, `send_venue`, `send_contact`, `send_chat_action`, `get_file`, `download`, `download_file` |
| **Chat & Moderation** | `get_chat`, `get_chat_administrators`, `get_chat_member`, `get_chat_member_count`, `ban_chat_member`, `unban_chat_member`, `restrict_chat_member`, `promote_chat_member`, `set_chat_administrator_custom_title`, `ban_chat_sender_chat`, `unban_chat_sender_chat`, `set_chat_permissions`, `pin_chat_message`, `unpin_chat_message`, `unpin_all_chat_messages`, `leave_chat`, `set_chat_title`, `set_chat_description`, `set_chat_photo`, `delete_chat_photo` |
| **Invite Links & Join Requests** | `export_chat_invite_link`, `create_chat_invite_link`, `edit_chat_invite_link`, `revoke_chat_invite_link`, `create_chat_subscription_invite_link`, `edit_chat_subscription_invite_link`, `approve_chat_join_request`, `decline_chat_join_request` |
| **Forum Topics** | `get_forum_topic_icon_stickers`, `create_forum_topic`, `edit_forum_topic`, `close_forum_topic`, `reopen_forum_topic`, `delete_forum_topic`, `unpin_all_forum_topic_messages`, `edit_general_forum_topic`, `close_general_forum_topic`, `reopen_general_forum_topic`, `hide_general_forum_topic`, `unhide_general_forum_topic` |
| **Inline Mode** | `answer_inline_query`, `answer_web_app_query`, `save_prepared_inline_message` |
| **Callbacks, Polls & Checklists** | `answer_callback_query`, `send_poll`, `stop_poll`, `send_dice`, `send_checklist`, `edit_message_checklist` |
| **Reactions & Boosts** | `set_message_reaction`, `get_user_chat_boosts` |
| **Telegram Business** | `get_business_connection`, `read_business_message`, `delete_business_messages`, `set_business_account_name`, `set_business_account_username`, `set_business_account_bio`, `set_business_account_profile_photo`, `get_business_account_star_balance`, `transfer_business_account_stars`, `get_business_account_gifts` |
| **Payments, Stars & Gifts** | `send_invoice`, `create_invoice_link`, `answer_shipping_query`, `answer_pre_checkout_query`, `get_star_transactions`, `refund_star_payment`, `edit_user_star_subscription`, `get_available_gifts`, `send_gift`, `gift_premium_subscription` |
| **Bot Config & Commands** | `get_me` / `me` (returns `BotFullInfo` in v3.34+), `set_my_commands`, `get_my_commands`, `delete_my_commands`, `set_my_name`, `set_my_description`, `set_my_short_description`, `set_chat_menu_button`, `set_my_default_administrator_rights`, `set_my_settings` (Bot API 10.5) |
| **Stickers & Games** | `get_sticker_set`, `upload_sticker_file`, `create_new_sticker_set`, `add_sticker_to_set`, `delete_sticker_from_set`, `send_game`, `set_game_score`, `get_game_high_scores` |

## 2. Inline Mode & Chosen Inline Results

```python
from aiogram import Router, F
from aiogram.types import (
    InlineQuery, ChosenInlineResult,
    InlineQueryResultArticle, InputTextMessageContent,
)

router = Router(name="inline")

@router.inline_query()
async def on_inline(query: InlineQuery):
    text = query.query.strip() or "Hello"
    results = [
        InlineQueryResultArticle(
            id="card-1",
            title=f"Share: {text}",
            description="Send formatted card",
            input_message_content=InputTextMessageContent(
                message_text=f"<b>Card:</b> {text}",
            ),
        )
    ]
    await query.answer(results, cache_time=10, is_personal=True)

@router.chosen_inline_result()
async def on_chosen(chosen: ChosenInlineResult):
    print(f"Chosen {chosen.result_id} by {chosen.from_user.id}")
```

## 3. Telegram Business Connections & Messages

```python
from aiogram.types import BusinessConnection, Message

@router.business_connection()
async def on_business_conn(conn: BusinessConnection):
    print(f"Business {conn.id} enabled={conn.is_enabled}")

@router.business_message(F.text)
async def on_business_msg(message: Message):
    # message.answer() automatically forwards business_connection_id in aiogram v3!
    await message.answer("We received your message and will get back to you shortly.")
```

## 4. Forum Topics & Chat Moderation

```python
from aiogram.types import ChatPermissions

# Create and post into a topic
topic = await bot.create_forum_topic(chat_id=SUPERGROUP_ID, name="Order #42")
await bot.send_message(
    chat_id=SUPERGROUP_ID,
    message_thread_id=topic.message_thread_id,
    text="Order discussion started.",
)

# Restrict a user in a group
await bot.restrict_chat_member(
    chat_id=GROUP_ID,
    user_id=USER_ID,
    permissions=ChatPermissions(can_send_messages=False),
)
```

## 5. Paid Media, Gifts, Star Transactions & Refunds

```python
from aiogram.types import InputPaidMediaPhoto

await bot.send_paid_media(
    chat_id=chat_id,
    star_count=50,
    media=[InputPaidMediaPhoto(media="AgACAgIAAxk...")],
    caption="Unlock full pack (50 Stars)",
)

gifts = await bot.get_available_gifts()
if gifts.gifts:
    await bot.send_gift(user_id=target_user_id, gift_id=gifts.gifts[0].id, text="Gift!")

txs = await bot.get_star_transactions(offset=0, limit=20)
await bot.refund_star_payment(user_id=user_id, telegram_payment_charge_id=charge_id)
```

## 6. Reactions & Chat Boosts

Pass `allowed_updates=dp.resolve_used_update_types()` so `message_reaction` and `chat_boost` are automatically subscribed:

```python
from aiogram.types import MessageReactionUpdated, ChatBoostUpdated, ReactionTypeEmoji

await message.react([ReactionTypeEmoji(emoji="🔥")])

@router.message_reaction()
async def on_reaction(event: MessageReactionUpdated):
    print(f"Reaction in {event.chat.id}: {event.new_reaction}")

@router.chat_boost()
async def on_boost(event: ChatBoostUpdated):
    print(f"Boost in {event.chat.id} from {event.boost.source}")
```

## 7. Localization (`aiogram.utils.i18n`) & Testing (`pytest-asyncio`)

### i18n Setup (`pip install "aiogram[i18n]"`)

```python
from aiogram.utils.i18n import I18n, SimpleI18nMiddleware, gettext as _

i18n = I18n(path="locales", default_locale="en", domain="messages")
dp.update.outer_middleware(SimpleI18nMiddleware(i18n=i18n))

@router.message(CommandStart())
async def cmd_start(message: Message):
    await message.answer(_("Welcome, {name}!").format(name=message.from_user.first_name))
```

### Testing Handlers Without Hitting Live Telegram API

Use a custom `BaseSession` subclass (or `aioresponses`) with `pytest-asyncio`:

```python
import pytest
from aiogram import Bot, Dispatcher
from aiogram.types import Update

@pytest.mark.asyncio
async def test_start_command(mocked_bot: Bot, dp: Dispatcher):
    update = Update.model_validate({
        "update_id": 1,
        "message": {
            "message_id": 10,
            "date": 1700000000,
            "chat": {"id": 123, "type": "private"},
            "from": {"id": 123, "is_bot": False, "first_name": "Ali"},
            "text": "/start",
        },
    })
    await dp.feed_update(mocked_bot, update)
```
