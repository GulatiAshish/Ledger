# Ledger

*by Ashish Gulati*

A daily expense tracker that runs entirely in your browser. No account, no server, no sync — your data stays on your device.

Install it to your Android home screen and it behaves like a native app: opens instantly, works with no signal, and records expenses offline.

---

## Features

**Fast entry**
- Type it however you'd say it — `swiggy dinner 480`, `yesterday 2000 rent`, `1.2k ola airport`. Amount, category and date are parsed out of the text.
- A numeric keypad as an alternative to typing.
- One-tap repeat for anything you've logged before, ordered by time of day — breakfast chips in the morning, dinner at night.
- Leave the amount off a familiar item and it uses your usual amount for it.
- Optional payment method — add `upi`, `cash` or `card` to the text, or tap it. The last one used is remembered.
- A gentle "yesterday has nothing logged" prompt instead of a streak counter, so missing a day doesn't feel like failing.
- Automatic categorisation from ~250 keywords, which learns from your corrections.
- Warns before saving if an amount looks like a typo or a duplicate.

**Today**
- A daily allowance worked out from your income, savings goal and fixed costs, shown as a range: a target and a ceiling.
- Overspend is spread across the rest of the month, so one heavy day doesn't wreck the plan. Underspend is shown as money ahead of plan, not added to tomorrow's allowance.
- A month-by-day calendar coloured by whether each day landed under, near or over its allowance.
- Tap the card to change your savings percentage. The split — saved, committed, left to spend, per day — updates as you type.

**Analysis**
- Interactive chart with `1M / 3M / 6M / 1Y / ALL` ranges, four metrics, and a smoothed trend line. Drag across it to read any point.
- "Everyday only" toggle on the chart hides rent, bills and other fixed costs so day-to-day spending is readable.
- Month-on-month variance breakdown showing which categories drove a change. The current month is compared with the same number of days of the previous one, not the whole month.
- How you pay — the UPI / cash / card split over the last 90 days.
- Calendar heatmap of daily spending. Tap a day to backfill it.
- Category drift over six months, spending concentration, transaction-size distribution, and outlier detection.
- Months before you started logging are left out of comparisons and projections rather than treated as cheap months.

**Commitments**
- Detects recurring payments automatically — no setup, no manual subscription list.
- Add a commitment yourself — rent, an SIP, an annual premium — weekly, monthly, quarterly or yearly. When you log the payment it's matched to it, so it's never counted twice.
- Categories can be marked as fixed costs (rent, bills, utilities and subscriptions by default). These are set aside before the daily allowance and never flagged as unusual.
- Rolling 30 / 90-day forward view of what's due and when.
- Flags price increases on recurring charges, and payments that have stopped arriving.
- Annual cost of every commitment and repeated habit.

**Income (optional)**
- Add take-home income and a savings goal (20% by default) to get savings rate, the daily allowance, and every category as a share of income.
- Income is credited on the 1st and carries forward month to month until you change it. A change applies from the month you pick (this month by default), and earlier months keep what they earned. One-off months (a bonus, a gap) can be set separately.
- **Saved, month by month** — a table of income, spent, saved and savings rate for every month, grouped by year with subtotals and an all-time total. Past years fold into one row, so it stays short after years of use.
- Projects annual savings from your recent pace, as a range rather than a single number.
- Shows what trimming each category by 10% would be worth over a year.

**Split**
- Share a bill with a friend when one of you pays for both. Enter the total, their part and yours, each with an optional note. Any two amounts decide the third, and a bill that doesn't add up says by how much and offers a one-tap fix.
- Your part goes in your log automatically and stays in step: edit or delete the bill and the log entry follows.
- A running balance per friend, a net figure for each day, and settle up for full or partial payments.
- Your friend's name is remembered; the last one you split with is picked by default.
- Amounts are handled in whole paise, so balances never drift by a rounding error.

**Data**
- Works fully offline after the first load.
- Search every month at once by description, category or payment method.
- Auto, light or dark theme, following the phone by default, with four accent colours.
- One-tap backup to Google Drive via the Android share sheet, plus JSON and CSV export. Backups include your income settings, commitments and shared bills.
- Read-only viewer for opening a backup on a laptop.

---

## Install

1. Open **https://gulatiashish.github.io/Ledger/** in Chrome on Android → menu → **Install app**.
2. Launch from the home-screen icon, then go to **More → Persistent storage → Request**.

Step 2 stops Chrome evicting your data under storage pressure. Installed apps are almost always granted it.

Long-press the app icon for shortcuts to Add, Log and Trends. Drag **Add expense** onto your home screen for a one-tap entry icon. Ledger also appears in Android's share sheet — share the text of a payment SMS and it arrives pre-filled.

---

## Privacy

