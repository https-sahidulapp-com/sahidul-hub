# Sahidul App — Version 1.0 prototype

Responsive, installable Progressive Web App (PWA) starter for attendance, maintenance work reports, photos, notes, and a mechanical tool reference library.

## Run locally
Because service workers require HTTPS or localhost, don't open `index.html` directly for offline testing.

With Python installed:
```bash
python -m http.server 8000
```
Open `http://localhost:8000` in a browser.

## Deploy to a website
Upload the contents of this folder to any static HTTPS host, such as GitHub Pages, Netlify, or your own HTTPS web hosting. Keep all files in the same directory.

## Install on Android
1. Open the deployed HTTPS website in Chrome.
2. Use the browser menu and choose **Install app** or **Add to Home screen**.
3. Open it from the home screen.

## Current features
- Bengali and English interface toggle
- Daily attendance with date, status, shift start/end, note
- Attendance CSV export
- Maintenance reports with problem, solution, tools/parts, status, images and work note
- Separate notebook
- Searchable starter mechanical tool reference cards
- Local browser storage and service-worker app-shell caching

## Important prototype limitations
- Data is saved in the current browser/device only. It does **not** yet sync between coworkers or devices.
- Local browser storage may be cleared by browser settings and has device storage limits. Export/back up important data.
- Image attachments are resized, but many large images can still fill browser storage.
- This is not an official attendance/payroll system.
- Tool cards use emoji illustrations as placeholders, not verified tool photos.
- Before workplace rollout, add authentication, role permissions, encrypted server storage, backup, shared sync and conflict handling (e.g. Firebase or Supabase), plus privacy approval from your workplace.
- For reliable cross-device offline sync, implement an outbox queue and explicit sync status after the backend is added.
