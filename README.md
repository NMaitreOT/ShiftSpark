# Shift Spark
A phone-first, hot-pink/coral/orange personal productivity tracker. No build step, dependencies, accounts, analytics, external fonts, or network data transmission.

## Publish with GitHub Pages
1. Create a GitHub repository (for example `shift-spark`).
2. Upload `index.html` and this README to the repository root. Commit the files. Do not upload your exported records.
3. In the repository, open Settings > Pages. Under Build and deployment, select Deploy from a branch, choose `main` and `/ (root)`, and Save.
4. Open the Pages address GitHub provides after deployment. Bookmark it on your phone. You can add a home-screen shortcut from your browser's Share/menu options.

The app is static and needs no server or API keys. It is not an installable offline PWA; an internet connection may be needed to load the page. Records themselves are stored locally. Opening index.html directly may have browser-dependent local storage behavior; use the stable GitHub Pages URL for ongoing use.

## How it works
- Enter same-day clock times in four-digit 24-hour HHMM format (for example, `0700` and `1730`), without a colon. The previous HH:MM format is also accepted, so existing records and backups remain compatible.
- Net hours = (clock out - clock in - unpaid lunch minutes) / 60. Lunch defaults to 30 and can be changed for an individual day.
- Target units = net hours * 1.8. Targets are not rounded up; display values use up to two decimals while calculations retain precision.
- Enter credited units manually. This is an employer productivity tracker, not a Medicare billing calculator.
- Overall units/hour = total credited units / total net hours, not an average of daily rates.
- Daily, Sunday-start weekly, calendar-month, and January-December annual views include only saved work entries. PTO and nonworking records are excluded from productivity calculations.
- Monday, Wednesday, Thursday, Friday are visual schedule hints only. They never generate records or zero-productivity days. Any date can be a work day.
- Optional refusals and unavailable counts can remain blank. Blank is not a verified zero. Totals include entered counts only. Counts that exceed scheduled trigger a confirmation rather than assuming the categories cannot overlap.
- Previous-period comparisons use complete selected calendar periods, not matched elapsed portions. A partial current period can be misleading; the app labels this.
- Save on an existing date to edit it. Tap a calendar day or a date in the entries table to load it.

## Data and backups
Records are stored in localStorage under `shift-spark-v1`, scoped to your browser profile and site origin. No sync. Clearing site data, private browsing, changing browser/device, or changing the site origin can lose access. Other scripts hosted on the same origin may be able to read localStorage; use a trusted personal repository/account. Data is not encrypted by the app. Do not enter patient identifiers or protected health information.

Download JSON regularly and store it somewhere private. JSON restores records, merging dates and replacing matching dates after confirmation. CSV exports all saved entries for analysis but cannot be imported. Export a JSON backup before importing. The backup timestamp records a download attempt, not proof the file was retained. Local storage is not a substitute for backups. Multiple simultaneous tabs are discouraged; the app blocks editing when it detects another tab changing the records.

## Suggested acceptance checks before relying on it
- A 0700-1730 shift with 30 minutes lunch should show 10 net hours and a 18-unit target.
- A 0700-1230 shift with 30 minutes lunch should show 5 net hours and an 9-unit target.
- Save two different shifts; confirm aggregate units/hour uses combined units and combined hours.
- Refresh and verify persistence; export JSON, delete a test entry, and restore it.
- Verify Sunday week boundaries, December/January navigation, PTO exclusion, and a Saturday work entry.
- Test on your actual phone/browser before using for ongoing records.

## Limitations
No authentication, encryption, cloud sync, overnight shifts, split shifts, or automatic clinical billing calculations. No patient-level records. No institution affiliation. Not an official timekeeping/payroll system. Device clock determines the initial date. Numeric counts have no institution-specific upper limits.

## Updating an existing GitHub Pages deployment
Download a JSON backup first. Replace `index.html` in the same repository and location, then commit the change. Keep the same Pages URL and browser to retain access to local records. Refresh after Pages finishes deploying. If the old placeholders remain, close and reopen the page or refresh again; do not clear site data. The updated fields accept both `0700` and `07:00`. Four digits are required when omitting the colon (use `0700`, not `700`).

## Updated 18-unit average goal
The primary metric in every view is total credited units / total net worked hours * 10, with a goal of 18 units per 10-hour equivalent. This replaces the former 1.75-unit/hour target with 1.8 units/hour. All historical entries are recalculated without modifying their saved hours or units. A 5-hour shift with 9 units and a 10-hour shift with 18 units both meet the goal. Combined averages use total units and hours, not an unweighted mean of daily averages. The shortfall is for hours already logged, not a forecast for unlogged future shifts. Targets and comparisons use full precision; displayed numbers are rounded to two decimals.
