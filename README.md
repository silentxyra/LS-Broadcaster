# LS Broadcaster

A lightweight Windows desktop utility for organizing and sequentially sending predefined messages into GTA V / FiveM / RAGE Multiplayer in-game chat.

<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/50f39272-97e6-4fa4-b7f3-8fb590af0d90" />

---

## Features

- **Copy & Paste Chat Automation**
  - Copies each message to the Windows clipboard, opens chat (`T`), pastes (`Ctrl + V`), and submits—automatically backing up and restoring your original clipboard content when finished or stopped.
- **Two Broadcast Modes**
  - **Ether Broadcast**: `T → Ctrl+V → Send`
  - **State Wave Broadcast**: `T → Ctrl+V → Enter → Enter` (handles two-step confirmation prompts with a configurable prompt delay)
- **UK Time (`Europe/London`) Scheduled Broadcasts**
  - Live UK clock in the header with automatic **GMT / BST** daylight-saving handling.
  - Schedule broadcasts by date and UK time with a confirmation preview, live countdown timer, edit/cancel controls, and automatic game-window validation before execution.
- **Categories & Message Collections**
  - Create, rename, and delete custom categories and collections.
  - Add, edit, delete, and drag-and-drop reorder message lines with **live character counters** (`(43/100)`) and configurable character limits.
- **Multi-Monitor & Window Targeting**
  - Automatically detects connected displays (`Monitor 1`, `Monitor 2`, etc. with resolutions) and matches GTA V / FiveM / RAGE MP / alt:V windows on your selected monitor.
- **2-Key Combo Global Hotkeys & Delay Jitter**
  - Configurable 2-key combo hotkeys for **Start / Stop** (default `Ctrl + F9`) and **Emergency Stop** (default `Ctrl + F10`)—single-key hotkeys are disallowed to prevent accidental triggers.
  - Configurable **Delay Jitter (±ms)** for randomized intervals between messages.
- **10 Built-In Themes**
  - *Carbon Night* (Default Dark), *Daylight Paper* (Light), *Ocean Blue*, *Purple Mist*, *Crimson Sunset*, *Emerald Aurora*, *Amber Eclipse*, plus animated *Neon Pulse*, *Synth Aurora*, and *Cyber Lime*.
- **Automatic Forced-Update Support**
  - Checks `version.json` on startup and prompts users to update & restart when a newer `minRequiredVersion` is published.

---

## Download & Run (No Python Required)

1. Go to the [**Releases**](https://github.com/silentxyra/LS-Broadcaster/releases/latest) page.
2. Download `LSBroadcaster.exe`.
3. Double-click `LSBroadcaster.exe` to launch.

> **Tip:** If you run GTA V as Administrator, run `LSBroadcaster.exe` as Administrator as well so Windows allows keyboard automation to target the game window.

User data (categories, collections, schedules, and settings) is stored locally in:
```text
%APPDATA%\GTAVChatBroadcaster\broadcaster_data.json
```

---

## Default Controls & Hotkeys

| Action | Default | Configurable In |
| --- | --- | --- |
| Start / Stop Broadcast | `Ctrl + F9` | Settings |
| Emergency Stop | `Ctrl + F10` | Settings |
| Open In-Game Chat | `T` | Settings |
| Default Character Limit | `100` chars | Settings |
| Random Delay Jitter | `±250 ms` | Dashboard / Settings |

---
