# aiogram v3: FSM, Middlewares, Media, Payments, and Exceptions

## 1. FSM (`StatesGroup` + `FSMContext` + `RedisStorage`)

```python
from aiogram import Router
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.fsm.storage.redis import RedisStorage, RedisEventIsolation
from aiogram.types import Message

class OrderForm(StatesGroup):
    product = State()
    quantity = State()

# In main.py:
storage = RedisStorage.from_url("redis://localhost:6379/0")
dp = Dispatcher(storage=storage, events_isolation=RedisEventIsolation.from_url("redis://localhost:6379/0"))

@router.message(Command("order"))
async def start_order(message: Message, state: FSMContext):
    await state.set_state(OrderForm.product)
    await message.answer("Enter product name:")

@router.message(OrderForm.product)
async def got_product(message: Message, state: FSMContext):
    await state.update_data(product=message.text)
    await state.set_state(OrderForm.quantity)
    await message.answer("Enter quantity:")

@router.message(OrderForm.quantity)
async def got_quantity(message: Message, state: FSMContext):
    data = await state.get_data()
    await state.clear()
    await message.answer(f"Order: {data['product']} x {message.text}")
```

## 2. Outer vs Inner `BaseMiddleware`

- **Outer middleware** (`router.message.outer_middleware(mw)`): runs **before** filters on every event. Ideal for ban checks, rate limiting, and DB session injection.
- **Inner middleware** (`router.message.middleware(mw)`): runs **after** filters match, right before the handler.

```python
from typing import Any, Awaitable, Callable
from aiogram import BaseMiddleware
from aiogram.types import TelegramObject

class BanMiddleware(BaseMiddleware):
    def __init__(self, banned_ids: set[int]):
        self.banned_ids = banned_ids

    async def __call__(
        self,
        handler: Callable[[TelegramObject, dict[str, Any]], Awaitable[Any]],
        event: TelegramObject,
        data: dict[str, Any],
    ) -> Any:
        user = data.get("event_from_user")
        if user and user.id in self.banned_ids:
            return None  # Drop update silently
        return await handler(event, data)
```

## 3. Media, Input Files, Albums, and Downloads

```python
from aiogram.types import FSInputFile, URLInputFile, BufferedInputFile
from aiogram.utils.media_group import MediaGroupBuilder

# Send local file, URL, or in-memory bytes
await message.answer_photo(FSInputFile("banner.png"), caption="Local")
await message.answer_document(BufferedInputFile(b"hello", filename="note.txt"))

# Send album
album = MediaGroupBuilder(caption="Product gallery")
album.add_photo(media=file_id_1)
album.add_photo(media=file_id_2)
await message.answer_media_group(media=album.build())

# Download file
await bot.download(message.photo[-1], destination="downloads/pic.jpg")
```

## 4. Telegram Stars (`XTR`) Payments

```python
from aiogram.types import LabeledPrice, PreCheckoutQuery

@router.message(Command("pay"))
async def pay_stars(message: Message):
    await message.answer_invoice(
        title="Pro Plan",
        description="Unlock pro tools",
        payload=f"pro:{message.from_user.id}",
        provider_token="",  # Empty string for Stars
        currency="XTR",
        prices=[LabeledPrice(label="Pro Plan", amount=50)],
    )

@router.pre_checkout_query()
async def on_pre_checkout(query: PreCheckoutQuery):
    # Must answer within 10 seconds
    await query.answer(ok=True)

@router.message(F.successful_payment)
async def on_paid(message: Message):
    charge_id = message.successful_payment.telegram_payment_charge_id
    await message.answer(f"Thank you! Charge ID: {charge_id}")
```

## 5. Exception Hierarchy & Global Error Handler

Key exceptions from `aiogram.exceptions`:
- `TelegramRetryAfter` (`.retry_after` seconds)
- `TelegramForbiddenError` (user blocked bot / bot kicked from chat)
- `TelegramBadRequest` (invalid params, message not modified)
- `TelegramMigrateToChat` (`.migrate_to_chat_id` when group upgrades to supergroup)
- `TelegramNetworkError`, `TelegramServerError`, `TelegramEntityTooLarge`

```python
from aiogram.types import ErrorEvent

@dp.error()
async def global_error_handler(event: ErrorEvent):
    print(f"Unhandled error: {event.exception!r} on update {event.update.update_id}")
```
