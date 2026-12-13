# Stride — Workout Tracker

A small, mobile-friendly workout tracker that runs as a static website. It includes presets for push-ups, bicep curls, squats, and walking, and lets you add custom strength or cardio exercises.

## Workout tracker

Open `index.html` in a browser. No installation, build step, or account is required.

- Log strength workouts with sets, reps, and optional weight. Matching exercises logged on the same date are grouped together, with combined rep totals and per-entry controls.
- Log cardio with duration and optional distance.
- Workout history opens on today's local date. Use **TODAY** to return to today and set the workout date, or change the date filters to view other days; export the shown records as a CSV file that opens in Excel.
- Add custom exercises, add notes, and remove entries from workout history.
- View your session count and cardio minutes for the current week.

## Calorie tracker

Open `calorie-tracker.html` in a browser or visit `/workout-tracker/calorie-tracker.html` on the GitHub Pages site.

- Calculate estimated TDEE using the Mifflin–St Jeor formula and set a weight-loss goal and deadline.
- Log food against a locally selected date, with previous/next-day arrows.
- See calories eaten, the adjusted daily budget, calories left, cumulative goal progress, and the recalculated average pace across the remaining days after a higher-calorie day.
- Export a goal-period CSV for Excel or copy one day's log for pasting into a spreadsheet.
- Existing calorie entries saved under `calorie-tracker-entries` in this browser are reused.

Both apps save data in browser local storage on the current device. Data is not synced or backed up online; clearing browser data or switching browsers/devices may remove or hide saved entries. The calorie and weight-loss calculations are estimates, not medical advice.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub Pages will publish `index.html` as the home page and `calorie-tracker.html` as a separate page.
