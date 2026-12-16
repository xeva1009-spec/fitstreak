# FitStreak — Fitness and Activity Tracker

A mobile-friendly, browser-based activity tracker built for the IAIB 2026 screening project.

## Features
- Add activity entries with date, activity, active minutes, and energy-after rating (1–5).
- Validate required fields, positive whole-number minutes, date validity, and future dates.
- Save records in browser localStorage so they remain after refresh on the same browser/device.
- View history newest first; edit and delete entries.
- Filter history by activity category and date range.
- Set a weekly active-minutes goal; dashboard shows last-7-days total, active days, progress, and remaining minutes.
- Activity-type chart for the last seven days.
- Smart alerts for three consecutive days without activity and remaining weekly goal minutes.
- Export history as CSV.

## Run locally
Open `index.html` in a browser. No installation, account, server, API key, or paid service is needed.

## Publish free with GitHub Pages
1. Create a **public** GitHub repository named `fitstreak`.
2. Upload `index.html` and `README.md` to the repository's root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish. The URL will look like `https://YOUR-USERNAME.github.io/fitstreak/`.
7. Open the URL on your phone and test add, edit, delete, filters, goal, alerts, and refresh.

## Tools used
- Acode (Android code editor)
- GitHub (source-code repository)
- GitHub Pages (free static hosting)
- HTML, CSS, and JavaScript (no external libraries)

## Data and privacy
Entries and the weekly goal are stored in localStorage in the browser on the device being used. They are not synced between devices or browsers. Use fictional/sample data for the project demonstration.
