# Flip 7 — Online Multiplayer

![Flip 7 Banner](assets/og-banner.png)

A browser-based, zero-backend **Flip 7** card game for **3–18 players**. Host a room, share the generated `?room=CODE` invite link with friends, and play live with 3D card animations, synthesized Web Audio sound effects, and reaction emojis.

**Live URL:** `https://flybyrhythmz.github.io/Flip-7/`

## Features
- **Complete 94-Card Deck:** Twelve `12`s down to one `1`, plus one `0`, Score Modifiers (`+2` to `+10`, `×2`), and Action cards (`Freeze`, `Flip Three`, `Second Chance`).
- **Real-Time P2P Multiplayer:** Uses PeerJS WebRTC so friends join directly via your invite link — no server setup required.
- **Smart AI Bots:** Fill seats instantly with bots for solo testing or smaller groups.
- **Audio & FX:** Synthesized Web Audio sound effects, optional background groove, 3D flip reveals, bust screen-shake, frost overlays, and Flip 7 confetti.
- **Installable PWA:** Includes `manifest.json`, icons, and Open Graph / Twitter preview banner for crisp link previews on WhatsApp, Discord, and X.

## Deploy to GitHub Pages (`github.io`)
1. Create a new public repository named **`Flip-7`** on GitHub (`https://github.com/new`).
2. Extract this zip into a folder and run:
   ```bash
   git init
   git add .
   git commit -m "Initial Flip 7 multiplayer release"
   git branch -M main
   git remote add origin https://github.com/flybyrhythmz/Flip-7.git
   git push -u origin main
   ```
3. In your repo on GitHub, open **Settings → Pages → Build and deployment → Source** and select **GitHub Actions** (the included `.github/workflows/pages.yml` deploys automatically).
4. Share `https://flybyrhythmz.github.io/Flip-7/` — when you click **Create Online Room**, copy the `?room=XXXXXX` link and send it to friends!
