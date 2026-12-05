# firefish-dashboard-unofficial

> An unofficial, self-hosted single-file dashboard for the [Firefish](https://firefish.io) Bitcoin lending platform.

Track your active and closed loans, monitor LTV ratios and collateral health, analyse break-even prices, and get a full overview of upcoming maturities — all in one portable file with no build step, no backend and no database.

**This project is not affiliated with or endorsed by Firefish.**

<details>
<summary>&#9728;&#65039; <strong>All screenshots in light mode</strong></summary>
<br>

<table>
<tr>
<td align="center" width="50%"><strong>Overview</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_uebersicht.png" width="100%"></td>
<td align="center" width="50%"><strong>My Loans</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_meine-kredite.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>New Loan</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_kredit-hinzufuegen.png" width="100%"></td>
<td align="center" width="50%"><strong>Portfolio</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_portfolio.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Charts</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_diagramme.png" width="100%"></td>
<td align="center" width="50%"><strong>Statistics</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_statistiken.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Roll-Overs</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_roll-overs.png" width="100%"></td>
<td align="center" width="50%"><strong>Timeline</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_timeline.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Stress Test</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_stress-test.png" width="100%"></td>
<td align="center" width="50%"><strong>Tools</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_tools.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Calendar</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_kalender.png" width="100%"></td>
<td align="center" width="50%"><strong>Settings</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_einstellungen.png" width="100%"></td>
</tr>
</table>

</details>

<details>
<summary>&#127769; <strong>All screenshots in dark mode</strong></summary>
<br>

<table>
<tr>
<td align="center" width="50%"><strong>Overview</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_uebersicht_dark.png" width="100%"></td>
<td align="center" width="50%"><strong>My Loans</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_meine-kredite_dark.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>New Loan</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_kredit-hinzufuegen_dark.png" width="100%"></td>
<td align="center" width="50%"><strong>Portfolio</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_portfolio_dark.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Charts</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_diagramme_dark.png" width="100%"></td>
<td align="center" width="50%"><strong>Statistics</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_statistiken_dark.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Roll-Overs</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_roll-overs_dark.png" width="100%"></td>
<td align="center" width="50%"><strong>Timeline</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_timeline_dark.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Stress Test</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_stress-test_dark.png" width="100%"></td>
<td align="center" width="50%"><strong>Tools</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_tools_dark.png" width="100%"></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Calendar</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_kalender_dark.png" width="100%"></td>
<td align="center" width="50%"><strong>Settings</strong><br><img src="https://raw.githubusercontent.com/thesatoshivan/firefish-dashboard-unofficial/main/Screenshots/screenshot_einstellungen_dark.png" width="100%"></td>
</tr>
</table>

</details>

<sub>All loans shown in these screenshots are fictional and for demonstration purposes only.</sub>

---

## Features

- **Loan overview** — track all active, closed and liquidated loans with full details (amount, rate, term, collateral, status), as cards or as a sortable table, each with a menu for editing, topping up, duplicating, rolling over and deleting
- **Cost preview** — both loan forms show the due amount, the fee, the collateral and the total bitcoin needed while you type, before anything is saved
- **LTV monitoring** — real-time LTV per loan with configurable MC1/MC2/MC3 thresholds, Firefish's fixed 95 % liquidation level and colour-coded alerts
- **Header stats bar** — active loans, next maturity, open debt in fiat and BTC, pledged collateral and its value, distance to the next margin call, portfolio break-even and the BTC 24 h change, each with a detailed tooltip. Except on phones the bar stays within reach: scrolling down slides it away, scrolling back up brings it straight back
- **Alarm banner** — a margin-call warning that stays visible on every tab and names the affected loans
- **Collateral health** — portfolio-level collateral value, coverage ratio, margin call price and open debt in BTC
- **Break-even analysis** — calculates the BTC price at which a loan becomes profitable and how far today's price is from it in percent, with automatic historical BTC price lookup and break-even average / weighted break-even statistics
- **Upcoming maturities** — countdown to due dates with a configurable alert window, a cumulative debt card for eight time windows from 7 days to 2 years, and a warning when several loans fall due close together
- **Calendar & timeline** — a month calendar of due dates, and a timeline in which every row is a roll-over chain or a single loan, with a chain's members side by side; the timeline also charts what falls due per month over the next 25 months and marks where a loan taken out today would mature for each available term
- **Tax overview** — interest and fees summed per calendar year, with a toggle between counting interest in the year it is paid or spreading it pro rata over the days the loan ran, a per-loan breakdown, optional per-year exchange rates, projected-vs-final marking, every liquidation with its proceeds and a CSV export per year
- **Liquidity plan** — a forward schedule of every upcoming maturity set against your cold-storage reserve, with a running "reserve after" column, a warning at the first maturity the reserve can no longer cover, a per-month summary and a CSV export
- **Data check** — a read-only pass over every loan that flags problems by severity (duplicate IDs, LTV above the liquidation threshold, missing data, a loan past due but still active, a liquidated loan with nothing returned), each finding linking straight to the loan
- **Bilingual interface** — the whole interface switches between German and English; the loan data, CSV columns and field names stay language-independent, so a file reads the same whatever language the screen is in
- **Multi-currency support** — USD, EUR, CHF, CZK, PLN, USDC and USDT, plus bitcoin and sats as display units. Live rates from CoinGecko; the three shown in the header can also be typed in by hand
- **Main currency** — choose which of your enabled currencies is the primary one; every figure, chart axis and calculator then reads in that currency
- **Roll-over chains** — start a roll-over from the loan it continues, or from its chain, with the figures already filled in, link loans into chains, and analyse them in a dedicated Roll-Overs tab with effective annual rates and a verdict on whether each chain has paid off
- **Built-in tools** — calculators for before, during and after a loan (maximum loan amount, required collateral, paying off every open loan at once, LTV and margin-call prices, break-even hold-vs-sell, collateral top-up, extension scenarios, profit/loss borrow-vs-sell), a Power Law price model, a Roll-Over Simulation and a Future Simulation
- **Portfolio view** — track your entire Bitcoin stack (cold storage + collateral) with net worth, stack LTV, leverage factor, liquidity buffer, MC1 reserve, rebalancing hints, BTC price scenarios, an exit-strategy calculator and a daily chart of holding and value since your first transaction or loan
- **Transaction ledger** — record buys, sells, transfers, mining income and fees; the balance feeds the Portfolio view automatically or can be overridden by hand
- **Charts & statistics** — LTV history, debt timeline, cash flow, collateral concentration, currency distribution, effective cost in BTC and more, plus a retrospective that weighs borrowing against selling — settled for the loans that are over, as things stand today for the ones still running, and in bitcoin for the liquidated ones
- **Backup reminder** — records when you last exported and says so, because the data lives only in your browser
- **Stress test** — simulate BTC price drops with scenarios, a BTC price heatmap and a worst-case simulator
- **Privacy toggle** — hide all amounts with one click for screenshots or shoulder surfers
- **Dark mode** — full dark/light theme with persistent preference
- **Import / Export** — JSON (loans, transactions and settings) and CSV, with configurable merge strategies
- **No backend required** — all loan data is stored in your browser's `localStorage`; the file is a single self-contained page

---

## Requirements

- Any modern browser — the file works when opened directly from disk
- Optionally any web server, if you prefer to host it — any static host will do; there is no server-side code
- No database, no composer, no npm, no build step
- An internet connection is used for Chart.js and the Google Fonts stylesheet (both from a CDN) and for exchange rates from the public CoinGecko API. Without it the dashboard still works; charts and live prices are simply unavailable

---

## Installation

1. Download `index.html`
2. Place it in any directory on your web server (or open locally in a browser). **Upgrading from a version before v2.0.0: replace your old `index.php` rather than adding the new file next to it** — otherwise most servers keep serving the old dashboard from it. Your data is not affected; it belongs to the site's address, not to the file name
3. Add your `logo-bitcoin.png` to the same directory (optional — used as sidebar icon)
4. Open the file in your browser and start adding loans

---

## Usage

### Adding a loan

Click **+ Kredit hinzufügen** and fill in the loan details: amount, currency, interest rate, term, start date, collateral and an optional note. If you enter a start date, the form can suggest the historical BTC rate for that day, which you can accept with one click.

A preview beside the fields shows what the loan will cost before you save it — the **fälliger Betrag** with its interest share, the **Bearbeitungsgebühr** and the **Bitcoin-Sicherheit** separately, and the total bitcoin the two of them take. The collateral line also carries the LTV the loan would start at. It follows every keystroke, in this form and in the edit dialog alike.

A checkbox at the bottom of the form — off by default — books the loan into the transaction ledger at the same time: the collateral as a transfer out of your freely held stack and the origination fee as a fee entry. A loan entered as already closed also gets its collateral booked back in on the maturity date. Each booking carries the bitcoin price of its own day: the start price you entered for the bookings on the start date, otherwise the historical price of that day.

Those bookings stay linked to the loan. Editing it keeps them in step, deleting it removes them, and the same checkbox in the edit dialog turns the bookings on or off later. Transactions you entered yourself are never touched.

A loan also has an optional **Rückzahlungsdatum**. The collateral return is otherwise booked on the maturity date, which is wrong for a loan repaid early — fill the field in and the booking moves to the real date.

A loan that Firefish liquidated gets the status **Liquidiert**. Enter the liquidation date as the **Rückzahlungsdatum**, whatever was left of the collateral in **BTC zurückerhalten**, and optionally the **Liquidationskurs** Firefish sold at. In the ledger the collateral then comes back on that date and the sold part leaves again as a **Verkauf** at the Liquidationskurs, or at that day's price if none is entered, so the remainder is what stays. Liquidated loans have their own filter, a red badge and red timeline bars, and are left out of every break-even figure. The **Rückblick** weighs them in bitcoin — selling at the start against what the liquidation cost — a roll-over chain that ends in one says so, and the **Steuer** tab lists each liquidation with amount, price and proceeds, in its CSV export too; without a Liquidationskurs it takes that day's price, marked ≈ as an estimate.

### Topping up collateral

**Collateral nachlegen** in the loan's menu raises its collateral. Enter the amount and the date, and the dialog shows the collateral, LTV and liquidation price both as they are and as they would be, along with how far the liquidation price drops. Each top-up is kept as its own event, so the ledger records the bitcoin leaving your stack on the day it actually did. A closed or liquidated loan takes no top-up dated after its repayment date.

In **Meine Kredite** a topped-up loan carries a badge on its collateral — in the cards and in the table alike — that opens into the breakdown: the amount at the start, every top-up with its date, and the total added.

### Main currency

Under **Einstellungen → Bevorzugte Währungen** you first tick the currencies you care about, then pick one of them as your **Hauptwährung**. Every headline figure — header stats, overview tiles, statistics, roll-over summaries, the Portfolio view, the stress test, chart axes and the Tools calculators — is then shown in that currency. Tables of single loans keep each loan's own currency: a roll-over chain's loan table sums per currency with the main-currency figure beneath, and the **Steuer** tab adds the interest per currency, unconverted. Everything is stored and calculated in USD internally, so you can switch at any time without losing precision.

### Exchange rates

BTC/USD, EUR/USD, CHF/USD, PLN/USD and CZK/USD are fetched from CoinGecko on load. BTC, EUR and CHF have a field in the header and can be overridden by hand at any time; a value you type in is not replaced by a request that arrives afterwards. USDT and USDC are treated as exactly one dollar.

If a rate is missing from the response, the built-in fallback for that currency stays in place rather than being replaced by nothing.

### Break-even

For each loan, you can store the BTC price at the time of borrowing. The dashboard then shows whether the current BTC price has already covered the loan costs. Historical prices are resolved with a hybrid lookup: local cache first, then a bundled historical price set covering 01.01.2022 to 30.11.2026, and only then the CoinGecko public API as fallback.

Break-even always means the same thing across the dashboard: the BTC price at which holding has beaten selling — the loan's total cost, including the one-off origination fee, divided by the bitcoin you avoided selling. Loans with no stored start price have no break-even and are left out of the figures rather than being filled in with today's price. Liquidated loans are left out as well. The loan card says how far today's price is from the break-even, in your main currency and in percent — still to go, or already above.

### Retrospective

The statistics close with **Rückblick — hat sich das Beleihen gelohnt?**: for each loan it puts the bitcoin you would have had to sell for the loan amount against what the loan actually cost in interest and fee. Closed loans are valued at the price on their repayment day and that result stands; running loans are valued at today's price and move with it. Costs are always those of the full term, since the interest is owed to maturity either way — which is why the sign of a running loan matches the break-even on its card. Liquidated loans are weighed in a block of their own, in bitcoin: selling at the start against what the liquidation and the fee cost.

### Roll-overs

**Roll-Over erstellen** in a loan's menu opens the new-loan form already filled in: the due amount becomes the new principal, the predecessor's maturity the start date, and currency, rate and term carry over. The collateral needed is worked out from the 50 % LTV a Firefish loan starts at and keeps following the figures until you enter one yourself. Nothing is created until you save, and the old loan is left alone — it closes on its own due date.

Loans linked this way share a chain ID, carry a roll-over badge and are analysed in a dedicated **Roll-Overs** tab with chain summaries, detail tables and effective annual rate calculations.

Each chain there says whether the roll-over as a whole has paid off: its break-even — the cost of every link against the first loan's principal — is set against today's bitcoin price, green once reached and amber with the distance still to go; a chain that ended in a liquidation says so instead. The chain's loan table reads in each loan's own currency, and while the chain still has a running loan, **Roll-Over erstellen** continues it from right there.

### Tools

The **Tools** tab is split into six areas:

- **Vor Kredit** — maximum loan amount for a given stack, collateral needed at the start, maximum amount while keeping a reserve, what buying bitcoin with borrowed money would cost, LTV and margin-call prices, a break-even calculator comparing holding against selling, and a converter showing a debt in every enabled currency
- **Während Kredit** — a payoff calculator for your active loans (what it costs in each currency and in BTC, and how much collateral comes back), with a per-loan selection so you can price any subset; a collateral top-up calculator with the resulting liquidation price; and extension scenarios that price 3 to 24 further months in interest and name the collateral each would require at 50 % LTV
- **Nach Kredit** — a profit/loss comparison of borrowing against selling
- **Powerlaw** — fair, bottom and overvalued price bands from the Bitcoin power-law model, plus the resulting liquidation price
- **Roll-Over Simulation** — models several consecutive extensions with compounding, automatic fee calculation and a break-even price per period
- **Zukunftssimulation** — projects collateral value, debt, LTV, MC1 price and net P&L at a chosen future BTC price and date

### Calendar & timeline

The **Kalender** tab marks every due date in a month grid and highlights the ones coming up. The **Timeline** tab draws one bar per loan from start to maturity — or to the repayment date for a loan that ended early, in red if it was liquidated; a roll-over chain occupies a single row with its members side by side, followed by the chain's last maturity and what it cost in interest and fees. Below it a chart shows what falls due in each of the next 25 months, with markers where a loan taken out today would mature for each term, followed by the **Schulden-Verlauf** and the interest cost of each running loan.

### Privacy

The eye button in the header hides every amount in the interface, which is useful for screenshots or when someone is looking over your shoulder. The setting survives a reload.

### Portfolio

The **Portfolio** tab looks at your whole Bitcoin position, not just the loans. Enter your BTC held outside the loans (cold storage, exchange etc.) — or record individual transactions in the built-in ledger, which calculates the balance automatically. The dashboard then shows total stack, net worth, how much bitcoin would be left after settling the open debt out of the stack, stack LTV, leverage factor and liquidity buffer, warns how much BTC would be needed to keep all loans below MC1, simulates BTC price scenarios from −50 % to +50 %, and calculates the exit price at which all loans could be repaid while keeping a reserve of your choice.

The **Portfolio-Verlauf** chart plots the history of the whole stack, from the month of your first transaction or your first loan — whichever came first — up to today. Value in your main currency on the left axis, bitcoin holding and the BTC price itself on the right. Value and price run in parallel as long as the holding stays the same, so wherever the two lines come apart, a purchase, a sale or a loan moved the portfolio rather than the market. The holding is the total: free bitcoin from the ledger plus the collateral pledged at that moment, with a loan's collateral entering on its start date and leaving when the loan is closed. There is one point per day, valued at the historical BTC price of that day, so the curve reflects what the stack was worth at the time rather than what it would be worth now.

### Import & Export

- **Export JSON** — saves all loans, transactions and settings to a timestamped JSON file
- **Import JSON** — restores from a previous export (merge, skip duplicates or replace); records that cannot be read are rejected and reported instead of being stored, and a file with neither loans nor transactions changes nothing, even with replace
- **Export CSV** — a spreadsheet-friendly export of all loans with their derived values. It carries every loan field except the individual collateral top-ups; the total collateral is preserved, only the record of when each part was added is not. JSON is the format for a complete backup. A cell that starts with `=`, `+`, `-` or `@` gets a leading `'`, so a spreadsheet does not run it as a formula; the import removes the mark again
- **Import CSV** — accepts the official Firefish loan statement export as well as this dashboard's own CSV export, including quoted fields and both comma and semicolon separators. A Firefish status of LIQUIDATED becomes **Liquidiert**; the statement does not say how much bitcoin came back, so add **BTC zurückerhalten** afterwards — the **Datencheck** reminds you

The dashboard records when you last exported. Once per session it warns if that was longer ago than the interval set in the settings, or if it never happened — everything lives in this browser, and clearing the site's data removes it without warning. Set the interval to 0 to switch the reminder off.

If the stored data ever becomes unreadable, the dashboard keeps a backup copy in the browser, stops writing, and says so — rather than silently starting from an empty list.

---

## Settings

All settings are saved in `localStorage` and included in JSON exports:

| Setting | Description |
|---|---|
| Preferred currencies | Which currencies appear in conversion breakdowns |
| Main currency | The primary currency for all displays, charts and calculators |
| Language | Interface language, German or English |
| Default tab | Which section opens on load |
| Default loan view | Grid (cards) or list table |
| Default loan currency | Pre-selected currency for new loans |
| Colour mode | Light or dark theme |
| LTV thresholds | MC1 / MC2 / MC3 percentages; liquidation stays at Firefish's fixed 95 % |
| Countdown window | How many days ahead to show upcoming maturities |
| Hide break-even | Hide the break-even widget on loan cards |
| Navigation order | Custom order of the navigation items, in the sidebar and in the tab bar on phones |
| Hide amounts | Masks all figures in the interface (eye button in the header) |
| LTV display filter | Minimum LTV a loan needs before it appears in the Overview's LTV list |
| Backup reminder | After how many days without an export to warn; 0 switches it off |
| BTC reserve | Bitcoin held outside the loans (set in the Portfolio tab, auto-derived from the transaction ledger) |
| Tax exchange rates | Per-year rates for the Steuer tab, valid for the main currency they were entered in (set in that tab) |

---

## Tests

Only for working on the code — using the dashboard needs none of this. `node tests/audit.test.js` opens `index.html` in a headless browser and checks the money math (interest, LTV, liquidation price), the countdown across a clock change, the import and export safeguards, the backup copy of unreadable settings, HTML escaping and how a liquidated loan is booked, shown, taxed, set back and restored from a backup. It needs [Playwright](https://playwright.dev) with Chromium (`npm i playwright && npx playwright install chromium`); all network requests are intercepted.

---


## Disclaimer

This is an unofficial community tool. It is not connected to, affiliated with, or endorsed by Firefish.

Your loan and transaction data never leaves your browser — it is stored in `localStorage` and is never transmitted anywhere. The page itself does load Chart.js and a Google Fonts stylesheet from public CDNs and queries the CoinGecko API for exchange rates, so those services see your IP address and the dates you request prices for. If that matters to you, host the libraries yourself and enter rates by hand. Chart.js and its plugin are loaded with Subresource Integrity: the browser runs them only if they are byte-for-byte the expected version.

Use at your own risk.

---

## Author

[@TheSatoshiVan](https://x.com/TheSatoshiVan) · [GitHub](https://github.com/thesatoshivan)
