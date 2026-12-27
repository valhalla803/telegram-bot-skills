# pyTelegramBotAPI (telebot v4.38+): Complete API Catalog & Advanced Bot API 9.x-10.5 Features

Comprehensive categorized method reference and runnable examples for Bot API 10.5 features not expanded in the core files. All methods work on both sync `TeleBot` and async `AsyncTeleBot` (with `await` on `AsyncTeleBot`).

## 1. Complete Categorized `TeleBot` / `AsyncTeleBot` Method Catalog

| Category | Core Methods |
| --- | --- |
| **Messages & Rich UI** | `send_message`, `reply_to`, `send_rich_message`, `send_message_draft`, `send_rich_message_draft`, `forward_message`, `forward_messages`, `copy_message`, `copy_messages`, `edit_message_text`, `edit_message_caption`, `edit_message_media`, `edit_message_reply_markup`, `delete_message`, `delete_messages` |
| **Media & Paid Media** | `send_photo`, `send_video`, `send_animation`, `send_audio`, `send_voice`, `send_video_note`, `send_document`, `send_sticker`, `send_media_group`, `send_paid_media`, `send_location`, `send_venue`, `send_contact`, `send_chat_action`, `get_file`, `download_file` |
| **Chat & Moderation** | `get_chat`, `get_chat_administrators`, `get_chat_member`, `get_chat_member_count`, `ban_chat_member`, `unban_chat_member`, `restrict_chat_member`, `promote_chat_member`, `set_chat_administrator_custom_title`, `ban_chat_sender_chat`, `unban_chat_sender_chat`, `set_chat_permissions`, `pin_chat_message`, `unpin_chat_message`, `unpin_all_chat_messages`, `leave_chat`, `set_chat_title`, `set_chat_description`, `set_chat_photo`, `delete_chat_photo` |
| **Invite Links & Join Requests** | `export_chat_invite_link`, `create_chat_invite_link`, `edit_chat_invite_link`, `revoke_chat_invite_link`, `create_chat_subscription_invite_link`, `edit_chat_subscription_invite_link`, `approve_chat_join_request`, `decline_chat_join_request` |
| **Forum Topics** | `get_forum_topic_icon_stickers`, `create_forum_topic`, `edit_forum_topic`, `close_forum_topic`, `reopen_forum_topic`, `delete_forum_topic`, `unpin_all_forum_topic_messages`, `edit_general_forum_topic`, `close_general_forum_topic`, `reopen_general_forum_topic`, `hide_general_forum_topic`, `unhide_general_forum_topic` |
| **Inline Mode** | `answer_inline_query`, `answer_web_app_query`, `save_prepared_inline_message` |
| **Callbacks, Polls & Dice** | `answer_callback_query`, `send_poll`, `stop_poll`, `send_dice`, `send_checklist`, `edit_message_checklist` |
| **Reactions & Boosts** | `set_message_reaction`, `get_user_chat_boosts` |
| **Telegram Business** | `get_business_connection`, `read_business_message`, `delete_business_messages`, `set_business_account_name`, `set_business_account_username`, `set_business_account_bio`, `set_business_account_profile_photo`, `get_business_account_star_balance`, `transfer_business_account_stars`, `get_business_account_gifts` |
| **Payments, Stars & Gifts** | `send_invoice`, `create_invoice_link`, `answer_shipping_query`, `answer_pre_checkout_query`, `get_star_transactions`, `refund_star_payment`, `edit_user_star_subscription`, `get_available_gifts`, `send_gift`, `gift_premium_subscription` |
| **Bot Config & Commands** | `get_me`, `set_my_commands`, `get_my_commands`, `delete_my_commands`, `set_my_name`, `set_my_description`, `set_my_short_description`, `set_chat_menu_button`, `set_my_default_administrator_rights`, `set_my_settings` (Bot API 10.5) |
| **Stickers & Games** | `get_sticker_set`, `upload_sticker_file`, `create_new_sticker_set`, `add_sticker_to_set`, `delete_sticker_from_set`, `send_game`, `set_game_score`, `get_game_high_scores` |

## 2. Inline Mode & Chosen Inline Results

Enable inline mode in `@BotFather` (`/setinline` and `/setinlinefeedback`) or via `bot.set_my_settings(...)`:

