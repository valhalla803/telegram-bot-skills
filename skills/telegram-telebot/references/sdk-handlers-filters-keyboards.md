# pyTelegramBotAPI (telebot): SDK, Handlers, Filters, Keyboards, and Bot API 10.5

## 1. `TeleBot` Constructor Reference

```python
from telebot import TeleBot
from telebot.storage import StateRedisStorage

bot = TeleBot(
    token=BOT_TOKEN,
    parse_mode="HTML",              # "HTML", "Markdown", or "MarkdownV2"
    threaded=True,                  # Worker thread pool (sync TeleBot only)
    num_threads=4,                  # Default is 2
    skip_pending=False,
    state_storage=StateRedisStorage(host="localhost", port=6379, db=0),
    use_class_middlewares=True,     # REQUIRED for BaseMiddleware & StateMiddleware
    disable_web_page_preview=None,
    disable_notification=None,
    protect_content=None,
    allow_sending_without_reply=True,
    colorful_logs=False,
    validate_token=True,
)
```

For fine-grained reply and link preview behavior, pass `telebot.types.ReplyParameters` and `telebot.types.LinkPreviewOptions` to send methods.

## 2. Complete Handler Decorators (Bot API 10.5)

Handlers execute in **registration order**; the **first** matching handler handles the update.

- Core messages: `@bot.message_handler(...)`, `@bot.edited_message_handler(...)`, `@bot.channel_post_handler(...)`, `@bot.edited_channel_post_handler(...)`
- Callbacks & inline: `@bot.callback_query_handler(func=...)`, `@bot.inline_handler(func=...)`, `@bot.chosen_inline_handler(func=...)`
- Membership & joins: `@bot.my_chat_member_handler(...)`, `@bot.chat_member_handler(...)`, `@bot.chat_join_request_handler(...)`
- Payments: `@bot.pre_checkout_query_handler(func=...)`, `@bot.shipping_query_handler(func=...)`, `@bot.purchased_paid_media_handler(...)`
- Polls, reactions & boosts: `@bot.poll_handler(...)`, `@bot.poll_answer_handler(...)`, `@bot.message_reaction_handler(...)`, `@bot.message_reaction_count_handler(...)`, `@bot.chat_boost_handler(...)`, `@bot.removed_chat_boost_handler(...)`
- Business & Bot API 10.x: `@bot.business_connection_handler(...)`, `@bot.business_message_handler(...)`, `@bot.edited_business_message_handler(...)`, `@bot.deleted_business_messages_handler(...)`, `@bot.managed_bot_handler(...)`, `@bot.guest_message_handler(...)`, `@bot.subscription_handler(...)`, `@bot.stopped_message_generation_handler(...)`, `@bot.widget_query_handler(...)`, `@bot.shared_widget_query_handler(...)`

Programmatic registration equivalents exist as `bot.register_message_handler(callback, ...)` etc.

## 3. Built-in & Custom Filters

Import from `telebot.custom_filters` (sync) or `telebot.asyncio_filters` (async):

- Built-in filter classes: `StateFilter`, `IsDigitFilter`, `TextFilter`, `TextMatchFilter`, `TextContainsFilter`, `TextStartsFilter`, `ChatFilter`, `ForwardFilter`, `IsReplyFilter`, `LanguageFilter`, `IsAdminFilter`.
- Always register filters before polling:

```python
from telebot import custom_filters

bot.add_custom_filter(custom_filters.StateFilter(bot))
bot.add_custom_filter(custom_filters.IsDigitFilter())
bot.add_custom_filter(custom_filters.TextMatchFilter())
```

### Writing a Custom Filter (`SimpleCustomFilter` vs `AdvancedCustomFilter`)

```python
from telebot.custom_filters import SimpleCustomFilter

class IsOwnerFilter(SimpleCustomFilter):
    key = "is_owner"

    def __init__(self, owner_ids: set[int]):
        self.owner_ids = owner_ids

    def check(self, message):
        return bool(message.from_user and message.from_user.id in self.owner_ids)

bot.add_custom_filter(IsOwnerFilter({8079813777}))

@bot.message_handler(commands=["admin"], is_owner=True)
def admin_panel(message):
    bot.reply_to(message, "Admin panel")
```

## 4. Keyboards, `quick_markup`, `CallbackData`, and Bot API 9.4-10.5 UI

### Styled Inline Buttons (Bot API 9.4+)
`InlineKeyboardButton` supports `style` (`"primary"`, `"success"`, `"danger"`), `copy_text=types.CopyTextButton(text=...)`, `icon_custom_emoji_id`, and `disabled`:

```python
from telebot import types

kb = types.InlineKeyboardMarkup(row_width=2)
kb.add(
    types.InlineKeyboardButton("Approve", callback_data="ok", style="success"),
    types.InlineKeyboardButton("Delete", callback_data="del", style="danger"),
    types.InlineKeyboardButton(
        "Copy Link",
        copy_text=types.CopyTextButton(text="https://t.me/mybot?start=abc"),
        style="primary",
    ),
)
```

### `quick_markup` Helper
Note: `quick_markup` is a **function** in `telebot.util` (not a class):

```python
from telebot.util import quick_markup

kb = quick_markup({
    "Open": {"url": "https://example.com"},
    "Refresh": {"callback_data": "refresh"},
}, row_width=2)
```

### Structured `CallbackData` Factory

```python
from telebot.callback_data import CallbackData, CallbackDataFilter
from telebot.custom_filters import AdvancedCustomFilter

item_cb = CallbackData("action", "item_id", prefix="item")

class ItemCallbackFilter(AdvancedCustomFilter):
    key = "item_config"
    def check(self, call, config: CallbackDataFilter):
        return config.check(query=call)

bot.add_custom_filter(ItemCallbackFilter())

# Building a button:
btn = types.InlineKeyboardButton("Buy #42", callback_data=item_cb.new(action="buy", item_id=42))

# Handling:
@bot.callback_query_handler(func=None, item_config=item_cb.filter(action="buy"))
def on_buy(call):
    data = item_cb.parse(call.data)
    bot.answer_callback_query(call.id, f"Bought item {data['item_id']}")
```

### Bot API 10.1-10.5 Rich Messages (`send_rich_message` & `send_rich_message_draft`)
`pyTelegramBotAPI` 4.38+ includes full support for `bot.send_rich_message(chat_id, rich_message=types.InputRichMessage(...))` and streaming `bot.send_rich_message_draft(...)` plus `types.RichBlockThinking`. Edit rich messages via `bot.edit_message_text(..., rich_message=...)`.
