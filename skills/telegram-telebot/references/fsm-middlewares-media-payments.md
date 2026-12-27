# pyTelegramBotAPI (telebot): FSM, Middlewares, Media, Payments, and Errors

## 1. Class-Based FSM (`StatesGroup` + `StateContext` + `StateMiddleware`)

Preferred over `register_next_step_handler` for production bots because state persists across restarts with Redis or Pickle storage.

- Sync imports: `telebot.states` (`State`, `StatesGroup`), `telebot.storage` (`StateMemoryStorage`, `StateRedisStorage`, `StatePickleStorage`), `telebot.states.sync.middleware.StateMiddleware`, `telebot.states.sync.context.StateContext`.
- Async imports: `telebot.asyncio_storage`, `telebot.states.asyncio.middleware.StateMiddleware`, `telebot.states.asyncio.context.StateContext`.

```python
from telebot import TeleBot, custom_filters
from telebot.states import State, StatesGroup
from telebot.states.sync.middleware import StateMiddleware
from telebot.states.sync.context import StateContext
from telebot.storage import StateMemoryStorage

class Form(StatesGroup):
    name = State()
    age = State()

bot = TeleBot(
    TOKEN,
    state_storage=StateMemoryStorage(),
    use_class_middlewares=True,  # MANDATORY
)
bot.setup_middleware(StateMiddleware(bot))
bot.add_custom_filter(custom_filters.StateFilter(bot))
bot.add_custom_filter(custom_filters.IsDigitFilter())

@bot.message_handler(commands=["register"])
def start_form(message, state: StateContext):
    state.set(Form.name)
    bot.send_message(message.chat.id, "What is your name?")

@bot.message_handler(state=Form.name)
def get_name(message, state: StateContext):
    state.add_data(name=message.text)
    state.set(Form.age)
    bot.send_message(message.chat.id, "How old are you?")

@bot.message_handler(state=Form.age, is_digit=True)
def get_age(message, state: StateContext):
    with state.data() as data:
        name = data["name"]
    state.delete()
    bot.send_message(message.chat.id, f"Saved: {name}, age {message.text}")
```

## 2. Class Middlewares (`BaseMiddleware`)

Requires `use_class_middlewares=True`. Return `CancelUpdate()` from `pre_process` to halt handler execution (e.g., for banned users).

```python
from telebot.handler_backends import BaseMiddleware, CancelUpdate

class BanMiddleware(BaseMiddleware):
    def __init__(self, banned_ids: set[int]):
        self.banned_ids = banned_ids
        self.update_types = ["message", "callback_query"]
        self.update_sensitive = False

    def pre_process(self, message, data):
        user = getattr(message, "from_user", None)
        if user and user.id in self.banned_ids:
            return CancelUpdate()

    def post_process(self, message, data, exception):
        pass

bot.setup_middleware(BanMiddleware(banned_ids={12345}))
```

## 3. Media, Files, Albums, and Downloads

- **Upload local file**: `types.InputFile("path/to/photo.jpg")` (accepts `str`, `pathlib.Path`, or binary `io.IOBase`).
- **Send album**: `bot.send_media_group(chat_id, [types.InputMediaPhoto(file_id_1, caption="Album"), types.InputMediaPhoto(file_id_2)])`.
- **Download file**:
  ```python
  file_info = bot.get_file(message.document.file_id)
  raw_bytes = bot.download_file(file_info.file_path)
  ```
- **Persistent content**: Store Telegram `file_id` + media type + `caption` + `entities` instead of relying solely on `copy_message`, so deleting source messages never breaks stored items.

## 4. Telegram Stars (`XTR`) Payments

```python
from telebot import types

@bot.message_handler(commands=["buy"])
def send_stars_invoice(message):
    bot.send_invoice(
        chat_id=message.chat.id,
        title="Pro Access",
        description="Unlock pro features",
        invoice_payload=f"pro:{message.from_user.id}",
        provider_token="",          # Empty string for Telegram Stars
        currency="XTR",
        prices=[types.LabeledPrice(label="Pro Access", amount=50)],
    )

@bot.pre_checkout_query_handler(func=lambda q: True)
def checkout(pre_checkout_query):
    bot.answer_pre_checkout_query(pre_checkout_query.id, ok=True)

@bot.message_handler(content_types=["successful_payment"])
def got_payment(message):
    charge_id = message.successful_payment.telegram_payment_charge_id
    bot.reply_to(message, f"Payment received! Ref: {charge_id}")
```

Refund with `bot.refund_star_payment(user_id, telegram_payment_charge_id)`.

## 5. Error Handling (`ApiTelegramException`)

`telebot` raises `telebot.apihelper.ApiTelegramException` for all Telegram API errors. Always inspect `.error_code` and `.result_json`:

```python
import time
from telebot.apihelper import ApiTelegramException

def safe_send(bot, chat_id: int, text: str) -> bool:
    try:
        bot.send_message(chat_id, text)
        return True
    except ApiTelegramException as e:
        if e.error_code == 429:
            retry_after = e.result_json.get("parameters", {}).get("retry_after", 5)
            time.sleep(retry_after + 1)
            bot.send_message(chat_id, text)
            return True
        if e.error_code == 403:
            # User blocked the bot - mark inactive in DB
            return False
        return False
```
