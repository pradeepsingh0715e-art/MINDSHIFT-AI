# MINDSHIFT AI — Android-first MVP

## What this prototype includes
- Mobile-first, installable PWA interface
- Self-reflection questionnaire (not a clinical test)
- Suggested development focus based on transparent scoring
- Identity/qualities selection (up to three)
- Daily practice exercise
- Local reflection journal
- Basic progress tracking
- Offline caching through a service worker

## Run locally
Open `index.html` in a browser. For install/offline support, serve the folder over HTTPS (or localhost).

## Deploy
Upload all files in this folder to a GitHub repository and enable GitHub Pages, or deploy the folder as a static site on a hosting provider. HTTPS is required for PWA installation/service workers.

## Install on Android
1. Open the deployed HTTPS site in Chrome.
2. Tap Chrome's menu (⋮).
3. Choose **Install app** or **Add to Home screen**.
4. Launch MINDSHIFT AI from the home screen.

## Important architecture boundary
This is a functional front-end prototype, not yet a cloud-backed AI product. User entries are stored in the current browser using localStorage and are not synced across devices. Do not enter highly sensitive personal information. Before public production launch, add:
- Secure authentication and consent
- Encrypted server-side storage with deletion/export controls
- A backend API and AI provider integration (never expose API keys in the app)
- Abuse/safety handling and escalation guidance
- Accessibility, security, privacy and clinical review
- Clear distinction between self-development coaching and mental-health diagnosis/treatment

## Suggested next architecture
Android/PWA client → HTTPS backend API → authentication + database → assessment/scoring service → AI coaching service → progress analytics.