```python
from telebot import types

@bot.inline_handler(func=lambda q: True)
async def on_inline(query: types.InlineQuery):
    q = (query.query or "").strip()
    results = [
        types.InlineQueryResultArticle(
            id="1",
            title=f"Send: {q or 'Hello'}",
            description="Tap to send formatted card",
            input_message_content=types.InputTextMessageContent(
                message_text=f"<b>Result:</b> {q or 'Hello'}",
                parse_mode="HTML",
            ),
            reply_markup=types.InlineKeyboardMarkup([[
                types.InlineKeyboardButton("Open Bot", url="https://t.me/mybot", style="primary")
            ]]),
        )
    ]
    await bot.answer_inline_query(query.id, results, cache_time=10, is_personal=True)

@bot.chosen_inline_handler(func=lambda res: True)
async def on_chosen(chosen: types.ChosenInlineResult):
    print(f"User {chosen.from_user.id} chose result {chosen.result_id} (query={chosen.query})")
```

## 3. Telegram Business Connections & Messages

Bots connected to a Telegram Business account receive `business_connection` and `business_message` updates. Always pass `business_connection_id=message.business_connection_id` when replying on behalf of the business account:

```python
@bot.business_connection_handler()
async def on_business_conn(conn: types.BusinessConnection):
    status = "connected" if conn.is_enabled else "disconnected"
    print(f"Business {conn.id} ({conn.user.id}) {status}")

@bot.business_message_handler(content_types=["text"])
async def on_business_msg(message: types.Message):
    # Skip messages sent by the business owner themselves if needed
    await bot.send_message(
        chat_id=message.chat.id,
        text="Thanks for reaching out! We will reply shortly.",
        business_connection_id=message.business_connection_id,
    )
```

## 4. Forum Topics (Supergroups with Topics Enabled)

```python
topic = await bot.create_forum_topic(chat_id=SUPERGROUP_ID, name="Support #104")
await bot.send_message(
    chat_id=SUPERGROUP_ID,
    message_thread_id=topic.message_thread_id,
    text="Ticket opened.",
)
# Close or reopen later:
await bot.close_forum_topic(chat_id=SUPERGROUP_ID, message_thread_id=topic.message_thread_id)
```

## 5. Paid Media, Gifts, Star Transactions & Refunds

```python
# Send Stars-gated paid media (up to 10 items)
await bot.send_paid_media(
    chat_id=chat_id,
    star_count=50,
    media=[types.InputPaidMediaPhoto(media="AgACAgIAAxk...")],
    caption="Exclusive pack (50 Stars)",
)

# List and send Telegram Gifts
gifts = await bot.get_available_gifts()
if gifts.gifts:
    await bot.send_gift(user_id=target_user_id, gift_id=gifts.gifts[0].id, text="Enjoy!")

# Inspect & refund Stars transactions
txs = await bot.get_star_transactions(offset=0, limit=20)
await bot.refund_star_payment(user_id=user_id, telegram_payment_charge_id=charge_id)
```

## 6. Reactions & Chat Boosts

Remember to include `"message_reaction"`, `"chat_boost"`, and `"removed_chat_boost"` in `allowed_updates`!

```python
# React to a message
await bot.set_message_reaction(
    chat_id=message.chat.id,
    message_id=message.message_id,
    reaction=[types.ReactionTypeEmoji(emoji="👍")],
)

@bot.message_reaction_handler()
async def on_reaction(update: types.MessageReactionUpdated):
    print(f"Chat {update.chat.id} msg {update.message_id}: {update.new_reaction}")

@bot.chat_boost_handler()
async def on_boost(update: types.ChatBoostUpdated):
    print(f"New boost in {update.chat.id} by {update.boost.source}")
```

## 7. Scoped Bot Commands & Bot Settings (Bot API 10.5)

```python
# Different command menus for regular users vs admins
await bot.set_my_commands(
    [types.BotCommand("start", "Start the bot"), types.BotCommand("help", "Help")],
    scope=types.BotCommandScopeDefault(),
)
await bot.set_my_commands(
    [types.BotCommand("start", "Start"), types.BotCommand("admin", "Admin panel")],
    scope=types.BotCommandScopeChat(chat_id=OWNER_ID),
)
```
