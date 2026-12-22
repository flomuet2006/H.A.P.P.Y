**English** · [Français](README.fr.md)

# HAPPY: downloads and updates

**HAPPY is a personal AI assistant for Windows. You talk to it, it acts, and nothing irreversible happens without your "yes".** The assistant speaks French.

**[Download the latest version](../../releases/latest)** · [What HAPPY does, with screenshots](https://github.com/flomuet2006/Happy_framework)

> **Project status: active development.** HAPPY is a personal project by a French software development student (BTS SIO). Expect rough edges and frequent changes.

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