Everything is stored locally in IndexedDB. There is no backend, no analytics, no telemetry, and no third-party requests of any kind — the fonts are self-hosted and the charts are drawn in the browser. Searching the source for `http` returns nothing.

The trade-off is that **there is no cloud backup**. Until you export, your phone holds the only copy.

Use **More → Back up to Drive** rather than *Export*. Export writes to the phone's downloads folder, which is lost with the phone; Back up to Drive sends the file off the device. The app reminds you if it has been more than two weeks.

Your data survives: reinstalling from the same URL, renaming the repo, and moving to a new phone (install, then **More → Import**).

Your data is lost by: clearing Chrome's site data, uninstalling on some Android versions, changing your GitHub username, or moving to a custom domain — the last two change the origin, and IndexedDB is scoped to it.

Note that all project sites under one `github.io` account share a single origin, so anything else you host there can read this app's storage. Fine for a personal account; don't host untrusted code alongside it.

---

## How it works

**No build step and no dependencies.** One HTML file with inline CSS and JS, a service worker, three self-hosted `.woff2` fonts, and some PNGs. Charts are hand-written SVG. The whole install is about 200 KB.

**Storage** is IndexedDB with a schema shaped deliberately like SQL, so it ports without a migration:

```sql
CREATE TABLE expenses (
  id          TEXT PRIMARY KEY,      -- client-generated uuid
  amount      REAL NOT NULL CHECK (amount > 0),
  spent_on    DATE NOT NULL,         -- local YYYY-MM-DD, never a timestamp
  category_id TEXT NOT NULL REFERENCES categories(id),
  description TEXT,
  created_at  TIMESTAMPTZ NOT NULL,
  updated_at  TIMESTAMPTZ NOT NULL,  -- last-write-wins key for any future sync
  deleted_at  TIMESTAMPTZ            -- soft delete, so deletions can replicate
);
```

Two choices worth noting: `spent_on` is a bare date, not a timestamp, because timezone bugs in expense apps almost always trace back to storing `NOW()` and rendering it elsewhere. And deletes are soft, because a hard delete can't replicate — the other side has no way to learn a row disappeared.

**Offline** is cache-first, not network-first. Network-first is fine when you're fully offline (the fetch fails fast), but on weak signal it can hang for tens of seconds — meaning the app would open slower on a bad connection than on none at all. Cache-first opens instantly in every condition and picks up a new deploy on the following launch.

**Categorisation** is a weighted bag-of-words vote: seed keywords provide the cold start, and every manual correction adds weighted votes for the words in that description. It only learns from confirmed choices, never its own guesses.

**Recurring detection** groups entries by description signature, takes the median gap, and matches it against weekly through yearly cadences. It also requires the gaps to be regular, not just the right size on average, and asks for more occurrences at shorter cadences, so a daily habit isn't mistaken for a subscription.

**The daily allowance** is the lower of two rates: what's left spread evenly over the month, and what's left spread over the days remaining. Taking the lower one means saving early doesn't turn into a large "free" allowance at month-end. The figure is shown as a range, because research on budgeting apps found that a single precise remaining-budget number tends to increase spending.

**Statistics** are robust rather than naive. Spending is strongly right-skewed, so the app reports medians with the mean beside them, and detects outliers on the log of the amount with median ± MAD rather than mean ± standard deviation — the mean and SD are themselves distorted by the outliers you're looking for.

`DESIGN.md` covers the reasoning behind the interface and analytics in more depth.

---

## Development

Edit `index.html` directly — there is nothing to compile.

**After any change, bump the cache version in `sw.js`:**

```js
const CACHE = 'ledger-v22';   // → 'ledger-v23'
```

Without this the phone keeps serving the old copy. The new version appears on the *second* launch after deploying — that's the deliberate cost of cache-first loading.

The source carries `FUTURE —` comments at the places they concern, covering schema migrations, encryption at rest, two-way sync, and other extensions.

**Checks:**

```bash
npx eslint index.html      # after extracting the <script> block
```

The repo has no test runner wired up; the property suite used during development covers date arithmetic, quantiles, and cross-view invariants.

---

## Roadmap

- Separate logging mode for periodic entries — investments, EMIs, premiums — recorded monthly rather than daily.
- Postgres replica with real two-way sync, once the schema has settled.
- Native Android build reusing the same schema in Room.

---

## License

**Copyright © 2026 Ashish Gulati. All rights reserved.**

The source is public to read, not to reuse. You may use the app at the address above for your own expenses. Copying, hosting, modifying, redesigning or redistributing it — in whole or in part — requires my prior written permission. To ask, contact me through [GitHub](https://github.com/GulatiAshish).

See [`LICENSE`](LICENSE) for the full terms. Versions before 1.1.1 were released under Apache 2.0.
