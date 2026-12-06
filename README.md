# Sign Connect — Created by Uday Charan

A Vite + React web app that can also be packaged as an Android app with Capacitor.

## Requirements
- Node.js 18+
- npm
- Android Studio (for Android build)
- Camera access; use HTTPS in deployment or localhost during development.

## Run website
```bash
npm install
npm run dev
```
Open the local URL printed by Vite. Allow camera permission.

## Build website
```bash
npm run build
```
The deployable website is generated in `dist/`. Deploy `dist/` to any static host that supports HTTPS.

## Build Android app
```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
In Android Studio, wait for Gradle sync, then run on a physical Android device. Camera permission prompts are handled by the browser/WebView; test on a real device.

## Current AI capability — read this
The live camera uses MediaPipe Hand Landmarker to extract 21 hand landmarks, then a deliberately small demo pose classifier recognizes:
- Open palm → HELLO
- Closed fist → HELP
- Index + middle fingers → THANK YOU

This is **not a complete sign-language translator**. These three pose labels are only a proof-of-concept. Real sign languages include movement, orientation, facial expression, grammar and regional variation. A production system needs a validated model trained and tested on consented, representative videos for each target sign language (for India, include the relevant sign-language community and Indian Sign Language experts). Do not present the demo as a medical/emergency service.

## Languages
The selector lists the 22 languages in the Eighth Schedule. The interface has initial translations for English, Telugu and Hindi; other languages currently fall back to English. Speech uses installed device/browser voices where available. To truly support every language, add professionally reviewed UI strings and integrate a translation provider or curated translation corpus. Browser voice availability varies by device.

## Privacy
Camera frames are processed locally in the browser using MediaPipe; this code does not upload camera video. The model and WASM files are downloaded from public CDNs on first use. For offline use, bundle these model assets locally and review the model's license.

## Project structure
- `src/App.jsx` — interface, camera, landmark inference, demo classifier, speech output
- `src/style.css` — responsive 3D glassmorphism styling
- `capacitor.config.json` — Android wrapper configuration
