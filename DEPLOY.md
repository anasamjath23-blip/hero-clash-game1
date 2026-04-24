# HERO CLASH — Deployment Guide

## 🚀 Instant Netlify Deploy (Drag & Drop)

1. Go to **https://netlify.com** and sign in (free)
2. Click **"Add new site"** → **"Deploy manually"**
3. Drag your `index.html` file into the drop zone
4. Your site goes live instantly at a random URL like `https://amazing-hero-123.netlify.app`
5. Optional: Add a custom domain in Site Settings → Domain Management

---

## 🔥 Firebase Setup (For Real Online Multiplayer)

The game ships with a placeholder Firebase config. To make online multiplayer work across different devices:

1. Go to **https://console.firebase.google.com**
2. Create a new project (free tier is fine)
3. Enable **Realtime Database** → Start in test mode
4. In Project Settings → General → Your apps → Add Web App
5. Copy your `firebaseConfig` object
6. In `index.html`, find the `firebaseConfig` block and replace it with yours:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_ID",
  appId: "YOUR_APP_ID"
};
```

7. In Firebase Console → Realtime Database → Rules, set:
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```
(For production, add authentication and tighter rules)

---

## 🎮 Local / Same-Browser Testing

Without Firebase, the game uses `BroadcastChannel` for same-browser multiplayer:
- Open the game in **two browser tabs**
- Tab 1: Create Room → note the code
- Tab 2: Join Room → enter the code
- Both tabs sync automatically!

---

## 📁 File Structure

```
hero-clash/
└── index.html    ← Everything is self-contained
```

No build step. No npm install. No server required.

---

## 🎯 Controls Reference

| Action | Player 1 | Player 2 |
|--------|----------|----------|
| Move Left | A | ← Arrow |
| Move Right | D | → Arrow |
| Jump | W | ↑ Arrow |
| Punch | F | K |
| Special Attack | G | L |

**Special Attack** requires Power Bar ≥ 50%

---

## 🦸 Characters

| # | Character | Special |
|---|-----------|---------|
| 1 | Iron Man | Repulsor Blast |
| 2 | Batman | Batarang Storm |
| 3 | Spider-Man | Web Burst |
| 4 | Captain America | Shield Throw |
| 5 | Hulk | Ground Smash |
| 6 | Venom | Symbiote Surge |
| 7 | Harry Potter | Expelliarmus |
| 8 | Ben 10 | Alien Force |

---

## ⚡ Performance Notes

- Uses `requestAnimationFrame` for 60fps rendering
- Canvas-based rendering (no DOM updates in game loop)
- Firebase sync throttled to 20fps to minimize bandwidth
- Audio via Web Audio API (no external files needed)
- All assets generated procedurally — zero external images
