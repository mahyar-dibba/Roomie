<div align="center">

# Roomie — Cozy Pixel-Art Focus Companion 🖥️☕

**A warm, tactile retro focus companion & instant Brain-Dump dashboard for Windows — bilingual EN / FA with offline ambient audio.**

[![Platform](https://img.shields.io/badge/Platform-Windows%20.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mahyar-dibba/Roomie/releases/latest)
[![Bilingual](https://img.shields.io/badge/Language-EN%20%7C%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-E6A23C?style=for-the-badge)](./README_FA.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-4CAF50?style=for-the-badge)](./LICENSE)
[![Offline](https://img.shields.io/badge/Privacy-100%25%20Offline%20%2F%20Zero%20Telemetry-6C63FF?style=for-the-badge)](#why-roomie)

[**🇮🇷 راهنمای فارسی (README_FA.md)**](./README_FA.md) &nbsp;·&nbsp; [**⬇️ Download Latest Release**](https://github.com/mahyar-dibba/Roomie/releases/latest) &nbsp;·&nbsp; [**⚡ Direct .exe (70.9 MB)**](https://github.com/mahyar-dibba/Roomie/releases/download/v1.0.0/Roomie-1.0.0-Portable.exe)

<br />

<img src="./screenshots/roomie-hero-rain.png" alt="Roomie Rainy Focus Dashboard" width="90%" />

</div>

---

## ⬇️ Download for Windows (1-Click Portable `.exe`)

No installer, no sign-up, no setup wizard — just download and run.

| Option | Link | Size |
| :--- | :--- | :--- |
| **Latest Release** | [github.com/mahyar-dibba/Roomie/releases/latest](https://github.com/mahyar-dibba/Roomie/releases/latest) | `70.9 MB` |
| **Direct Portable `.exe`** | [`Roomie-1.0.0-Portable.exe`](https://github.com/mahyar-dibba/Roomie/releases/download/v1.0.0/Roomie-1.0.0-Portable.exe) | `70.9 MB` |

> **Note:** Roomie is a portable Windows x64 executable built automatically via GitHub Actions. If Windows SmartScreen asks for confirmation on first run (since it is an unsigned indie build), click **More info → Run anyway**.

---

## ✨ Why Roomie?

Most productivity apps feel like spreadsheets — cold, loud, and demanding another account and monthly subscription. **Roomie** is the opposite: a quiet corner of your desktop where you can actually breathe and finish what you started.

- **Cozy Retro Analog Dashboard:** Warm, tactile pixel-art controls inspired by indie classics, built to sit peacefully beside your work.
- **Minimalist Front-Facing Companion:** A calm, expressive pixel-art desk mate that works alongside you through focus sessions and gentle breaks.
- **Instant Polaroid Brain-Dump Cards:** Racing thoughts break focus fast. Hit `Space` or `Ctrl + D`, toss the thought onto a Polaroid-style hanging card, and get right back in flow. Smart keyword sorting tags each card as **Urgent**, **Later**, or **Idea** automatically (in both English and Persian).
- **Procedural Offline Ambient Audio:** Synthesized live with the **Web Audio API** — zero MP3 downloads, zero streaming lag, zero internet required.
- **Zero Accounts. Zero Subscriptions. Zero Telemetry.** Everything stays strictly on your own PC.

---

## 📸 Screenshots

| Rainy Focus Mode (EN) | Night Mode (EN) | Persian RTL Mode (`فارسی`) |
| :---: | :---: | :---: |
| <img src="./screenshots/roomie-hero-rain.png" alt="Roomie Rainy Focus Mode" width="100%" /> | <img src="./screenshots/roomie-night.png" alt="Roomie Night Mode" width="100%" /> | <img src="./screenshots/roomie-persian.png" alt="Roomie Persian Mode" width="100%" /> |

---

## 🧩 Features

- **Bilingual (EN / FA) Toggle:** Switch instantaneously between English (LTR) and Persian (`فارسی`, RTL).
- **3 Offline Ambient Soundscapes:**
  - **Rain:** Filtered rain wash with soft randomized droplets.
  - **Night / Cafe:** Warm nocturnal ambiance with subtle cricket texture.
  - **Brown Noise:** Deep, soothing low-frequency blanket for deep focus.
  - Plus instant **Mute** and manual volume control.
- **Windows Desktop Native (Electron):**
  - Frameless draggable window with **Always-on-Top** pin.
  - Compact **Mini corner mode** that tucks neatly into the corner of your screen.
  - Persistent local state saved automatically to `roomie-state.json` inside `AppData/Roaming/roomie-focus-companion`.
  - Native Windows notifications when a focus session finishes or when you drift away.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` *(when not typing)* or `Ctrl + D` | Open quick **Brain-Dump** capture |
| `Enter` *(inside thought input)* | Pin thought immediately as a hanging Polaroid card |
| `Esc` | Close active modal or review drawer |

---

## 🛠️ Run from Source

Requires [Node.js](https://nodejs.org/) 20 or newer.

```bash
git clone https://github.com/mahyar-dibba/Roomie.git
cd Roomie
npm install
npm start
```

Build your own portable Windows `.exe`:

```bash
npm run build:win
```

The compiled executable is output to `dist/`.

---

## 📄 License

Released under the [**MIT License**](./LICENSE) © 2026 [Mahyar](https://github.com/mahyar-dibba).

If Roomie helped you catch a stray thought or finish a focus block, consider giving the repo a **⭐ Star**!
