# Workout Log

A dead simple workout log that works like a notes app. No exercise pickers, no forms.

- Tap **+ New session** and type your workout however you like, e.g. `Squats 4x8 @ 60kg`.
- The first line becomes the session's title in the list.
- Every session is dated (today by default, tap the date to change it).
- Past sessions are listed newest first, grouped by month, with search.
- **Copy a past session in** lets you repeat a program without retyping it.
- **Backup** downloads or restores all your sessions as a file.

Everything is saved on your device (browser local storage). Nothing is sent anywhere.

## Run it

It's plain HTML, CSS and JS with no build step. Open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
```

To put it on your phone, host the folder anywhere static (GitHub Pages, Netlify, Cloudflare Pages), open it in Safari or Chrome, and use **Add to Home Screen**. It then opens full screen and works offline.
