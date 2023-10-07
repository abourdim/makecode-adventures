# 🤖 MakeCode Adventures — Learn to Code with MakeCode!

A fun, interactive web app that teaches kids (ages 8–14) how to code using Microsoft MakeCode for micro:bit. Available in English, French, and Arabic.

## 🎯 What Is This?

MakeCode Adventures is a **learning companion** — not a replacement for MakeCode. It teaches coding concepts step by step, then sends kids to the real MakeCode editor to practice. Think of it as **Duolingo for MakeCode**.

## ✨ Features

### 📚 7 Guided Lessons
Each lesson follows the same rhythm: **Learn → See the Code (3 views) → Quiz → Mission → Go Try It in MakeCode!**

| # | Lesson | What Kids Learn |
|---|--------|----------------|
| 1 | What is MakeCode? | Overview of the platform and micro:bit |
| 2 | Your First Program | `on start`, `forever`, `show string`, `show icon` |
| 3 | Inputs | Buttons, shaking, tilting, sensors |
| 4 | Loops | `repeat`, `while`, `for` |
| 5 | Variables | `set`, `change`, keeping score |
| 6 | Logic | `if/else`, comparisons, `and/or/not` |
| 7 | Extensions & Beyond | Installing and using extensions |

### 🧩 Block Encyclopedia
Every MakeCode block explained with:
- Plain English (or French/Arabic) description
- **Three code views**: Blocks, JavaScript, Python — side by side
- Live LED grid demos where applicable
- Copy-to-clipboard for JS and Python code
- Search and filter by category (Basic, Input, Music, LED, Loops, Logic, Variables, Math)

29 blocks documented across 8 categories.

### 🔌 Extension Explorer
A guided catalog of 10 MakeCode extensions:

| Extension | Type | What It Does |
|-----------|------|-------------|
| Neopixel | Hardware | RGB LED strips |
| Servo | Hardware | Motor control |
| Radio | Hardware | micro:bit to micro:bit communication |
| Bluetooth | Hardware | Phone/tablet connection |
| Sonar | Hardware | Distance measurement |
| DHT11 | Hardware | Temperature & humidity sensor |
| Motor Driver | Hardware | DC motor control |
| Game/Sprites | Software | Built-in game engine |
| Datalogger | Software | Sensor data recording |
| Infrared | Hardware | IR remote control |

Each extension includes: description, required hardware, project idea, difficulty rating, and a direct link to MakeCode.

### 🏆 Challenge Lab
Three types of challenges at varying difficulty levels:
- **Fix the Bug** — spot and fix errors in code
- **Predict Output** — read code and guess what it does
- **Build This** — open-ended projects to build in MakeCode

### ⭐ Badge Wall
12 collectible badges to keep kids motivated:

`👣 First Steps` · `👋 Hello World` · `👆 Input Master` · `🔁 Loop Legend` · `🧙 Variable Wizard` · `🧠 Logic Brain` · `🔌 Explorer` · `🎓 Graduate` · `🔍 Bug Detective` · `🔮 Predictor` · `🌍 Polyglot` · `🏆 Code Champion`

Badges are earned automatically based on progress. Confetti celebration on each unlock!

## 🌍 Languages

| Language | Direction | Status |
|----------|-----------|--------|
| 🇬🇧 English | LTR | ✅ Full |
| 🇫🇷 Français | LTR | ✅ Full |
| 🇸🇦 العربية | RTL | ✅ Full (with RTL layout) |

All lesson content, quizzes, block descriptions, extension info, challenges, badges, and UI elements are fully translated.

## 🎨 Themes

9 themes to choose from:

| Theme | Style |
|-------|-------|
| 🍬 Candy | Bright pastels (default) |
| 🌊 Ocean | Cool blues |
| 🌲 Forest | Fresh greens |
| 🚀 Space | Dark with neon accents |
| 🌅 Sunset | Warm reds & oranges |
| 🌙 Dark | Dark mode |
| ✦ Islamic Geometric | Gold & teal with geometric patterns |
| 🌙 Islamic Arabesque | Brown & emerald with arabesque motifs |
| 🕌 Islamic Mosaic | Teal & gold with mosaic tile patterns |

Islamic themes feature decorative SVG pattern overlays and ornamental card borders.

## 🛠 Technical Details

- **Single HTML file** — no build tools, no dependencies, no server needed
- **Vanilla HTML/CSS/JS** — no frameworks
- **In-memory state** — progress is tracked during the session (resets on page reload)
- **Responsive** — works on desktop, tablet, and mobile
- **Accessible** — large touch targets, readable fonts, clear color contrast
- **Zero external dependencies** — only Google Fonts are loaded externally

## 🚀 How to Use

1. Open `learn-makecode.html` in any modern browser
2. That's it! No installation, no setup

Or host it on any static file server, GitHub Pages, Netlify, etc.

## 📁 File Structure

```
learn-makecode.html    ← The entire app (single file)
README.md              ← This file
```

## 🧠 Design Philosophy

**Why not just use MakeCode directly?**

MakeCode is an amazing editor, but it drops kids into a blank canvas with no guidance. This app fills the gap by providing:

- **Structured learning path** — concepts taught before kids touch code
- **Motivation system** — badges, stars, confetti keep kids engaged
- **Comprehension checks** — quizzes confirm understanding, not just copying
- **Curated missions** — specific goals with clear instructions
- **Three-language code views** — Blocks, JS, and Python shown side by side, demystifying text-based coding
- **Links to the real editor** — kids build in MakeCode, not a knockoff

## 📝 Customization

To add a new lesson, add an object to the `lessons` array in the `<script>` section. Each lesson needs:

```javascript
{
  id: 8,
  icon: '🎵',
  title: { en: 'Music & Sound', fr: 'Musique et Son', ar: 'الموسيقى والصوت' },
  desc: { en: '...', fr: '...', ar: '...' },
  content: { en: '<p>...</p>', fr: '<p>...</p>', ar: '<p>...</p>' },
  codeBlocks: { js: '...', py: '...' },
  led: [0,1,0,1,0, ...],  // 25 values for the 5x5 grid (or null)
  quiz: { q: {...}, options: {...}, correct: 0 },
  mission: { en: '...', fr: '...', ar: '...' },
  link: 'https://makecode.microbit.org/'
}
```

Similarly, blocks, extensions, challenges, and badges can be extended by adding to their respective arrays.

## 📄 License

Free to use for educational purposes.

---

*Made with ❤️ for young coders everywhere.*
