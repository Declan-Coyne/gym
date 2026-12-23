# myGym

Personal workout tracker for iPhone, installed with Sideloadly. No server and no account:
all data (workouts, photos, videos) is stored on the phone.

## Install

1. On GitHub, open **Releases → myGym for iPhone** and download `myGym.ipa`.
   (Built automatically by GitHub Actions on a Mac. If it's missing: **Actions → Build iOS app → Run workflow**.)
2. Open Sideloadly on your computer, plug in the iPhone, drop in `myGym.ipa`, sign in with your Apple ID, and click Start.
3. On the iPhone, trust your developer profile: **Settings → General → VPN & Device Management**.

With a free Apple ID, apps expire after 7 days. Turn on Sideloadly's auto-refresh, or re-sideload the same `.ipa`
over the top. Reinstalling over the top keeps your data; **deleting the app deletes your data**.

## Updates (no reinstalling)

Every push to `main` that changes `www/` is published by GitHub Actions to the `updates` branch as a zip,
plus `version.json` with its version, date and SHA-256 checksum.
When you open myGym with internet (or come back to it after an hour), it checks `version.json`. Any newer version downloads
in the background, and the updater verifies the checksum before unpacking it. The new version installs the next time you close or switch away from the app.
With no internet it runs the last version it downloaded. If a new version fails to start, the app rolls back by itself.

Versions work like Minecraft's, `1.feature.fix`: for a new feature, raise `www/version.txt` (`1.0` → `1.1`) in the same commit and the last
number restarts at 0. Any other change to `www/` raises the last number by itself.

**Settings → App** shows the version you're running, where it's running from (the installed app or a downloaded update)
and when it last checked. It has **Check for updates** and, once an update is downloaded, **Restart now**.

You only need a new `.ipa` from Sideloadly when the native shell changes (`package.json`, `capacitor.config.json`,
the app icon). That's rare, and GitHub Actions rebuilds the `.ipa` for you when it happens.

## Settings

More → **Settings**: units (exercise weights kg/lb, body weight kg/lb, measurements cm/in), rest timer length,
beep and vibration, default bar weights, theme, Claude API key and model, backup/restore/delete, and app version and updates.
Each exercise can also have its own kg/lb unit (on the exercise page). Past sets keep the unit they were logged in and are converted for charts, records and totals.

## AI planner (Claude API key)

More → Settings → **Claude API key**. Paste a key from console.anthropic.com → API Keys.
The key is saved only on the phone and sent only to Anthropic. Each suggestion costs a few cents.
Set a monthly spend limit in the Console. When the key expires, paste a new one in the same place.

## Backups

Settings → **Back up data** opens the share sheet. Save the file to Files or iCloud. It includes your records and photos, but not videos.
Settings → **Restore backup** loads a backup and replaces everything on the phone.

## What's in it

Bottom bar: **Home · Workouts · ＋ (quick actions) · Stats · More**. Theme: System / Light / Dark.

- **Gyms**: several gyms, one ★ main, equipment per gym, busyness heatmap per gym.
- **Workouts**: plan, repeat, or log after the fact. Last time's sets, reps and weight are filled in for you.
- **Live mode**: tap off sets as you go, rest timer with a beep, screen stays awake, plate calculator, swap an exercise, how-to.
- **Exercises**: muscles, equipment, notes, photos/videos, YouTube how-to, PRs, estimated 1-rep max, history.
- **Body weight, progress photos (side-by-side compare), measurements**, under Stats → Progress.
- **Insights**: calendar, workouts per week, quietest gym times, sets per muscle, neglected muscles.
- **Goals**: plain goals, or ones tracked from body weight, an exercise's heaviest set / estimated 1RM, or a number you log.
  Progress bar with a marker for where you'd be by now, a status (on track / behind / off track / target reached), weekly check-ins
  with a rating and notes, and a "check-in due" reminder badge. A chart of your progress against the plan and where your pace leads,
  plus what it takes per week to hit the target date (next weight to lift, or rough daily calories for body weight). The AI planner sees status and recent check-in notes.
- **Training summary**: Claude reviews every workout, measurement and goal from the last N days/weeks/months or any date range. Uses the API key,
  or shares the same data to the Claude app. Both AI pages show exactly what is sent. Default model: Claude Sonnet.
- **Apple Health**: through two shortcuts in Apple's Shortcuts app (set up under More → Apple Health). Direct HealthKit access needs an
  entitlement that sideloading with a free Apple ID is reported to drop.
- **AI plan**: built from time available, target muscles, recent workouts, goals and the gym's equipment.

## Layout

- `www/`: the app itself (HTML/CSS/JS). This is what in-app updates replace.
- `capacitor.config.json`, `package.json`: the native iOS shell (Capacitor). The Xcode project is generated in CI.
- `resources/icon-1024.png`: app icon.
- `.github/workflows/`: `ios-build.yml` builds the `.ipa`; `publish-update.yml` publishes in-app updates.

To try the app on a computer: `python -m http.server 3000 -d www` and open http://localhost:3000.
