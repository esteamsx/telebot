# Deploy the ES TEAMS bot on Heroku

The bot long-polls Telegram, so it runs as a **worker** dyno (the Procfile has no web process).
Worker dynos do not sleep and need no port or keep-alive pings.

## Deploy from GitHub
1. Create a Heroku app (stack **heroku-24**) and connect this repository.
2. Settings -> Config Vars: add the variables listed in `app.json` (at least `BOT_TOKEN`, `ES_TEAMS_API_KEY` and the six `FIREBASE_*`).
3. Deploy. Then Resources -> make sure the **worker** is on and there is no web dyno.

## CLI
```sh
heroku create --stack heroku-24
heroku config:set BOT_TOKEN=... ES_TEAMS_API_KEY=... PUPPETEER_SKIP_DOWNLOAD=true
git push heroku main
heroku ps:scale worker=1
heroku logs --tail
```

## Things to know
- **Memory:** Eco/Basic dynos have 512 MB (Standard-2X has 1 GB). The log prints `📊 Memory` every 10 minutes; Heroku
  shows `R14` / `R15` errors if the limit is exceeded.
- **Stop other copies** of the bot (old Render service, local PC) or Telegram returns 409 conflicts.
- **Web-to-PDF command** needs Chrome. Without it that one command replies "Failed to render". To enable it, add the
  buildpack `https://github.com/heroku/heroku-buildpack-chrome-for-testing` (before heroku/nodejs), set
  `PUPPETEER_EXECUTABLE_PATH` to the Chrome path it prints in the build log, and set `PUPPETEER_SKIP_DOWNLOAD` back to `false`.
  Chromium can use 200-400 MB, so this command needs the 1 GB dyno.
- **Files are not kept:** Heroku dynos restart about every 24 h and lose local files. Anything the bot saves only in
  local JSON files (premium list, antilink, etc.) resets on restart; data stored in Firestore is safe.
