# Live Quest Game

Ek offline single-file HTML game — 2 se 4 players ke beech tap contest.

## Kaise chalao
`Live_Quest_Game.html` ko download karke Chrome ya Edge me double-click se kholo. Internet ki zaroorat nahi.

## Features
- 1 se 4 players: har player ka naam, picture (upload) aur colour — sab yaad rehta hai.
- **Target Mode** — fixed target (jaise 30) ya total ka 1/3 (total 90 → target 30); time unlimited, jo pehle target tak pahunche wahi winner.
- **Time Mode** — minutes + seconds ka countdown; time khatam hone par jyada points wala winner (barabar = tie).
- Panel par click/touch = +1 point; keyboard 1-4 se bhi tap; galti ke liye "−" button.
- Pause / Resume (Space), Exit.
- Winner ka grand announcement: confetti, winner ki picture, naam aur points.
- Phone landscape me ghumane par bhi poora game screen fit rehta hai (kuch cut nahi hota).

## Android app (APK)
`Live_Quest_Game.apk` — mobile me install hone wala app (WebView wrapper, offline chalta hai, min Android 7 / API 24).
Phone me install karna: file download karo → "Install unknown apps" allow karo → Install.
APK ka source: `android/` folder (AndroidManifest.xml + MainActivity.java).
APK ki signing key: `android/signing/livequest-signing.pem` (aage ke APK update isi key se sign honge, to app uninstall kiye bina update ho jayega).

## Desktop par install (Chrome / Edge)
GitHub Pages par ye ek web app (PWA) ki tarah chalta hai: https://law2ledger.github.io/Live_Quest_Game/

- Chrome me link kholo, address bar ke install icon par click karo (ya menu → "Install Live Quest Game…").
- App apni alag window me khulti hai, taskbar/Start menu me baaki apps ke saath aati hai.
- Pehli baar khulne ke baad offline bhi chalti hai (service worker cache).
- Setup screen par "Install app" button bhi aata hai jab browser install offer karta hai.

PWA files: `manifest.webmanifest`, `sw.js`, `icons/`.
