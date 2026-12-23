**English** · [Français](README.fr.md)

# HAPPY: downloads and updates

**HAPPY is a personal AI assistant for Windows. You talk to it, it acts, and nothing irreversible happens without your "yes".** The assistant speaks French; four more languages arrive with version 10.2.

**[Download the latest version](../../releases/latest)** · [What HAPPY does, with screenshots](https://github.com/flomuet2006/Happy_framework)

> **Project status: active development.** HAPPY is a personal project by a French software development student (BTS SIO). Expect rough edges and frequent changes.

![HAPPY asking for permission before an action](https://raw.githubusercontent.com/flomuet2006/Happy_framework/main/docs/images/conversation.jpg)

## What HAPPY does for you

| | |
|---|---|
| **Talk to it** | Wake word, natural offline voices, speaker recognition, five languages |
| **Run your day** | Morning briefing, calendar, reminders, tasks, shopping list, timers, weekly review |
| **Study** | Questions about your courses, quizzes, flashcards, lecture notes, timetable, portfolio |
| **Control your PC** | Apps, windows, files, selected text, screen reading, routines |
| **Look after your PC** | Live scanner, explained crashes, repairs, drivers, Boost mode |
| **Hand it a job** | Plans, background tasks, research, web browsing, price watching |
| **Create and code** | Mini-apps, code workshop, images, charts, GitHub, projects |
| **Remember you** | Editable memories, searchable conversations, knowledge folder, profiles |
| **On your phone** | App linked to the PC, notifications, live PC screen, Telegram, Discord |
| **Connect your services** | Gmail, Google Calendar, WhatsApp, Discord, Instagram, Spotify, smart home, MCP tools |
| **See it big** | Satellite globe, places near you, 3D objects, gestures, five moods |
| **Stay in control** | Your yes, encrypted keys, PC protection, choice of AI, backups |

The [full list of 92 capabilities](https://github.com/flomuet2006/Happy_framework#what-happy-can-do), with screenshots, is in Happy_framework. The most recent ones are marked 10.1 or 10.2 there: they need an installer of that version or later.

## Two repositories

| | What it contains |
|---|---|
| **happy_release** (this one) | The Windows installers. Installed copies of HAPPY also check here for updates. |
| **[Happy_framework](https://github.com/flomuet2006/Happy_framework)** | The source code, features, known limits and tests. |

The source code can be ahead of the installer. The [releases page](../../releases) shows what you can install today.

## Install

1. Download `Happy-Setup.exe` from the [latest release](../../releases/latest) and run it (Windows 10 or 11).
2. Create a free API key at [console.groq.com/keys](https://console.groq.com/keys).
3. The setup assistant asks for your name, the key, your microphone and a voice.

If HAPPY is already installed, it offers the update by itself.

To check your download, compare this result with the SHA-256 checksum of the release:

```powershell
Get-FileHash .\Happy-Setup.exe -Algorithm SHA256
```

## Good to know

- **Your data:** settings, memory and API keys are stored on your PC. Your requests, and the content needed to answer them, are sent to the online AI service you connected (Groq by default).
- **License:** the code published in Happy_framework is under [GNU AGPL v3](https://github.com/flomuet2006/Happy_framework/blob/main/LICENSE). The installer also contains three private modules whose code is not published: the phone app, the web-browsing agent and the autonomous research missions.
- **Former names:** HAPPY had other names before version 6.4, and some old files may still use them.
