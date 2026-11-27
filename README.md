<h1 align="center">
  Kommz Gamer
  <br>
  <small>Real-time voice translation for gaming</small>
</h1>

<p align="center">
  <a href="README.fr.md">Français</a> | English
</p>

<p align="center">
  <a href="https://github.com/KommzAI/Kommz-Gamer-Download/releases/latest"><img src="https://img.shields.io/github/v/release/KommzAI/Kommz-Gamer-Download?style=for-the-badge&label=latest" alt="Latest release"></a>
  <a href="https://github.com/KommzAI/Kommz-Gamer-Download/releases"><img src="https://img.shields.io/github/downloads/KommzAI/Kommz-Gamer-Download/total?style=for-the-badge&label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-white?style=for-the-badge" alt="Windows 10/11">
  <a href="https://discord.gg/uv25d6uGKZ"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
</p>

# Kommz Gamer — Download

Public repository for downloading and installing **Kommz Gamer**, the desktop app that translates your game voice chat in real time.
This repository only hosts the **release installers**, the quick-start guide and the troubleshooting notes.

<p align="center">
  <a href="https://kommz.fr"><img src="https://img.shields.io/badge/website-kommz.fr-white?style=for-the-badge" alt="Website"></a>
</p>

## ⚡ What is Kommz Gamer?

You play with people who speak another language. Kommz Gamer **listens to the game audio, translates what your teammates say**, and shows it as subtitles or reads it aloud. When you talk, it **translates your voice** and sends it to your teammates through a virtual microphone.

Built for **gamers, streamers and multilingual teams**.

**Try it free for 24 hours. No credit card.**

---

## 💾 Download & Installation

- **[Latest release →](https://github.com/KommzAI/Kommz-Gamer-Download/releases/latest)**
- Windows 10 / 11 (64-bit)
- Prices and plans: [kommz.fr](https://kommz.fr)

1. Download the `.exe` from the [Releases page](https://github.com/KommzAI/Kommz-Gamer-Download/releases/latest).
2. Check the file (see **Verify your download** below).
3. Run it. Windows may show a SmartScreen warning (see below).
4. Start the free trial from the app, or enter your licence key.
5. Choose your languages and your audio devices, then start translating.

### ⚠️ Windows SmartScreen warning

The installer is **not code-signed yet**. Windows may display *"Windows protected your PC"*. This is expected for a new, unsigned application. To continue: click **More info → Run anyway**.

Because of this, please **verify the SHA-256 fingerprint** of what you downloaded.

### 🔐 Verify your download

Each release page lists the SHA-256 fingerprint of the `.exe`. In PowerShell:

```powershell
Get-FileHash .\Kommz_Gamer_V5.4.0.exe -Algorithm SHA256
```

The value must be identical to the one on the release page. If it is not, do not run the file and tell us on Discord.

---

## 🔥 Features

| Feature | Description |
|---|---|
| 🎧 **Listen Mode** | Captures the game / voice-chat audio, recognises speech, translates it and displays or speaks it. |
| 🎙 **Push-to-talk translation** | Hold a key, speak your language, your teammates hear the translation. |
| 🎮 **Game presets** | Ready-made audio profiles for 28 games to separate voices from game noise. |
| 🔊 **Voices** | Natural voices included. An optional **Kommz Voice** engine adds expressive and cloned voices. |
| 🔄 **Updates** | The app checks for new versions and verifies the installer fingerprint before installing. |
| 🆓 **Free trial** | 24 hours, no credit card. |

---

## 🧩 System requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Network:** internet connection required (speech recognition and translation run in the cloud)
- **Audio:** a headset is recommended to avoid the game audio feeding back into the microphone
- **To talk to your teammates in-game:** a virtual audio cable such as [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) so that the translated voice appears as a microphone

---

## 🐛 Troubleshooting

#### ❌ SmartScreen blocks the installer
Click **More info → Run anyway**. See the SmartScreen section above and verify the fingerprint first.

#### ❌ My teammates do not hear the translated voice
1. Check that a virtual audio cable is installed.
2. In the game or in Discord, select the cable's **output** as your microphone.
3. In Kommz Gamer, select the same cable as the voice output.

#### ❌ Nothing is translated
1. Check your internet connection.
2. Check that the correct **input device** is selected (the game audio for Listen Mode).
3. Check the source and target languages.

#### ❌ Licence or trial problem
Contact us on Discord with the message shown by the app. Never post your licence key publicly.

---

## 🧭 Resources

- 🌐 [Website](https://kommz.fr)
- 💬 [Discord](https://discord.gg/uv25d6uGKZ) — help, feedback, roadmap
- ❤️ [Patreon](https://www.patreon.com/KommzInnovations)
- 🐞 Bug report: open an [issue](https://github.com/KommzAI/Kommz-Gamer-Download/issues)

---

## ⚖️ Licence

This repository is for **distribution purposes only**.
The Kommz Gamer application is proprietary software © Kommz. See [LICENSE.txt](LICENSE.txt).
