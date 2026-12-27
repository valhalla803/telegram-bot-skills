---
name: telegram-pyrogram-kurigram
description: Complete architecture, MTProto SDK reference, Kurigram v2.2.28 (Layer 233) vs legacy Pyrogram v2.0.106 guide, Client lifecycle, plugins auto-loader, compose multi-client, 34 handlers, filters, ButtonStyle and send_rich_message, history/member iteration, moderation, forum topics, inline mode, stories/gifts, raw MTProto invoke, kuricrypt acceleration, and session/FloodWait production patterns. Use whenever building, debugging, or migrating Telegram bots or userbots with Pyrogram, Kurigram, or import pyrogram.
license: MIT
---
# Pyrogram & Kurigram - Complete MTProto Engineering Guide

Master engineering guide for building, migrating, and operating Telegram bots and userbots with **Kurigram (`kurigram-org/kurigram` v2.2.28+, MTProto Layer 233, Python >=3.10)** and legacy **Pyrogram (`pyrogram/pyrogram` v2.0.106, Layer 158)**.

## Reference Library (Load Only What You Need)

1. `references/architecture-kurigram-vs-pyrogram.md`: Ecosystem comparison (Kurigram vs legacy Pyrogram vs archived Pyrofork), `kurigram[fast]` (`kuricrypt` + `uvloop`), namespace conflict fix, `Client` lifecycle, `plugins=dict(root=...)`, `compose()`, and session storage.
2. `references/sdk-handlers-filters-keyboards.md`: All 34 Kurigram handlers, multi-group dispatch (`group=`), `StopPropagation`/`ContinuePropagation`, built-in & custom `filters.create`, `InlineKeyboardMarkup`/`ButtonStyle`/`copy_text`, `send_rich_message`, and conversation add-ons (`pyroflow`, `kurigram-addons`, `patchpyro`).
3. `references/raw-mtproto-media-sessions.md`: Media upload/download with `progress` & `StopTransmission`, `stream_media`, `pathlib.Path` support, peer resolution (`resolve_peer`, `get_dialogs`), raw MTProto (`raw.functions.*`, `raw.types.*`, `client.invoke()`), and `pyrogram.errors` (`FloodWait`, `RPCError.parameter`/`raw_error`).
4. `references/production-patterns-and-traps.md`: Runnable examples for modular `plugins` bot, multi-client `compose()` userbot, custom filter + `StopPropagation`, forced subscription + `ChatJoinRequest`, flood-safe broadcast, and practitioner traps.
5. `references/complete-api-reference.md`: Categorized full `Client` method catalog plus runnable examples for history/member/dialog iteration, group/channel moderation (`ChatPermissions`/`ChatPrivileges`), forum topics, inline mode, reactions, stories, paid media/gifts, and proxies.

## Architectural Decision Matrix

| Decision | Best Choice | Why |
| --- | --- | --- |
| **Package to install** | `kurigram` (`pip install -U "kurigram[fast]"`) | Legacy `pyrogram` stopped in April 2023 (Layer 158) and `pyrofork` is archived. Kurigram is active (v2.2.28, Layer 233) and keeps `import pyrogram` drop-in compatibility. |
| **Crypto acceleration** | `kuricrypt` (included in `kurigram[fast]`) | Rust-based AES-256-IGE for MTProto 2.0; replaces legacy `tgcrypto` and uses streaming blocks in v2.2.28 (78% less peak RAM). |
| **Bot vs Userbot mode** | Bot mode (`bot_token=...`) whenever Bot API features suffice; Userbot mode (`session_string=...`) only when full MTProto account access is required | Bots have higher rate limits and zero personal account ban risk; userbots can read arbitrary chat history and send files up to 2 GB/4 GB. |
| **Modular bot structure** | `Client(..., plugins=dict(root="plugins"))` with `@Client.on_message(...)` | Automatically discovers and registers all plugin modules without manual wiring. |
| **Multi-step conversations** | `pyroflow` (`ask`/`ask_until`) or `kurigram-addons` (Redis/SQLite FSM) | Kurigram core does not ship built-in `client.ask()`; use `pyroflow` (with explicit `listen_timeout`) or DB-backed FSM. |

## Core Engineering Workflow

1. **Clean package installation (prevent namespace collision)**
   - `pyrogram`, `pyrofork`, and `kurigram` all install into `site-packages/pyrogram/`. Always uninstall legacy packages first:
     ```bash
     pip uninstall -y pyrogram pyrofork tgcrypto
     pip install -U "kurigram[fast]"
     ```
   - Imports stay standard: `from pyrogram import Client, filters, enums, errors, handlers, types, raw`.

2. **Configure `Client` with explicit concurrency and flood settings**
   - Set `parse_mode=enums.ParseMode.HTML`, `workers=16` (for busy bots), and a modest `sleep_threshold=20` so short flood waits auto-sleep without stalling workers for minutes.
   - Use `session_string=...` + `in_memory=True` in containers/cloud deployments where local `.session` files are ephemeral.

3. **Organize handlers with `plugins` and `group=` priority**
   - Use negative groups (e.g., `group=-1`) for global gatekeepers (ban checks, logging, auth) and `raise StopPropagation` to block lower-priority groups (`group=0`, `group=1`).
   - Within the same group, only the first matching handler executes.

4. **Populate peer cache before addressing numeric IDs**
   - Fresh sessions do not know peer `access_hash` values. Warm the cache with `await app.get_chat(chat_id)` or `async for _ in app.get_dialogs(): pass` to prevent `PeerIdInvalid`.

5. **Handle `FloodWait` and `RPCError` cleanly**
   - Catch `pyrogram.errors.FloodWait as e` and `await asyncio.sleep(e.value + 1)`.
   - In Kurigram `v2.2.27+`, note `RPCError.value` was split into `parameter` and `raw_error`.

## Critical Gotchas

- **Namespace collision on `pip install`**: Never have both `pyrogram` and `kurigram` installed in the same virtualenv; always uninstall `pyrogram`/`pyrofork` before installing `kurigram`.
- **`sqlite3.OperationalError: database is locked`**: Never open the same `.session` file from two processes or two `Client` objects simultaneously; use separate session names or `compose([c1, c2])` in one process.
- **`PeerIdInvalid` on fresh sessions**: Calling `send_message(-100...)` before the session has seen that peer fails until resolved via username, invite link, or `get_dialogs()`.
- **No built-in `client.ask()` in core Kurigram**: Use `pyroflow`, `kurigram-addons`, or a SQLite/Redis FSM rather than assuming `client.ask()` exists without installing a conversation package.
- **Userbot spam/ban risk**: Obey `FloodWait` strictly, avoid cold mass DMs or aggressive scraping, and warm up accounts on residential/clean IPs.
