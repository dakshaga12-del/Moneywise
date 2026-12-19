# MoneyWise – Pocket Money & Savings Tracker

IAIB 2026 project. MoneyWise helps students record the pocket money they receive and the money they spend, see where it goes in live charts, and work out how much to save each day to reach a savings goal by a chosen date.

- **Live app:** `PASTE-YOUR-LIVE-LINK-HERE`
- **Demo video (2–3 min):** `PASTE-YOUR-VIDEO-LINK-HERE`

The whole app is one file, `index.html`, with the CSS and JavaScript embedded. There is no login, no sign-up, no server and no build step. Data is saved in the browser's `localStorage`, so it is still there after a refresh or when the browser is reopened.

## Who it helps

School and college students who get pocket money and want to understand why it disappears quickly, and who are saving for something specific, for example a pair of headphones.

## Screenshots

| Dashboard (phone) | Charts (phone) | Goals (phone) |
|---|---|---|
| ![Dashboard on a phone](screenshots/1-phone-dashboard.png) | ![Charts on a phone](screenshots/2-phone-charts.png) | ![Goals on a phone](screenshots/3-phone-goals.png) |

| Validation (phone) | History filter (phone) |
|---|---|
| ![Validation errors on the add form](screenshots/4-phone-add-validation.png) | ![Filtered history](screenshots/5-phone-history-filter.png) |

Laptop view:

![Dashboard on a laptop](screenshots/6-desktop-dashboard.png)

## Features

### The six required features

| # | Feature | How it works |
|---|---------|--------------|
| F1 | Add an entry | Form with date, money in/out, category, amount (₹) and an optional note. Blank fields, zero or negative amounts, non-numbers, more than 2 decimals, impossible dates (such as 31 Feb) and future dates are rejected with a message next to the field. |
| F2 | Saved history | Every record is listed newest first and stored in `localStorage`, so it survives refresh and reopening the browser. |
| F3 | Edit and delete | Each record has Edit (a pre-filled dialog with the same validation) and Delete (with a confirmation). Totals, charts, goal progress and alerts update immediately. |
| F4 | Filter / search | Search box (note, category, amount) plus filters for type, category and a date range. Filters combine, and a summary shows "X of Y records" with in / out / net totals for what is shown. |
| F5 | Goal and dashboard | Smart goals with a name, target amount and target date. The dashboard shows total received, total spent, current balance, spent this week, several charts and goal sliders. |
| F6 | Smart alerts | Alerts are recalculated from the data every time anything changes (see below). |

### Smart alerts

- **Daily saving needed (uses dates):** `Save ₹50 a day to reach your goal in 20 days.` It is `ceil(amount still needed / days left)`. It also handles "goal reached", "goal date is today" and "goal date has passed".
- **Category share:** `Snacks are 45% of your spending.` It is worked out from the recorded expenses and turns amber when one category is above 40%.
- **Inactivity (uses dates):** shown when nothing has been logged for 3 or more days.
- **Overspending:** shown when the balance is negative.
- **Budget warnings:** at 80% and 100% of the monthly budget.

"This week" means the last 7 days, including today and the 6 days before it.

### Charts

All charts are drawn by the app as inline SVG and CSS, with hover and tap tooltips:

- Balance trend line (7, 30 or 90 days)
- Spending by category as a donut, a pie or horizontal bars (tap a category to see its entries in History)
- Money flow bars: received, spent and balance left
- Money in vs out per day (7 or 14 days)

### Smart goals

- Add up to 8 goals, with quick ideas such as headphones, phone or bicycle.
- Each goal has a slider that moves whenever money comes in or goes out. It shows how much is saved, how much is left, the days remaining, the amount to save per day, and the date you would reach the goal at your recent pace.
- The balance fills goals in order of deadline, so the soonest goal is funded first.

### Bonus features

- Monthly spending budget with a progress ring and warnings
- No-spend streak
- Money coach messages that change with your data, XP levels and 10 achievement badges
- Goal milestone notifications at 25%, 50% and 75%, and confetti when a goal is reached
- "Sample data" button that loads fictional data, and "Clear all" to reset

### Other details

- Black and gold interface, mobile-first, checked at 360px wide. A bottom tab bar on phones; dashboard, goals, add form and history are shown together on laptops.
- Indian number formatting, for example ₹1,25,000.
- Accessible: labelled inputs, keyboard-friendly dialogs, error messages linked to fields, and money in/out is shown with signs and labels, not only colour.
- Dates are handled as local dates, so IST dates never shift by a day.
- Corrupted or blocked browser storage does not crash the app.

## How it was checked

An automated browser test (Chromium) ran 40 checks on the final file: validation of blank, negative, zero, non-numeric, over-precise, huge, impossible and future values; adding, editing and deleting records; persistence after reload; search and filters; goals and sliders; every alert, including goal reached, goal date passed, inactivity and overspending; chart drawing; clearing all data; and recovery from corrupted storage. It also confirmed that the page does not scroll sideways at phone or laptop width.

## Run it

Open `index.html` in any modern browser. It needs no install and no internet connection.

To serve it from a folder instead, run `python3 -m http.server 8000` and open `http://localhost:8000`.

## Deploy with GitHub Pages

1. Put `index.html`, `README.md`, `source-code.txt` and the `screenshots` folder in the root of a public repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. After about a minute the app is live at `https://<your-username>.github.io/<repository-name>/`.
5. Open that link in a private/incognito window to confirm that no login is needed.

## Files

```
index.html        the complete app (HTML + CSS + JavaScript in one file)
README.md         this file
source-code.txt   the full source of index.html as plain text
screenshots/      images used in this README
```

## Tools and libraries used

- **Languages:** HTML, CSS and plain JavaScript. No framework, no external libraries, no CDN and no network requests.
- **Charts:** drawn by hand with inline SVG and CSS.
- **Storage:** browser `localStorage`.
- **AI tools:** Claude (Anthropic) was used to write and test the code. ADD-ANY-OTHER-AI-TOOL-OR-APP-BUILDER-YOU-USED
- **Testing:** Playwright with Chromium, for the automated browser checks.
- **Hosting:** GitHub Pages.

## Data and privacy

All data stays in your own browser and is never sent anywhere. The sample data is fictional. The project contains no passwords, API keys or other secrets.
