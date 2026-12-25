# 🌙🏹 Moon Archer: Titanfall Night

> **20 Colossal Titans. One Moonlit Arena. Zero Mercy.**  
> A fast-paced, 3D boss-rush action game built with **Three.js** and **Web Audio API**, playable in any browser, installable as a **PWA**, and ready to build as a native **Android APK**.

---

## 🔥 Features

- **20 Unique Colossal Titans**: Battle your way from *Gorran, The Ember Titan* all the way to *Omega, The Eternal Moon* — each with custom sky/horizon atmospheres, molten crack shaders, scaling size, and escalating attack patterns.
- **Realistic 3D Lighting & Effects**:
  - `ACESFilmicToneMapping` + `PCFSoftShadowMap` shadows
  - Dynamic `heroLight` that reacts to dashes, shields, and Rapid Fire
  - Boss hit-flash on every arrow impact, volumetric-style particle bursts, and lightning storms
- **Dynamic Boss-Battle BGM**: Procedural Web Audio API soundtrack that intensifies and adds a high-octave synth arpeggio the moment a Titan becomes **ENRAGED** (below 50% HP).
- **Skill-Based Combat**:
  - **Perfect Parry**: Shield at the last moment to hurl enemy orbs back for massive damage and +25% Super Power.
  - **Moonfall Arrow**: Charge your Super meter to 100% and unleash a devastating giant arrow.
  - **Combo Multiplier**: Chain hits without taking damage to stack bonus damage.
  - **Arena Shards**: Grab green **Health Shards** (`+25 HP`) and golden **Fury Shards** (`+35% Power` + `5s Rapid Fire`).
- **Mobile & Android Ready**: Full touch controls, haptic vibration feedback, fullscreen landscape PWA support, and Capacitor Android APK configuration.

---

## 🎮 Controls

| Action | Keyboard | Mobile / Touch |
| :--- | :--- | :--- |
| **Move Left / Right** | `A` / `D` or `←` / `→` | `◀` / `▶` buttons |
| **Shoot Arrow** | Hold `Space` | `Shoot` button |
| **Dash** (i-frames) | `Shift` | `Dash` button |
| **Shield / Parry** | `S` | `Shield` button |
| **Moonfall Arrow (Super)** | `W` | `Super` button |
| **Pause / Mute** | `P` / `M` | `II` / `🔊` buttons |

---

## 👹 The 20 Titans

1. **Gorran, The Ember Titan**
2. **Skarn, The Frost Butcher**
3. **Morrow, Devourer of Moons**
4. **Vexor, The Void Sovereign**
5. **Aurelius, The Solar Colossus**
6. **Kraken, The Abyssal Warden**
7. **Ignis, The Ashen Seraph**
8. **Thalor, The Stormbringer**
9. **Malakor, The Plague Behemoth**
10. **Nyx, The Eclipse Queen**
11. **Draven, The Iron Juggernaut**
12. **Zephyr, The Tempest Titan**
13. **Orion, The Starbreaker**
14. **Bloodmoon, The Crimson Reaper**
15. **Chronos, The Time Shatterer**
16. **Hyperion, The Dawnforged**
17. **Leviathan, The Deep Terror**
18. **Nemesis, The Shadow Architect**
19. **Titanus, The World Ender**
20. **Omega, The Eternal Moon**

---

## 📱 Download & Install on Android

### Option 1: Install Directly as a PWA (No PC Needed)
1. Host this folder over HTTPS (e.g. GitHub Pages, Netlify, or Vercel).
2. Open the URL in **Chrome on Android**.
3. Tap **Install Android App** on the title screen (or Chrome menu → **Add to Home screen**).
4. Plays fullscreen & offline via `sw.js`!

### Option 2: Build a Native Android `.apk` via GitHub Actions
1. Push this repository to GitHub.
2. Go to the **Actions** tab → **Build Android APK** (`.github/workflows/build-apk.yml`).
3. Download the **`moon-archer-debug-apk`** (`app-debug.apk`) artifact and install it on your Android device.

### Option 3: Build Locally with Capacitor + Android Studio
```powershell
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Then in Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

---

## 📁 Project Structure

- `index.html` — Complete 3D game engine, 20-level boss rush, procedural textures, & Web Audio BGM
- `manifest.json` & `sw.js` — PWA manifest & offline service worker
- `icon-192.png` & `icon-512.png` — Android app icons
- `package.json` & `capacitor.config.json` — Capacitor Android wrapper config
- `.github/workflows/build-apk.yml` — Automated Android APK build workflow
