# Roomie — Cozy Pixel-Art Focus Companion for Windows 🖥️☕

**Roomie** (هم‌اتاقی تمرکز) is a retro pixel-art Windows desktop focus companion and Brain-Dump dashboard inspired by tactile indie dashboards.

[![Download Latest Release](https://img.shields.io/badge/Download-Roomie%20Windows%20(.exe)-brightgreen?style=for-the-badge&logo=windows)](https://github.com/mahyar-dibba/Roomie/releases/latest)

> **1-Click Download:** Grab the portable Windows `.exe` directly from [**Releases (Latest)**](https://github.com/mahyar-dibba/Roomie/releases/latest) — no installation required.

---

## ✨ Features

- **Retro Pixel-Art Dashboard:** Warm, cozy animated workspace with tactile analog controls and zero visual clutter.
- **Instant Brain-Dump Cards:** Capture passing thoughts as Polaroid-style hanging cards without losing focus. Smart keyword sorting categorizes notes into **Urgent**, **Later**, or **Idea** (Persian & English).
- **Bilingual (EN / FA):** Seamless toggle between English and Persian (`فارسی`).
- **Offline Ambient Audio:** Built directly with the Web Audio API (no MP3 downloads or internet needed):
  - **Rain** — filtered noise with soft random droplets
  - **Night / Cafe** — warm ambient evening atmosphere
  - **Brown Noise** — deep soothing soundscape for focused sessions
- **Windows Desktop Native (Electron):**
  - Frameless draggable window with **Always-on-Top** pin and **Mini corner mode**
  - Persistent local storage (`roomie-state.json` in `AppData/Roaming/roomie-focus-companion`)
  - Native Windows notifications when focus sessions end or distractions occur
- **100% Offline & Private:** Zero telemetry, zero accounts, zero external trackers.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` (when not typing) or `Ctrl + D` | Open quick **Brain-Dump** capture |
| `Enter` (inside thought box) | Pin thought immediately as a card |
| `Esc` | Close active modal or review drawer |

---

## 🛠️ Run or Build From Source

Requires [Node.js](https://nodejs.org/) 20+.

```bash
npm install
npm start
```

Build the portable Windows executable locally:

```bash
npm run build:win
```

Output `.exe` is generated inside `dist/`.

---

## 🇮🇷 راهنمای فارسی

برای مطالعه توضیحات کامل و راهنمای فارسی، فایل [`README_FA.md`](./README_FA.md) را ببینید.

## 📄 License

Licensed under the [MIT License](./LICENSE).
