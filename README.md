# Meditate — PWA

A full-featured meditation app: timer, guided sessions, breathing exercises, and progress tracking. Installable on iOS/Android as a Progressive Web App.

## Features

### 🕐 Timer Tab
- **Open timer** — counts up from zero
- **Preset durations** — 5, 10, 20, 30 minutes
- **Prepare phase** — configurable countdown before start
- **Interval bells** — gentle chime every N minutes
- **Ambient sounds** — Rain, Ocean, Forest, Fire, Singing Bowl, White/Pink/Brown noise
- **Fade out** — gentle audio fade on completion
- **Wake Lock** — keeps screen on during meditation

### 🎧 Guided Tab
- **5 categories**: Sleep, Anxiety Relief, Focus & Clarity, Morning, Body Scan
- **3 sessions per category** with different teachers
- **Full player** with progress bar, rewind/forward 10s, play/pause
- **Session metadata**: duration, teacher, description

### 🌬️ Breathing Tab
- **Box breathing** (4-4-4-4)
- **4-7-8 breathing**
- **Coherent breathing** (5.5-5.5)
- **Custom patterns** — fully configurable inhale/hold/exhale/hold-out/cycles
- **Visual ring** with phase indicator (Inhale/Hold/Exhale)
- **Breath count** countdown

### 📊 Progress Tab
- **Streak counter** — consecutive days
- **Total minutes** meditated
- **Total sessions** completed
- **Average session length**
- **Monthly calendar heatmap** — green dots for days with sessions

### ⚙️ Settings
- Interval bell frequency
- Prepare time
- Fade out duration
- Background audio toggle
- Haptic feedback toggle
- Wake lock toggle
- Auto-save sessions toggle
- Breathing pattern defaults

## Quick Start

### Local Development (HTTPS required for PWA)

```bash
cd meditation-app
python3 server.py
```

Then open **https://localhost:3001** in Safari (iOS) or Chrome (Android). Accept the self-signed certificate warning.

### Deploy for Permanent Access

**Netlify (easiest):**
1. Go to **netlify.com/drop**
2. Drag the `meditation-app` folder
3. Get instant `https://xxx.netlify.app`

**GitHub Pages (free, already on GitHub):**
1. Repo Settings → Pages → Source: "Deploy from branch" → `main` / `/root` → Save
2. Wait ~1 min → `https://yourusername.github.io/meditation-app/`

**Vercel:**
```bash
npx vercel
```

### iOS Installation
1. Open deployed URL in **Safari** (not Chrome/Firefox)
2. Tap **Share** → **Add to Home Screen** → **Add**
3. Launch from Home Screen — fullscreen, no browser UI

### Android Installation
1. Open in Chrome
2. Tap menu (⋮) → **Install app** / **Add to Home Screen**

## Project Structure

```
meditation-app/
├── index.html          # Main app (self-contained)
├── manifest.json       # PWA manifest
├── sw.js              # Service Worker (offline support)
├── server.py          # Local HTTPS dev server
├── icons/
│   ├── icon.svg           # Source icon
│   ├── generate-icons.js  # Node.js PNG generator
│   └── *.png              # Generated icons
└── README.md
```

## Technical Details

- **Zero dependencies** — vanilla JS, no frameworks
- **Offline-first** — Service Worker caches all assets
- **IndexedDB** — persistent local storage via idb
- **Web Audio API** — procedural ambient sounds (no audio files)
- **Wake Lock API** — keeps screen awake
- **Haptic feedback** — iOS vibration on events
- **Accessible** — ARIA labels, keyboard navigation, reduced motion support
- **Dark/Light mode** — follows system preference

## Keyboard Shortcuts
- **Space** — Start/pause (Timer & Breathing tabs)
- **R** — Reset (when not running)

## Privacy
- No analytics, no tracking, no external requests
- All data stored locally in IndexedDB/localStorage
- Works completely offline

## License
MIT — Free to use, modify, distribute.