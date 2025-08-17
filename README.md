# Bronita: Mystery Unveiled

This is the **PWA + Capacitor game** build for *Bronita: Mystery Unveiled*.  
It runs as a standalone HTML game (offline/online), and can be exported into a native Android/iOS app.

---

## 🎮 Game Features
- Hidden objects gameplay (snowflakes & fireflies).
- Characters: Bronita, Luceo, Lemo, Deprimio (enemy).
- **Deprimio moves around** to obscure collectibles.
- **40 second timer** per scene.
- If timer runs out → *Deprimio Wins*.
- **Rewarded Ad for +20s** extra time:
  - AdMob App ID: `ca-app-pub-2940884835878009~7575763681`
  - Rewarded Ad Unit ID: `ca-app-pub-2940884835878009/9296039469`

---

## 🚀 Run as Web Game
1. Open `index.html` (or `bronita_pwa_timer20.html`) in a browser.
2. All assets are embedded → no server required.
3. Can be hosted on GitHub Pages for free.

---

## 🌐 GitHub Pages Setup
1. Create a new GitHub repository.
2. Add these files:
   - `index.html` (rename your `bronita_pwa_timer20.html`)
   - `sw.js`
   - `manifest.webmanifest`
   - `icons/icon-192.png`, `icons/icon-512.png`
3. Commit & push.
4. In GitHub:
   - Go to **Settings → Pages**.
   - Set source to `main` branch, root directory.
   - Your game will be live at: `https://<username>.github.io/<repo>/`

---

## 📱 Wrap with Capacitor for Mobile Apps
### Install Capacitor
```bash
npm install @capacitor/core @capacitor/cli
npx cap init bronita com.example.bronita
```

### Add Platforms
```bash
npx cap add android
npx cap add ios
```

### Copy Game Files
Put `index.html`, `sw.js`, `manifest.webmanifest`, and `icons/` into `./app/` or `./www/`.

### Install AdMob Plugin
```bash
npm install @capacitor-community/admob
npx cap sync
```

### Configure AdMob
Inside your game HTML/JS we already wired:
- `initialize()` with your App ID
- `showRewardedAd()` with your Rewarded Ad Unit ID

### Build & Run
```bash
npx cap open android   # or ios
```

---

## 🎨 Icons
For store submission you need:
- **1024×1024 app icon** (base image).
- Capacitor can auto-generate platform icons & splashscreens:
```bash
npx @capacitor/assets generate
```

---

## ⚠️ AdMob Policy
Make sure you comply with [AdMob policies](https://support.google.com/admob/answer/6128543).  
Use **test ads** while developing (`initializeForTesting: true`).

---

© Esterina Peka
