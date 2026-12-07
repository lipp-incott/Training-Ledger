# Training Ledger

A personal workout log: start a workout, log sets, track muscles worked, PRs and weekly streaks.

## What's in here

| Path | What it is |
|---|---|
| `index.html` | The whole app, including the 876-exercise library (names, muscles, equipment, how-to steps) |
| `ex/p0.json` – `ex/p8.json` | Library pictures. Each exercise has two frames that the app flips between as a demo animation |
| `gv/*.jpg` | Illustrated photos for common lifts (bench, squat, lat pulldown, etc.) |

Keep the folders next to `index.html` with these exact names.

## Hosting on GitHub Pages

1. Upload everything in this folder to the repo root.
2. Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
3. Open the Pages URL it gives you.

## Notes

- **Demo videos:** the "Watch demo" button opens a YouTube search for that exercise's form, so it needs an internet connection. The animated demos come from the two-frame pictures in `ex/`.
- **Saving:** on GitHub Pages, workouts are saved in that browser only. Use Settings → Backup to export a file, and Restore to load it on another device. Account sync and the feedback button only work in the claude.ai version.
