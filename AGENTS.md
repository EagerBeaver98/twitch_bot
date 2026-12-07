# Twitch Bot: Agent Guide

## Purpose
This project is a Python Twitch bot. It has two features:
1. A chat overlay. OBS shows it in a Browser Source.
2. A TTS system. A chat command makes the bot speak with a custom voice.

## Out of scope
- No web dashboard.
- No database. State is in memory.

## Owner and working style
- The owner is learning. Explain the reason for each change.
- Make small changes. Show the cause of a bug before you fix it.
- Write explanations in ASD-STE100 style.

## Stack
- Python 3, asyncio
- TwitchIO 3.x (EventSub, `commands.Bot`, components)
- aiohttp (overlay server, WebSocket)
- edge-tts, rvc-python, playsound3, PyTorch (CUDA)

## File map
- `main.py`: Bot class and components (`TTSHandler`, `ChatOverlayHandler`).
- `tts.py`: `TTSManager`. Queue, Edge TTS, RVC conversion, playback.
- `chat_overlay.py`: `ChatOverlayServer`. Serves the page and the WebSocket at `localhost:8765`.
- `chat_overlay/chat-overlay.html`: The overlay page for OBS.
- `get_user_id.py`: One-time helper. Looks up Twitch user IDs.
- `.env`: Secrets. Never commit it.

## How to run
1. Copy `.env.example` to `.env`. Fill in the values.
2. Run `python main.py`.
3. Open `http://localhost:4343/oauth`. Authorize the bot account.
4. Authorize the broadcaster account.
5. In OBS, add a Browser Source with `http://localhost:8765/`.

## Architecture
- Chat messages arrive through EventSub (`ChatMessageSubscription`).
- `ChatOverlayHandler` sends each message to `ChatOverlayServer.broadcast()`.
- The overlay filters out `!tts` messages.
- `!tts <text>` adds text to the `TTSManager` queue.
- `TTSManager` loads the RVC model on the first message.
- It unloads the model when the queue is empty.
- Each user has a 300 second TTS cooldown.

## Rules
- Never put secrets in code. Read them with `os.getenv()`.
- Never print or log tokens or secrets.
- Create one `TTSManager`. Share it. Do not create a new one for each call.
- Use `async def` for all I/O. Do not block the event loop.
- Subscribe to chat only after the tokens exist. An early subscription causes the error `invalid transport and auth combination`.
- Do not add new libraries without asking the owner.

## OAuth scopes
- Bot account: `user:read:chat`, `user:write:chat`, `user:bot`
- Broadcaster account: `channel:bot`

## Known issues
- `get_user_id.py` has hardcoded credentials. Move them to `.env`.
- `.env.example` does not list `TWITCH_OWNER_ID` and `TWITCH_BOT_ID`. `main.py` needs both.
- `.env.example` lists `TWITCH_TOKEN`, `TWITCH_NICK` and `TWITCH_CLIENT_ID` values that `main.py` no longer uses for login.
- `tts.py` has an unused `text` variable and module-level prints.

## Current goals
- Fix the known issues above.
- Add more overlays later. Keep the server code ready for several overlays.