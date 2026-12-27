# aiogram v3: Observers, Filters, Keyboards, CallbackData, and Bot API 10.5

## 1. Router Observers & `allowed_updates`

Every Bot API 10.5 update type is an observer on `Router` / `Dispatcher`:
- `message`, `edited_message`, `channel_post`, `edited_channel_post`
- `callback_query`, `inline_query`, `chosen_inline_result`
- `my_chat_member`, `chat_member`, `chat_join_request`
- `pre_checkout_query`, `shipping_query`, `purchased_paid_media`
- `poll`, `poll_answer`, `message_reaction`, `message_reaction_count`, `chat_boost`, `removed_chat_boost`
- `business_connection`, `business_message`, `edited_business_message`, `deleted_business_messages`
- Bot API 10.x: `managed_bot`, `guest_message`, `subscription`, `stopped_message_generation`, `widget_query`, `shared_widget_query`
- Global errors: `error` (`@router.error()`)

Always subscribe strictly to registered observers:
```python
await dp.start_polling(bot, allowed_updates=dp.resolve_used_update_types())
```

## 2. Magic Filters (`F`) & Built-in Filters

```python
from aiogram import F, Router
from aiogram.filters import (
    BaseFilter,
    Command,
    CommandStart,
    CommandObject,
    StateFilter,
    ChatMemberUpdatedFilter,
    IS_MEMBER,
    IS_NOT_MEMBER,
    JOIN_TRANSITION,
    LEAVE_TRANSITION,
)

router = Router()

# Deep link: /start abc123
@router.message(CommandStart(deep_link=True))
async def start_deep_link(message: Message, command: CommandObject):
    key = command.args
    await message.answer(f"Deep link key: {key}")

# Magic Filter F
@router.message(F.photo & F.caption.contains("vip"))
async def vip_photo(message: Message):
    await message.reply("VIP photo received")

# Chat member transitions
@router.chat_member(ChatMemberUpdatedFilter(IS_NOT_MEMBER >> IS_MEMBER))
async def user_joined(event: ChatMemberUpdated):
    pass
```

### Custom `BaseFilter` with Dependency Injection

```python
class IsAdminFilter(BaseFilter):
    def __init__(self, admin_ids: set[int]):
        self.admin_ids = admin_ids

    async def __call__(self, event: Message) -> bool | dict:
        if event.from_user and event.from_user.id in self.admin_ids:
            return {"is_owner": event.from_user.id == 8079813777}
        return False
```

## 3. Typed `CallbackData` & `InlineKeyboardBuilder`

```python
from aiogram.filters.callback_data import CallbackData
from aiogram.utils.keyboard import InlineKeyboardBuilder
from aiogram.types import CopyTextButton

class ItemCB(CallbackData, prefix="item"):
    action: str
    item_id: int

def build_item_menu(item_id: int, share_url: str):
    kb = InlineKeyboardBuilder()
    kb.button(
        text="Buy",
        callback_data=ItemCB(action="buy", item_id=item_id).pack(),
        style="success",  # Bot API 9.4+: "primary" | "success" | "danger"
    )
    kb.button(
        text="Delete",
        callback_data=ItemCB(action="del", item_id=item_id).pack(),
        style="danger",
    )
    kb.button(
        text="Copy Link",
        copy_text=CopyTextButton(text=share_url),
        style="primary",
    )
    kb.adjust(2, 1)
    return kb.as_markup()

@router.callback_query(ItemCB.filter(F.action == "buy"))
async def handle_buy(callback: CallbackQuery, callback_data: ItemCB):
    await callback.answer(f"Buying #{callback_data.item_id}")
```

## 4. Bot API 10.1-10.5 Rich Messages & Streaming Drafts

`aiogram` v3.34+ exposes full Bot API 10.5 methods on `Bot`:
- `await bot.send_rich_message(chat_id=..., rich_message=InputRichMessage(...))`
- `await bot.edit_message_text(chat_id=..., message_id=..., rich_message=InputRichMessage(...))`
- `await bot.send_rich_message_draft(chat_id=..., draft_id=..., rich_message=...)` (streaming AI previews in private chats)
- `await bot.set_my_settings(...)` (Bot API 10.5)
