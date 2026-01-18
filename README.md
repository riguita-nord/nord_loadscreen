# 🚀 FiveM Loadscreen – Nord Labs

Modern, smooth, and optimized **FiveM loadscreen**, focused on performance, professional visuals, and an excellent player experience during server loading.

---

## 📦 Features

- 🎬 Background with **video** or **image**
- 🎵 Looping loading music
- 💡 **Rotating tips** system
- 📢 **Events / announcements** section
- 🔄 Animated loading progress bar
- 🌐 Visual Discord integration
- 🎨 Modern UI (blur, animations, neon effects)
- ⚡ Extremely lightweight (pure HTML / CSS / JS)

---

## 📁 Script Structure

```
loadscreen/
│
├── fxmanifest.lua
├── index.html
├── style.css
├── script.js
│
├── assets/
│   ├── img/
│   │   ├── logo.png
│   │   └── background.jpg
│   │
│   ├── video/
│   │   └── intro.mp4
│   │
│   └── music/
│       └── loading.mp3
│
└── README.md
```

---

## ⚙️ Installation

1. Place the **loadscreen** folder inside:
   ```
   resources/
   ```

2. Open `server.cfg` and add:
   ```
   ensure loadscreen
   ```

3. Restart the server or run:
   ```
   refresh
   ensure loadscreen
   ```

---

## 🎥 Background Setup

### ▶️ Video (Recommended)

Place your video here:
```
assets/video/intro.mp4
```

In `index.html`:
```html
<video autoplay muted loop>
  <source src="assets/video/intro.mp4" type="video/mp4">
</video>
```

### 🖼️ Image (Alternative)

In `style.css`:
```css
body {
  background: url("assets/img/background.jpg") no-repeat center center fixed;
  background-size: cover;
}
```

---

## 🎵 Loading Music

Place your music file in:
```
assets/music/loading.mp3
```

In `index.html`:
```html
<audio autoplay loop>
  <source src="assets/music/loading.mp3" type="audio/mpeg">
</audio>
```

---

## 💡 Tips System

Edit `script.js`:
```js
const tips = [
  "Always respect roleplay.",
  "Avoid powergaming and metagaming.",
  "Use /report to contact the staff.",
  "Create a unique story for your character.",
  "Have fun and respect other players."
];
```

Tips rotate automatically during loading.

---

## 📢 Events / Announcements

Example in `script.js`:
```js
const events = [
  { title: "RP Event", desc: "Friday at 10 PM" },
  { title: "Update", desc: "New recycling system available" },
  { title: "Staff", desc: "Applications open on Discord" }
];
```

---

## 🎨 Customization

| Element | File |
|------|------|
| Colors | `style.css` |
| Fonts | `index.html` |
| Logo | `assets/img/logo.png` |
| Text | `index.html` / `script.js` |
| Music | `assets/music/` |
| Video | `assets/video/` |

---

## ⚠️ Recommendations

- 🎬 Videos under **20MB**
- 🎵 Lightweight MP3 files
- ❌ Avoid heavy external scripts
- ⚡ Lighter = faster loading
- ✅ Works on all screen resolutions

---

## 🛠️ Requirements

- Updated FiveM server
- Chromium (FiveM default)
- No ESX or QBCore required

---

## 📜 License

Free to use for **RP servers**.  
❌ Reselling or redistribution without permission is prohibited.

---

## 👑 Credits

Developed for **Noctavia RP**  
System & Design: **Nord / Noctavia Dev Team**

---

## 📞 Support

For issues, suggestions, or improvements:
➡️ Contact the staff via the server Discord.

Enjoy your roleplay! 🚓🏥🔥
