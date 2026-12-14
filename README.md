# Srijan App Hub

One page listing all of Srijan's live apps and websites.

Live site: https://srijan-app-hub.vercel.app

- `index.html` – the hub page (plain HTML/CSS/JS)
- `apps.json` – the app list. Add a new app by adding an entry here; Vercel redeploys on every push.

Entry format:
```json
{"name":"App name","url":"https://...","cat":"AI & Agents","desc":"What it does","alts":["https://older-version..."]}
```
