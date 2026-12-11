# Field guide

## Start here

Unzip a trusted build and open `StickyBuddy.exe`. Requires Windows 10 version 1809 or newer, or Windows 11. No installation is required. The test build is unsigned.

## Controls

- **Click** to poke, **drag** to move, or **wiggle the cursor over her head** to pet her.
- **Right-click** the companion or tray icon for settings. **Left-click the tray icon** to hide or restore her.
- **Hop off the note** lets her roam; use **Back onto the note** to end roaming. Cursor chasing is a separate option in **Her life**.
- **Her life** contains outfits, sing-along, reminders and the frog visitor. **PS1 look** and **Size** change how she renders.
- **React to music & games** uses Windows audio; use **Listen to** to choose the source. Mic loudness reaction is separate and off by default.
- **OLED care** offers brightness, slow drift, fades when idle, and hiding over fullscreen apps. These options vary display behavior; they are not a guarantee against burn-in.

## Optional chat

Open **Her brain → Set up her brain…** to choose Anthropic, Venice or OpenAI and enter your own key. The notepad opens chat; use the pencil to select a snip. Hold **Shift** for a rectangular capture. A snip is copied to your clipboard; review what you're sharing before you send it. App context, prompts and shared snips can go to your configured provider; web access and optional fallback may involve additional requests and billing. Review those toggles rather than assuming chat is local. Windows user-bound protection is used for stored provider keys.

The v1.0.1 package adds a soft reply chime. Turn it off under **Her brain → Play a little sound when she replies**. With Venice configured, a shared screenshot can also be transcribed; review it for personal information or keys before sending.

## Update or remove

Quit from the tray and replace the executable with a trusted build, then reopen it. Save a known-good executable and back up `%APPDATA%\StickyBuddy` before testing a newer build. Settings, chat, memory and notes live there; replacing the exe is not the same as erasing that data. To remove the app, turn off **Start with Windows** if enabled, quit, and delete the executable. Only remove the app data folder if you intend to erase the local data.
