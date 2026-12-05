# Tworkout

A simple, clear workout log. No exercise pickers: you type your own exercises.

- Tap **+ New workout**. It's dated today (tap the date to change it).
- Give the day a name if you like, e.g. `Leg day`.
- Type each exercise name, then fill in reps and weight for each set. Every exercise starts with 3 sets; use **-** and **+** to change that.
- **+ Add exercise** adds another one.
- Hold an exercise (or grab the dots next to its number) and drag to move it up or down.
- Each exercise has a switch for what to log: **Reps + weight** (squats), **Reps only** (banded crab walks, e.g. `20 steps`) or **Time** (e.g. `30s` on the rower, `1 min` back extension hold).
- **Repeat a past workout** copies a previous day's exercises and sets, with last time's numbers shown in grey as a target.
- Past workouts are listed newest first, grouped by month, with search.
- **Backup** saves all your workouts as a file. On a phone it opens the share sheet so you can **Save to Files** (iCloud Drive). A reminder appears when workouts haven't been backed up for a few days. **Restore from backup** brings them back.

> On iPhone, deleting the home screen icon also deletes the workouts saved in it. Back up first.

Everything is saved on your device (browser local storage). Nothing is sent anywhere.

## Run it

It's plain HTML, CSS and JS with no build step. Open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
```

To put it on your phone, host the folder anywhere static (GitHub Pages, Netlify, Cloudflare Pages), open it in Safari or Chrome, and use **Add to Home Screen**. It then opens full screen and works offline.
