# MoneyTalks

**MoneyTalks — Make it to the end of the month!**

[Leer en español](README.md)

MoneyTalks is a lightweight, offline-first Android application built with Kotlin and Jetpack Compose for fast daily expense tracking and cycle-based budget management.

## Download

Download the latest APK from the [Releases](../../releases) section of this repository.

No source code is published in this repository; it is used solely for distributing compiled builds and tracking updates.

## Features

### Fast Expense Entry
- Opens directly with focus on the numeric input field and a strictly numeric keyboard.
- Thumb-friendly layout placing the input field, tall cumulative quick-add buttons (`+200`, `+500`, `+1,000`, `+2,000`, `+2,500`, `+5,000`, `+10,000`, `+20,000`), and the confirm button at the bottom of the screen.
- Default category preselected for single-tap logging, with an optional short note field.

### Budget Cycles and Waiting Vault
- Manual budget cycles designed for irregular or split income dates rather than rigid calendar months.
- Interactive segmented progress bar showing the exact share allocated to each category in real time.
- 1% precision sliders capped automatically at 100% total allocation, displaying both percentages and currency amounts.
- Waiting Vault to hold early payments for the next cycle without contaminating the active cycle's budget.
- Automatic rollover of any positive leftover balance plus the Waiting Vault into the next cycle when closing the current one.

### Purchase History and 90-Day Compaction
- Top summary card displaying spent vs. budgeted amounts and percentage consumed per category for the active cycle, with color-coded status bars (green below 75%, orange from 75% to 99%, red at 100% or above; savings categories do not trigger red alerts).
- Quick filters (`Cycle`, `Today`, `7 days`) and a native visual date-range calendar picker.
- Tap any recent expense to edit its amount, category, or note, or to delete it.
- Automatic compaction of expenses older than 90 days into lightweight monthly summaries inside the `Archive (+90d)` tab, keeping storage minimal while preserving category totals and transaction counts.

### Custom Categories
- Create, edit, and safely remove categories from Settings.
- Custom names up to 50 characters with a live character counter.
- 18 color variants across red, blue, green, orange, purple, and neutral palettes.
- Option to mark a category as savings or investment.
- Soft deletion preserves historical records and archived summaries while freeing the category's budget percentage.

### Appearance, Language, and Backups
- Instant Dark Mode toggle stored locally.
- Dynamic bilingual interface (Spanish and English) with instant switching and no Activity restart; tapping the already active language triggers a subtle shake feedback animation.
- Full offline local storage using Android SQLite (no internet connection required, no account, no ads).
- Full JSON export and import that restores the entire application state identically (settings, theme, language, active and deleted categories, cycles, allocations, Waiting Vault, expenses, and compacted archives).

## Screenshots

![Quick Add](docs/screenshots/quick-add.png)
![Quick Add](docs/screenshots/quick-add0.png)
![History](docs/screenshots/history.png)
![Budget](docs/screenshots/budget.png)
![Settings](docs/screenshots/settings.png)

## Support

If you find MoneyTalks useful and want to support its development, you can buy me a coffee on Ko-fi:

[https://ko-fi.com/deluxoss](https://ko-fi.com/deluxoss)
