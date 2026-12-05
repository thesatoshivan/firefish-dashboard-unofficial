# Changelog — firefish-dashboard-unofficial


---


## v2.5.1 (05.12.2026)

### Improvements

- **The built-in price history now runs to 30.11.2026.** Four more months of daily closing prices, so every date up to the end of November resolves without a request to CoinGecko — offline too
- **The Steuer tab estimates a liquidation without a Liquidationskurs.** Price and proceeds used to stay empty; now the bitcoin price of the liquidation day stands in, marked with ≈, and the CSV export flags those rows as `estimate`. Entering the **Liquidationskurs** in the loan replaces the estimate

### Bug Fixes

- Loan bookings in the ledger carry the bitcoin price of their own day. The collateral return and every **Collateral-Nachschuss** showed the loan's start price, which read like the price of the day they were booked on, and the sale booked for a liquidation without a **Liquidationskurs** showed no price at all. Each booking now takes the price you entered — the start price on the start date, the **Liquidationskurs** on the liquidation date — and otherwise the price of that day, fetched once from CoinGecko where the built-in table does not reach. Existing bookings are corrected when the dashboard loads

---

## v2.5.0 (05.12.2026)

### New Features

**A Liquidiert status**
- A loan can now be marked as **Liquidiert**, with two new fields: **BTC zurückerhalten** for what was left of the collateral, and an optional **Liquidationskurs** (USD) — the price Firefish sold at. A loan booked into the ledger gets its collateral back on the liquidation date and the part Firefish sold leaves again as a **Verkauf** at that price, so exactly the remainder stays in the stack and the sale is visible — previously the only way was a manual sale entry next to a full return
- **Meine Kredite** has a **Liquidiert** filter of its own; liquidated loans no longer count under **Abgeschlossen**. They carry a red badge, and the card shows the bitcoin sold, the bitcoin returned, the date and the price. All timelines draw them as red bars that end on the liquidation date — the red chain colour was replaced, so red now only means liquidated. Sorting by **Status** keeps them apart from closed loans, and the **Kalender** no longer shows a maturity for them
- The **Rückblick** shows them in a block of their own, as a balance in bitcoin: what selling at the start would have cost (loan amount at the start price) against what the liquidation and the fee actually cost. They are left out of every break-even figure — loan card, header, Statistiken, break-even chart and Roll-Overs. The Statistiken tab counts them with the bitcoin that was sold
- In **Roll-Overs**, a chain that ends in a liquidation says so instead of giving a break-even verdict, and the chain header counts liquidated loans separately
- The **Steuer** tab lists every liquidation with date, bitcoin sold, liquidation price and proceeds in the main currency, converted at the year's rate where one is stored — depending on the country, a liquidation counts as a disposal. **Als CSV exportieren** carries them as a block of their own
- The **Datencheck** warns about a liquidated loan with nothing returned (a Firefish CSV does not contain that amount) or with the whole collateral returned
- **Collateral nachlegen** refuses a date after a loan's repayment date — on a liquidated loan such a top-up would have inflated the bitcoin sold. One entered earlier shows up in the **Datencheck**, as a warning on a liquidated loan
- JSON and CSV export and import keep the status, the returned amount and the price; a CSV status of LIQUIDATED is read as liquidated

### Improvements

- **Portfolio-Verlauf** plots one point per day instead of one per week, so it also shows the swings a weekly grid smoothed away. The built-in price table is daily, so the history up to its end needs no network; later days are fetched from CoinGecko once and then cached
- Chart.js and its datalabels plugin are loaded with Subresource Integrity: the browser runs them only if they are byte-for-byte the expected version, so a tampered CDN file cannot read the loan data in your browser

### Bug Fixes

- **Steuer → Fälligkeitsjahr** counted the interest of a loan repaid early in its original maturity year. It now counts it in the year of the repayment date, when the interest was actually paid
- **Steuer → Anteilig** spread the interest of a loan repaid early over its whole original term, partly into years after it had ended. It now stops at the repayment date — for a liquidated loan, the liquidation date
- A per-year exchange rate in **Steuer** was still applied after the main currency had been switched — a rate into CHF then converted into USD. A rate now belongs to the main currency it was entered in; after a switch that year falls back to the current rate until you enter it anew
- **Einstellungen → Standardansicht beim Laden** offered neither **Steuer** nor **Liquidität** nor **Datencheck**, although the dashboard can open on any of them. All three are in the list now
- Editing a loan in a currency the form does not offer (USD, e.g. from an import) no longer silently changes it to EUR on save
- **Schulden vs. Collateral-Wert** (Diagramme) and **Schulden-Verlauf** (Timeline) counted a loan repaid early as open debt, collateral included, until its original maturity. They now end it on its repayment date, as the portfolio history already did; the timeline bars end there too, while the Fälligkeit column keeps the maturity
- The ledger's **Preis (USD)** column showed the price converted into the main currency at today's rate; it now shows the USD price that was booked
- **Duplizieren** no longer copies a closed loan's repayment date into the new, running copy
- The navigation order set under **Einstellungen** now also reorders the tab bar on phones. It only ever moved the desktop sidebar; the separate mobile tab bar kept its fixed order and ignored the setting
- A loan name or ID containing HTML was written into the page unescaped in the **Zukunftssimulation** table — a crafted import file could run script in the dashboard. It is now shown as text
- **Import → Ersetzen** with a file that holds neither loans nor transactions — the wrong JSON picked by mistake — deleted every loan and transaction. The import now stops with a message and changes nothing
- Restoring a backup with **Ersetzen** while the stored data was unreadable showed the loans but never saved them: the write lock that protects unreadable data stayed on, and the next reload lost them. **Ersetzen** now lifts it, as **Zurücksetzen** does
- **+ Kredit hinzufügen** now rejects an ID that is already taken, as editing already did. Two loans with one ID shared their Portfolio entries, and deleting one deleted the other's
- A loan added without a start date got the UTC date — around midnight that was yesterday or tomorrow. It now takes the local date
- Saving an edited loan checks the dates before changing anything. An invalid date used to stop the save halfway, with a changed ID already written to the linked Portfolio entries
- The days until maturity were one too many while the clock change lay in between: from 1 October to 1 November the countdown said 32 days instead of 31
- **LTV-Verlauf** and **Schulden vs. Collateral-Wert** count a top-up only from its own date. Before, collateral topped up today also counted for every earlier day, so the past LTV looked lower than it was
- The monthly interest chart charged the maturity month as well — 13 instalments for a 12-month loan that does not start on the 1st
- The break-even chart valued a loan's fee at today's bitcoin price when no start price was stored, although it used the start price for everything else. A loan with amount 0 no longer shows *NaN* or *Infinity* as its break-even
- A loan due today counted as overdue in **Laufzeitverteilung**, was called overdue in the roll-over tooltip and was missing from the calendar's upcoming list. It is now *heute fällig* everywhere
- **Roll-Over-Simulation** and **Halten vs. Verkaufen** compute interest by days/365 like the loan card. They used months/12 and could differ by a few dollars for the same loan
- A loan starting in the future asked CoinGecko for its start price on every redraw and then warned about a rate limit. There is no price for a future date, so it now says so and asks nobody
- Portfolio entries booked by a loan can no longer be edited or deleted in the ledger — the loan's next save silently restored them. The notice leads to the loan instead. Deleting any transaction now asks first
- Parts of the English interface were still German: the liquidation, MC3 and MC2 alarms (only the milder MC1 alarm was translated) and the next-action cards, the storage and backup notices, the collateral tooltip, the calculators' labels for any currency other than USD, and the texts drawn inside charts — legends, axis titles, tooltips and bucket names. All of them now switch with the language
- The **Zukunftssimulation** table stays usable when Chart.js cannot be loaded; it used to break off at the chart and show nothing
- Chart legends said *(USD)* — **Schulden**, **Collateral-Wert**, **Volumen** and the doughnut's *Total* — while the values were shown in your main currency. They now name the main currency, and so does the title of **Zinskosten pro Kredit** in the Timeline, whose tooltip also gave the bare dollar figure next to an axis in the main currency
- The loan pickers in the tools (**Nachschuss**, **Neuer Liquidationspreis**, **Ziel-Liquidationspreis**, **Halten vs. Verkaufen**, **Laufzeit verlängern**, **Roll-Over-Simulation**) remembered a loan by its position in the list. After deleting a loan further up they showed a different loan while the fields still held the old one's figures. They now remember the loan itself
- In the list view of **Meine Kredite** the **Bezeichnung** column sorted by start date, and the column *Liquidation (USD)* showed your main currency — it is now named after it
- The preview in **Kredit hinzufügen** and **Bearbeiten** updates when only the start date changes; since interest is counted by days, the due amount depends on it
- The suggested start price could come from a date already changed: when the price for the first date arrived last, it replaced the suggestion for the new one, and **Übernehmen** wrote it into the loan
- The per-currency LTV under **Portfolio-LTV** used its own colour steps — orange at 90 % while the total above was already red. It now uses the same thresholds
- Unreadable stored settings were silently replaced by the defaults on the next save, losing for example the tax exchange rates and the reserve. The original is now kept as a backup copy in the browser and a notice says so
- CSV exports protect cells that start with `=`, `+`, `-` or `@` with a leading `'`, so a loan name cannot run as a formula in Excel. The CSV import removes the mark again
- The due date in the loan CSV is written as `YYYY-MM-DD` like the start date; it used to follow the display language, and the English format could not be read back

---

## v2.4.0 (24.08.2026)

### New Features

**A liquidity plan (new Liquidität tab)**
- A forward schedule of every upcoming maturity — when each active loan comes due and how much is needed to repay it, in the loan's own currency and your main currency, with a running cumulative total
- Set against your cold-storage reserve: a running "reserve after" column shows how far the reserve stretches and turns red where it no longer covers what is due, and a banner names the first maturity it can't cover
- A per-month summary bars the cash needed each month, and the whole plan exports to CSV. A maturing loan can of course be rolled over instead of repaid — the plan shows the gross need either way

**Sort loans by name**
- The **Meine Kredite** tab gains a **Bezeichnung** sort, case-insensitive and with natural number order (Kredit 2 before Kredit 10). While translating it, the sort buttons' active labels now also switch language correctly

**A data check (new Datencheck tab)**
- Runs over every recorded loan and flags problems by severity: errors (duplicate IDs, LTV above the liquidation threshold), warnings (missing collateral, a start date in the future, an unusually high rate, a loan past due but still marked active) and notes (no BTC start price, a chain with a single link, a closed loan without a repayment date). Read-only — it changes nothing, and each finding links straight to the loan

**A maturity chart in the Timeline tab**
- A per-month chart over the next 25 months showing what falls due (principal + interest) in each single month — a longer-horizon companion to the 12-month cash-flow chart in Diagramme
- Blue markers on that chart show where a loan taken out today would fall due for each available term (3/6/12/18/24 months), so you can see a cluster forming and pick a term that avoids it before opening a new loan

**Distance to break-even in percent**
- The loan card's break-even note now carries the percentage in both directions — how much the price still has to rise when break-even isn't reached (*$42'054 to break-even (+49.5%)*), and how far it is above once it is (*▲ $18'835 above break-even (+22.5%)*). The roll-over chain verdict shows it the same way

**A tax overview per year (new Steuer tab)**
- Interest and processing fees are summed per calendar year — the figures a tax return asks for. Grand totals for interest, fees and cost sit on top
- A toggle switches how interest is assigned to years: **Fälligkeitsjahr** counts it in the year the loan matures and the interest is paid, **Anteilig** spreads it pro rata over the days of the term across the calendar years. The grand total is the same either way — only the distribution moves
- Fees always count in the year the loan was taken out, valued at the bitcoin price paid then, not today's price
- A second table breaks interest down by currency, exact and unconverted, so foreign-currency loans carry the figure the tax office actually wants; the main table's conversion to your main currency is at the current rate and only for orientation
- A **Kredite im Detail** table lists every loan on its own row, per year, with its interest (in the loan's currency and yours) and its fee — so you can see exactly which loan lands in which year
- **Als CSV exportieren** writes the whole thing out, itemised per loan and per year; alongside it a button per year exports just that year's loans
- Rows whose interest hasn't been paid yet (the loan hasn't matured) are marked as a projection with an hourglass; past and closed years read as final, so you can tell an estimate from a settled figure
- An optional per-year exchange-rate table converts foreign-currency interest into your main currency at a rate you set for that year — many tax offices expect the yearly average — instead of today's rate; left empty it falls back to the current rate as before. The rates travel with the JSON export
- The fee's bitcoin amount is shown alongside its value, with a note that spending bitcoin on the fee can count as a disposal in some countries, and a short reminder that this is not tax advice

**An English interface**
- **Einstellungen → Sprache / Language** switches the whole interface between German and English, and back
- The German text is the key: anything not yet translated stays German rather than going blank, so a partial translation is still usable
- The loan data, the CSV and the field names stay language-independent — status remains `active`/`closed`, columns keep their keys — so a file reads the same whatever language the screen is in
- The JSON export does carry your chosen language, and importing a file switches the interface to it; an older file without that field leaves the language untouched

**A roll-over can be started from the Roll-Overs tab**
- Every chain carries a **Roll-Over erstellen** button that continues its newest running link — the same action as on the loan itself, without going looking for that loan first
- It appears only while a chain still has a running loan, since a closed one has nothing left to continue

**Each roll-over chain says whether it has paid off**
- A break-even banner on every chain compares the chain's overall break-even price (the total cost of every link against the first loan's principal) to the current bitcoin price — green when the whole roll-over has paid off, amber with the distance and percentage still to go when it hasn't

**Chain tables read in the loan's own currency**
- Interest, due amount, total cost and break-even in each chain's loan table now carry the currency the loan is in, instead of being converted into your main currency
- The totals row carries one sum per currency the chain used, and beneath them the figure in your main currency whenever that is a different number. The chain's break-even reads in the currency of its first loan, whose principal is what defines it

**The header bar follows you**
- Kurse, Kennzahlen and the alarm banner stay pinned to the top of the window. Scrolling down slides them out of the way, scrolling back up brings them straight back

### Bug Fixes

- The English interface is now complete where it used to leak German at runtime: the Portfolio tiles and charts (total BTC, holdings, exit strategy, price and BTC-to-sell labels, the rebalancing and buffer texts), the stress-test and statistics buffers and LTV-threshold notes, the margin-call chart title, the validation dialogs, the CSV/JSON import messages, the calculator hints and ledger buttons — and the calendar now shows month and weekday names in the interface language. These strings are built as the page runs, so they slipped past the earlier translation pass
- Three things stood half outside the screen on a phone and could not be reached: the rate pills (BTC/CHF and the per-currency prices), the **+ Kredit hinzufügen** button, and — whenever the CoinGecko notice appeared — the dark-mode and privacy buttons. All three now wrap instead of running off the edge
- The header bar does not pin itself on phones. Wrapped, it measures a third of the screen there, which is more than it gives back
- A wide table no longer stretches the whole layout past the window edge. On a narrow window the loan table pushed the page wider than the viewport instead of scrolling inside its own frame, and the last column — the actions menu — could not be reached at all
- The Exit-Strategie no longer warns "Über aktuellem Kurs" when the exit price is exactly today's price. Entering the figure from **BTC nach Schuldentilgung** as the reserve is precisely that case, and a rounding remainder of 1e-11 was enough to trip the warning — making two consistent numbers look contradictory

---

## v2.3.0 (22.08.2026)

### New Features

**Liquidationspreis in the loan preview**
- Both loan forms now name the price at which the loan would be liquidated — the fixed Firefish threshold of 95% LTV, calculated as on the loan card
- Underneath it: how far bitcoin may fall before it is reached, coloured green, amber or red by that distance, and the price in your main currency when that is a different figure

**Roll-Overs show what has to move in bitcoin**
- When a new loan continues an existing one, the preview adds two lines: what the predecessor releases, and whether that leaves you topping up or getting bitcoin back
- The difference is the total needed (collateral plus fee) less the freed collateral, in bitcoin and in money, coloured by direction. It is a question of the price since origination, which is why it is worth seeing before saving
- Only in **Neuer Kredit** — in the edit dialog the collateral is long since posted

### Bug Fixes

- The loan preview follows the bitcoin price again: entering a rate in the header bar left it showing the old LTV, liquidation price and amounts while the cards had already moved
- No more "Kurs nicht gefunden" on a roll-over. The successor starts when the predecessor matures, so its start date lies ahead — the app still asked for a historical rate for that day and then warned, as though something had failed. A future date now says so plainly and asks for nothing
- The suggested collateral on a roll-over follows the price too. It aims at 50% LTV, but stayed on the rate it was first calculated at — with a hint still naming that old price — so the collateral, the total and the difference against the predecessor were all wrong once the price moved

---

## v2.2.0 (22.08.2026)

### New Features

**Gesamt-Timeline (Timeline tab)**
- One chart instead of two: every row is a roll-over chain or a single loan, and a chain's members lie side by side, because they follow one another rather than run in parallel
- Chains keep their own colour, single loans stay grey when closed and orange while running. On the right of each row: the last maturity and what it cost in interest and fees
- Bars carry the roll-over tooltip, labels link to the loan or to the Roll-Overs tab. The two original charts stay in **Diagramme**; the **Kreditlaufzeiten** list is gone, because the chart now says the same

**Both loan forms show what the loan will cost before it is saved**
- Laid out as Firefish states it: **Fälliger Betrag**, **Bearbeitungsgebühr** and **Bitcoin-Sicherheit** on separate lines, then the **benötigte Gesamtmenge an Bitcoin** — collateral plus fee, the amount that leaves your wallet
- The due amount names its interest share, rate and term; the collateral line carries the resulting LTV in the usual colours. The fee is not added into the due amount, as it is paid in bitcoin at origination and does not fall due again
- It recalculates as you type and sits in a column beside the fields, where it stays in view while you scroll

**A roll-over can be started from the loan it continues**
- **Roll-Over erstellen** opens «Neuer Kredit» filled in: the due amount as the new principal, the predecessor's maturity as the start date, currency, rate and term carried over, chain already set
- The collateral comes from the 50% LTV a Firefish loan starts at, and follows amount, rate and term until you type one of your own
- Nothing is created until you save, and the predecessor is left alone — it closes on its own due date. Closed loans do not offer the action

**The loan actions moved into one menu**
- Four icon buttons per loan named themselves only in a `title` attribute, which a phone never shows. One button now opens a menu that spells them out, with **Löschen** below a separator in red
- A fully loaded card header drops from 80 to 50 px

### Improvements

**Wherever a loan is named, you can now click it**
- The **alarm banner**, **Nächste Fälligkeiten**, **Bevorstehende Fälligkeiten**, the maturity clustering warning, the **Rückblick** and the statistics, the stress test, the roll-over table, the timeline and the LTV history all link their loans
- So do the chip counting loans without a stored BTC start price, the backup reminder's **Einstellungen** button and the Portfolio's **Hinterlegtes Collateral** tile
- The link opens the filter if it has to, then scrolls the target into view and outlines it for two seconds

- **Clicking a chart bar opens the loan behind it.** Six charts draw one bar per loan; the cursor turns into a hand and a line under each chart says so. Loans whose break-even bar is empty work too
- **A loan and its portfolio bookings link both ways** — a **₿ n** badge on the loan opens its rows in the ledger, and each booking links back
- **Both loan forms are laid out in three columns, ordered by what belongs together.** The amount sat three rows above its currency, the generated ID came second, and the repayment date sat far from the status it depends on:
  ```
  Bezeichnung  │ Betrag            │ Währung
  Zinssatz     │ Laufzeit          │ Startdatum
  Collateral   │ Gebühr            │ BTC-Preis bei Aufnahme
  Status       │ Rückzahlungsdatum │ ID
  ```
- **Start, Fällig and Laufzeit sit in one row on the loan cards, and the fee runs across the full width.** As the third of three values in a two-column grid, each had an empty cell beside it
- **Hovering the collateral in «Meine Kredite» shows what it is worth today** — the amount, the BTC rate and the current value, in the cards and in the table alike. Left out when amounts are hidden
- **A loan whose collateral was topped up is marked as such**, with a badge that opens into the breakdown. Otherwise an upgraded loan looked exactly like one secured that way from the beginning

### Bug Fixes

- **Interest is counted by days, not by months.** Firefish divides the actual day count by 365, where every figure here used months over 12. Terms landing on a whole year agree exactly, which is why this went unnoticed; an 18-month term does not — 20'000 USDC at 14,5% gives 24'353.97 against 24'350, and Firefish states 24'354. Checked against three real loans and one quote. Due amounts, LTV, liquidation prices, break-even and every chart move with it
- **«Zinsen seit Beginn» counted interest as if it accrued over the term**, though the full interest is owed from the first day. It now sums the full interest of every loan and is named **Zinsen gesamt (verbindlich)**
- **Importing a backup could hand your settings straight back to the old ones.** The settings screen kept the values from before the import, so anything saved there afterwards reverted what had just been restored
- **The CSV export lost the collateral top-up history.** A «Nachschüsse» column now carries date, amount and id per top-up; older exports and the Firefish statement CSV still import unchanged
- **«Portfolio» sat at the bottom of the navigation until the settings were saved once** — its button was placed after the spacer that pushes «Einstellungen» down
- **Picking a predecessor in «Neuer Kredit» built a chain that did not contain it**, so the new loan showed no roll-over badge and never appeared in the Roll-Overs tab
- **A stray Cloudflare script has been removed from the page** — `email-decode.min.js`, with no obfuscated address to decode and a 404 off Cloudflare


---


## v2.1.0 (21.08.2026)

### New Features

**Portfolio-Verlauf (Portfolio tab)**
- A chart of how the whole stack developed, from the month of your first transaction — or your first loan, whichever came first — up to today
- Two series on two axes: the portfolio value in your main currency on the left, the bitcoin holding on the right. The amount barely moves while the value swings, so a shared axis would have flattened one of them into a straight line
- The holding is the **total**: free bitcoin from the transaction ledger plus the collateral that was pledged at that moment. A loan's collateral enters the curve on its start date and leaves it when the loan is closed; top-ups enter on their own date. Same convention as the tiles above, where the ledger is the holding outside the loans and collateral is added on top
- One point per week, counted backwards from today so the last point sits exactly on today and every step is the same length. Each point is valued at the historical BTC price of that very day rather than at today's price, so the curve shows what the stack was actually worth back then — and at weekly resolution it shows the swings a monthly grid smoothed away
- A third line carries the BTC price itself, on its own axis and starting at zero like the value axis. As long as the holding does not change, the two lines run in parallel; where they come apart, the reason was a purchase, a sale or a loan rather than the market
- Only today carries a visible marker; the weekly points appear under the cursor, which keeps the lines readable over a year or more
- The tooltip names the date, the value, the total holding, its split into collateral and free bitcoin, and the BTC price behind it
- Below the chart: the starting point and what set it, the holding today with its split, the current value, and the highest value with the month it occurred in
- Historical prices come from the built-in table where it reaches and from CoinGecko beyond it. If a price cannot be had, that point falls back to the current rate and a line under the chart says how many points are affected — an incomplete curve beats an empty one, as long as it admits it
- If the free holding was overwritten by hand in the settings below, the chart says so and keeps following the ledger: a hand-set number has no history to draw
- The chart is covered by the eye button in the header like every other amount

### Improvements

- **Every extension scenario in «Verlängerungsszenarien» now states the collateral it would take.** The tool priced an extension in interest but said nothing about the bitcoin side, so the question it left open was the one that decides whether an extension is possible at all. Each card now names the collateral the extension would need at 50 % LTV — the double coverage a Firefish loan starts with, not one of the margin-call thresholds, which say when it gets tight rather than what it takes to begin — and either the amount to add on top of what the loan already holds, or that the existing collateral covers it. Measured against the end amount, because that is when the debt is highest
- **The «Offene Schulden» tile in the Portfolio tab now names the debt in bitcoin too.** The currency breakdown under it deliberately leaves out BTC and sats, so the one figure that matters most when the collateral is bitcoin was the one missing — it now stands above the breakdown, at the current rate, matching the header stat to the satoshi
- **The built-in price history now runs to 31.07.2026.** It ended on 31.12.2025, so everything after that had to be fetched from CoinGecko one date at a time — slow, rate-limited, and simply unavailable offline. Seven more months of daily closing prices are built in; the retrospective, the historical valuation in the new chart and the start price of a loan now resolve without a single request for any date up to the end of July 2026


---


## v2.0.0 (21.08.2026)

### Improvements

- **The CZK exchange rate is live now.** BTC, EUR, CHF and PLN came from CoinGecko while CZK sat on a fixed value built into the file and never moved, so every koruna figure drifted further from reality the longer the rate stood. It is fetched with the others; if a rate is missing from a response, that currency keeps its built-in fallback instead of being left with nothing

### Breaking

- **`index.php` is now `index.html`.** The file never held a single line of PHP, and the README had to explain the extension away. The honest name brings three things with it: a double-click opens the file without going through «open with», any static host can serve it, and a server that has PHP no longer runs it through the interpreter — where a future `<?xml` in an embedded SVG would silently swallow part of the page
- **Your data is not affected.** Loans, transactions and settings belong to the page's origin, not to the file name, so renaming changes nothing on a web server. If you open the dashboard straight from disk (`file://`), export a JSON backup first — browsers treat that origin differently from one another
- **Replace your existing `index.php` with `index.html` — do not just add the new file beside it.** The old one holds the previous version of the dashboard and, left in place, most servers keep serving it: the bookmark still works, the page still looks right, and none of the fixes in this release are in it
- Calling the site by its bare address is unaffected either way. `example.com` served `index.php` before and serves `index.html` now; the address bar looks the same. Only links pointing straight at `/index.php` stop working — on Apache, `Redirect 301 /index.php /index.html` in `.htaccess` keeps those alive without any interpreter


---


## v1.7.0 (21.08.2026)

### New Features

**Ablöse-Rechner (Tools → Während Kredit)**
- Answers what it costs to repay every active loan today, and how much bitcoin comes back out of the collateral
- Repayment amount converted into every enabled currency, main currency first, including BTC and sats
- Because loans run in different currencies, the actual debt per loan currency is listed separately as soon as there is more than one — a EUR debt cannot be settled with CHF
- Shows the bitcoin needed at the current price, the total collateral with its fiat value, and what is left over if the repayment is taken out of the collateral; if the collateral does not cover the debt, the shortfall is named as such
- Closes with the total bitcoin holding afterwards — what remains of the collateral plus the bitcoin held outside the loans from the Portfolio tab — and names how the figure is composed. A shortfall enters with a negative sign, so it eats into the cold storage rather than being hidden
- Counts active loans only, and uses principal + interest — the origination fee was already paid when the loan was taken out
- Every active loan can be ticked in or out of the calculation, with **Alle** / **Keine** to switch the lot. All are selected to begin with, a loan added later joins on its own, and the selection survives price and currency changes. Each entry names the loan, its amount and its maturity date, ordered by maturity

**Top up the collateral of an existing loan**
- New **+₿** action on every loan, as a card button and in the table: enter an amount and a date and the collateral is raised
- Before confirming, the dialog shows collateral, LTV and liquidation price as they are and as they would be, plus how far the liquidation price drops in absolute terms and in percent
- Top-ups are kept as separate events with their own date, so the ledger shows bitcoin leaving the stack on the day it actually did rather than back-dated to the loan's start. Repaying the loan books the whole collateral back in one go
- The same optional transaction checkbox as elsewhere; for a loan that is already booked it is ticked by default, because leaving it out would put the ledger out of step

**Loans in the portfolio ledger**
- New checkbox in the loan form, off by default: saving the loan also creates the matching transactions — the collateral as a transfer out of the freely held stack, the origination fee as a fee entry, both dated to the loan's start date and priced at the stored BTC start price. The box resets to off every time the form is opened, and says so if there was nothing to book
- A loan entered as already closed also gets the collateral booked back in, so adding a past loan does not leave the stack permanently short
- The bookings stay linked to their loan and follow it: collateral, fee, date and status all keep up, closing a loan adds the return booking and reopening it takes one away, and a fee set back to zero removes its entry. The edit dialog carries the same box as state — unticking it removes the bookings, ticking it on a loan that has none creates them
- Deleting a loan removes its bookings too, and the confirmation dialog says how many before you confirm
- Only bookings the dashboard created are touched; transactions you entered yourself are never changed or removed
- Each booking's note names the loan and its ID, so a ledger entry can be traced back even after the loan has been renamed

**«BTC nach Schuldentilgung» in the Portfolio overview**
- New tile answering how much bitcoin would be left if the open debt were settled out of the stack: total holding minus the debt converted at the current price
- Names how much bitcoin the debt costs, or by how much the stack falls short of covering it
- Times the BTC price it comes to the net worth shown next to it — the same figure in bitcoin rather than fiat — and it matches the payoff calculator in Tools

**Rückblick — hat sich das Beleihen gelohnt?**
- New section in the statistics. Break-even says from which price a loan pays off; for a loan that is over, this says whether it did
- Per loan: the bitcoin you would have had to sell for the loan amount, what that bitcoin gained, the interest and fee it cost instead, and the difference — the verdict on borrowing rather than selling
- Two separate blocks. **Abgeschlossen** values each loan at the price on its repayment day; that result stands. **Laufend** values the running loans at today's price and moves with it, so the question «as things stand, has borrowing paid off?» has an answer too
- Each block carries its own total and hit rate — a settled result and a provisional one do not belong in the same sum
- Costs are always those of the full term, because the interest is owed to maturity either way. That makes the sign of a running loan agree exactly with the break-even shown on its card
- Loans without a stored start price are left out, and a price that cannot be resolved shows a dash rather than a guess

**Warning when maturities cluster**
- The maturity tiles show what is due within 7, 14, 30 … days, but not that three of those loans fall within eleven days of each other — which is the liquidity risk the sums hide
- A line under the tiles names the largest such group: how many loans, over how many days, the period, the total, and which loans. It turns amber once the group starts inside the countdown window and stays neutral when it is further out
- Closed and overdue loans are left out; among equally sized groups the larger amount wins

**Backup reminder**
- All data lives in this browser and nowhere else — clearing the site's data, a cleanup tool or private mode wipes it without warning. The dashboard now records when the last JSON export happened and says so
- Once per session it warns if the last export is older than the configured number of days, or if there never was one, with a button to export right there
- New **Datensicherung** card in the settings shows the age of the last backup and lets you set the interval; 0 switches the reminder off

**Repayment date on a loan**
- New optional field. The collateral return is otherwise booked on the maturity date, which is wrong for a loan repaid early — entering the real date moves the booking there, and it stays put instead of being derived again on the next edit
- Empty means the maturity date, as before. It only moves the booking: runtime, interest and the automatic close still work off the agreed term
- Travels with JSON and CSV export and import

### Improvements

- **One break-even definition**: break-even was calculated two different ways under the same name. The loan cards, the chart, the statistics and the Tools calculator answer «at what BTC price has holding beaten selling» and divide the cost by the bitcoin you avoided selling; the header stat and the roll-over tables divided the same cost by the pledged collateral instead — under Firefish's twofold overcollateralization about twice as much bitcoin, and therefore roughly half the distance above the start price. The two figures could not both be right, and the header disagreed with every card below it. Header and roll-over tables now use the hold-versus-sell definition as well, and the header's portfolio figure is weighted by loan volume so it matches the weighted break-even in the statistics
- **No more stand-in for a missing start price**: a loan with no stored BTC start price was filled in with the current price, which produced a «break-even» that simply followed the market. Such loans are now left out of the header figure — the tooltip says how many — and their bar in the break-even chart stays empty with a footnote explaining why
- **Effektiver Jahreszins** in the statistics was the plain interest rate annualised, which is the same number as the interest rate itself. It now includes the one-off origination fee, which is what makes it effective, and says so
- **Configured LTV thresholds are followed everywhere**: the heatmap legend and the threshold marks on the loan cards' LTV bars were fixed at 73 % and 86 % while their colours already followed the configured values, so after changing the thresholds the marks sat in the wrong place. The bar's scale also printed «75» where the mark was drawn at 73. Only the 95 % liquidation line stays fixed, because Firefish does
- **Roll-Over-Timeline with a real tooltip**: hovering a bar showed a plain browser tooltip with the name, amount and interest. It now opens a proper panel with the loan's name and ID, its place in the chain, status, amount, rate, term, the period with days remaining, interest, fee, total cost, amount due, and — while the loan is running — collateral, LTV and liquidation price. It stays inside the window at the edges, and tapping works where there is no mouse
- **Historic prices are fetched more gently**: the background prefetch asked for every needed date at once, 300 ms apart — far more than the free CoinGecko API tolerates, so it reliably walked into a rate limit. It now asks for one date at a time, skips dates the cache or the bundled price table already answer, and stops after the first rate limit instead of spending the remaining requests on refusals

### Bug Fixes

- **«Fälliger Betrag» differed depending on where you looked**: the origination fee is paid once in bitcoin when the loan is matched, so it is not part of what has to be repaid at maturity. Most of the dashboard followed that rule, but the table view, the sorting by «Fälliger Betrag», the «Nächste Fälligkeiten» tiles and the expiry notification added the fee on top — a 10'000 loan with 1'000 interest and a 250 fee read 11'000 on the card and 11'250 in the table. All of them now show principal + interest; break-even, which genuinely has to earn the fee back, still counts it
- **«Gewinn/Verlust durch Beleihen» ignored the loan's real fee**: selecting a loan loaded its actual origination fee and then immediately overwrote it with the generic 1.5 %-per-year estimate, so the result never used the fee that was actually paid. The loan's fee now wins over the estimate, a hint names where the value comes from, and clearing the loan selection returns to the estimate
- **Fee fields that could not be typed in**: in «Zu hinterlegende Sicherheit» and «Mit Kredit Bitcoin kaufen» the fee was refilled on every keystroke, so a manually entered fee never survived. Editing the field now marks it as manual; emptying it restores the automatic value. In «Maximaler Kreditbetrag mit Reserve» the fee field stayed permanently empty because the browser rejected its « BTC» suffix — it is a calculated value and is now shown as one
- **The «↺ Auto» reset link** next to the fee in «Gewinn/Verlust durch Beleihen» disappeared as soon as the tool currency was switched, leaving no way back to the automatic value
- **Tools break-even used today's BTC price for the fee**, so its result drifted away from the break-even shown on the loan card as soon as the market moved. It now uses the price at which the loan was taken out, the same basis as everywhere else
- **Verlängerungsszenarien charged interest on the fee**: the extension was calculated on principal + interest + fee, so the already-paid origination fee was interest-bearing for the whole extension
- **The currency breakdown under «Gesamtkosten»** valued the fee at today's BTC price while the tile right above it already used the price at which the fee was paid, so the two lines disagreed
- **CSV import lost a month**: the term was derived from the plain month difference between start and maturity, which loses a month whenever the maturity falls just before the anniversary — a loan from 01.03.2024 to 28.02.2025 was imported as 11 months and therefore with too little interest. The term is now the one whose calculated maturity comes closest to the imported one
- **A custom navigation order was lost on restore.** The sidebar order set in the settings was saved locally but never written to the JSON export, so restoring from a backup — or moving to another device — silently returned to the default order
- **The transaction ledger lists the newest entry first.** It was ordered oldest first, so the entry you had just made ended up at the bottom of a growing table. Entries sharing a date keep their order, and the balance is unchanged — it is a sum over all entries, not a running total per row
- **Notices were hidden behind the sidebar**: every message the dashboard shows — including the warnings about storage that could not be read or written — was placed at the very top left of the page, where the fixed sidebar covered all but its right-hand end. They now sit in the content area and are readable
- **The LTV history chart read the wrong day's price**: daily prices from CoinGecko are stamped at UTC midnight but were keyed by the local date, so west of Greenwich every entry landed on the previous day and each day's ratio was measured against the wrong price


---


## v1.6.0 (25.07.2026)

### Improvements

- **Loans without a stored BTC start price are now marked**: without a start price the fee's fiat value and the break-even have to fall back to the current BTC price — unavoidable, but until now invisible. «Meine Kredite» shows a chip counting the affected loans, following the active filter and naming how many of them carry a fee, and the fee value on such a loan is marked with ⚠ that explains on hover that today's price was used. Loans that do have a start price show which price their fee was valued at. Note that the Firefish statement CSV contains no start price, so imported loans are affected until the price is accepted once per loan

### Bug Fixes

- **Origination fee valued at today's price**: the fee is a fixed BTC amount paid when the loan is taken out, but its fiat value was recalculated at the current BTC price, so a sunk cost drifted with the market — the same 0.005 BTC fee showed 250 at BTC 50'000 and 500 after the price doubled. It is now valued at the BTC price stored for the loan's start date, which also corrects the break-even prices, the roll-over chain totals, the statistics and the CSV export. Hovering the fee on a loan card shows which price was used
- **Liquidation price in the Vor-Kredit and Powerlaw tools**: «Aktueller Liquidationspreis», the LTV calculator, the Bitcoin reserve tool and the Powerlaw liquidation tool approximated the 95 % liquidation threshold as «×1.05» instead of «÷0.95». They reported a liquidation price 0.25 % lower than the loan cards, the alarms and the other calculators do for the same position — the direction that makes a position look safer than it is. All tools now use the same definition, verified against a live Firefish position (7'156 USD due on 0.13972794 BTC liquidates at ~53'912 USD, i.e. at exactly 95 % LTV), and the two «Kursrückgang»-sliders no longer reach past the liquidation point
- **Collateral-Nachschuss-Rechner**: the calculator worked with the loan principal only, while every LTV elsewhere in the dashboard includes the interest. For a 10'000 loan at 10 % over 12 months with 0.2 BTC collateral it reported 50.0 % where the loan card reported 55.0 %, and it consequently understated every top-up — in a tight position it even answered «✓ Kein Nachschuss nötig» when collateral was in fact missing. It now uses principal + interest, and the input is labelled «Fälliger Betrag (Kredit + Zinsen)» accordingly
- **Collateral-Nachschuss-Rechner**: a loan with no collateral yet showed no result at all, which is exactly the case where the required amount matters most; it now reports the full amount needed
- **JSON import**: a backup whose main currency was not among its own enabled currencies was restored as-is. Nothing looked wrong at first, because the display falls back to USD for a currency that is switched off — but the setting stayed in place invisibly and took over the whole dashboard the moment that currency was enabled again. The import now falls back to USD, or to the first enabled currency


---


## v1.5.0 (24.07.2026)

### New Features

**Main Currency**
- New «Hauptwährung» select in Einstellungen → Bevorzugte Währungen: pick one of the currencies you have enabled and it becomes the primary currency across the whole dashboard — header stats, Übersicht, Meine Kredite, Statistiken, Roll-Overs, Portfolio, Stress-Test, every chart axis and the four chart titles that name a currency
- The Tools calculators and the debt chart's currency buttons start on the main currency instead of always on USD
- Multi-currency breakdowns lead with the main currency; it is left out only where the headline right above already states the amount in it
- Amounts are stored and calculated in USD internally and only converted for display, so switching the main currency is lossless and can be undone at any time
- The setting is saved with the other settings and travels with JSON export and import; switching a currency off that is currently the main currency falls back to USD or the first remaining currency


---


## v1.4.0 (24.07.2026)

### New Features

**New «Portfolio» Tab (₿)**
- Shows the entire Bitcoin position, not just the loans: total stack, cold storage vs. pledged collateral, open debt, monthly interest and interest as a share of the stack
- Net worth, stack LTV, leverage factor (✓ Ungehebelt / Moderat / Hoch / ⚠ Sehr hoch) and a liquidity buffer showing how many months of interest the cold storage covers
- «MC1-Reserve» — how much BTC would be needed to bring every loan back below MC1 — and a rebalancing hint for the target LTV
- Scenario table from −50 % to +50 % BTC price with stack value, net worth and both LTVs
- Exit calculator: the BTC price at which all loans can be repaid while keeping a reserve of your choice

**Transaction Ledger (Portfolio)**
- Record BTC transactions — Kauf, Verkauf, Transfers, Mining, Gebühr — with date, amount, optional price, fee and note
- Entries can be edited and deleted; the table shows a running balance
- The BTC reserve is derived from the ledger automatically; entering a different value by hand switches it to manual, and «Aus Transaktionen übernehmen» switches it back
- Transactions are included in JSON export and import

**Alarm Banner in the Header**
- The LTV alarm moved from the Overview into the header and is now visible on every tab; long texts scroll automatically

### Improvements

- **Configurable LTV thresholds** are now respected everywhere — colour bands, MC1 prices, the calculator and heatmap labels, the statistics and Portfolio tiles, the future simulation and the worst-case simulator used fixed 73/79/86 regardless of the settings
- **CSV import** handles quoted fields, both `,` and `;` as separator, and thousands separators — an amount like `10.000,50` was previously imported as 10
- **CSV export** can be imported again; name, fee, term, roll-over chain and BTC start price survive the round-trip
- **Navigation order**: entries missing from a saved custom order (such as the new Portfolio tab) are inserted instead of disappearing
- **Historic prices** are retried automatically when CoinGecko's rate limit is hit, and are fetched once per session instead of on every refresh
- **Settings**: the Portfolio tab can be chosen as the start tab, and LTV thresholds are checked for a sane range and order — importing unordered thresholds no longer silences the alarms
- **Mobile**: maturity and currency grids collapse to one column; no more horizontal overflow on the Overview

### Security

- **Fixed a cross-site scripting vulnerability.** Loan names, IDs, currencies and notes were rendered without escaping, so a crafted name — typed in or arriving in a shared JSON/CSV file — could execute code with access to all locally stored data. Every user-supplied text is now escaped

### Bug Fixes

**Data safety**
- Unreadable stored data is no longer overwritten with an empty list on the next page load; it is backed up and reported instead
- Failed saves (full storage, private browsing) are now reported instead of silently pretending success
- Damaged import files no longer break the dashboard permanently — invalid records are rejected and counted in the import message
- Transactions are no longer dropped when an import file contains no settings, and follow the chosen merge strategy
- Merging imports no longer creates duplicate loan IDs

**Calculations**
- LTV excluded the BTC fee in the alarms but included it in the loan list, LTV sorting, CSV export, the LTV chart and the timeline — the same loan showed 55.0 % or 57.5 % depending on where you looked
- The LTV calculator reported an LTV without interest and took its interest rate and term from the break-even calculator next to it; it now has its own rate and term fields
- The «Zukunftssimulation» reported today's LTV without interest, so it disagreed with the loan card for the same loan
- The stress test, its heatmap legend and the worst-case simulator printed fixed 73/79/86 prices and labels regardless of the configured thresholds
- The collateral top-up calculator suggested exactly the amount that triggers the margin call it was meant to avoid
- A loan was closed automatically on the morning of the day it was due; it now stays active until the day has passed
- The cash-flow chart skipped the current month, so a loan due in a few days appeared nowhere
- Adding months overflowed month ends: 31.08. + 6 Monate produced the 3rd of March instead of the end of February
- Dates were interpreted in UTC but displayed locally, shifting every date by a day west of UTC — combined with the auto-close rule this closed still-active loans a day early
- Roll-over chains ended at the loan that started last instead of the latest maturity, understating the runtime and overstating the effective rate up to threefold
- The chain break-even divided the cost by the collateral of all members, although a roll-over re-pledges the same bitcoin; without a stored BTC start price it now shows «—» instead of a figure that merely tracked the current price
- The roll-over simulation's effective annual rate ignored its own compounding, and the total fee in BTC was extrapolated from the first period
- The effective cost in BTC counted the fee at today's price instead of the amount actually paid
- «Gesamtkosten — aktive Kredite» included fees of closed loans; the maturity counters included loans repaid early
- Loan progress was based on 30-day months, so a loan could show «100 % vergangen» and «noch 5 Tage» at once
- A `Gebühr` transaction was deducted twice when both the amount and the fee field were filled
- A manually entered BTC reserve was silently reset as soon as a transaction was recorded

**Interface**
- Opening the Diagramme tab with no loans left every chart blank for the rest of the session, even after adding a loan
- When Chart.js could not be loaded (no internet, blocked CDN) the start-up routine was skipped entirely, so exchange rates were never fetched and nothing said why every figure used the built-in fallback rates
- Collateral, amount and interest rate could not be edited to 0 — the old value was silently kept
- Assigning a roll-over predecessor left the predecessor untagged, so the chain contained only one loan and the selection was lost on reopening
- Duplicate loan IDs are rejected instead of quietly breaking edit and delete
- The calendar marked long-past maturities in red as if they were due, and included closed loans
- A rate field cleared with the keyboard stayed empty for the rest of the session while calculations kept using the old rate
- Header tooltips kept showing old figures after the underlying loans were closed
- Multi-line notes no longer truncate a CSV import, and rows the parser cannot use are reported instead of dropped silently
- Stored loans that cannot be read (for example an invalid start date) are reported and preserved instead of disappearing
- In the LTV chart, selecting a loan could show a different one after loans were added or deleted, and new loans never appeared in the selector
- Editing, deleting or applying a historic price could hit the wrong loan after an import or deletion
- The «Aktuell» reference line in the break-even chart never appeared
- Duplicating a loan silently added the copy to the original's roll-over chain
- Reloading on the Portfolio tab fell back to the default tab
- The Overview LTV filter was not remembered
- «Einstellungen zurücksetzen» did not restore all defaults
- Entering a value in the Portfolio reserve field was impossible — it cleared itself on every keystroke
- Editing a rate in the header cleared the field while typing and could flash a false «Kredit liquidiert» warning
- Transactions are now shown with a minus sign for outgoing amounts, and a negative balance is flagged instead of hidden
- The MC1 note on loan cards was garbled once the threshold was breached
- Charts with more than eight loans or currencies used colours that did not match their legend
- The refresh button could stay disabled permanently, and a manually entered rate could be overwritten by a late-arriving price
- JSON export now contains the transactions
- Version numbers in the footer were out of date, and the Portfolio settings card showed its title twice


---


## v1.3.0 (22.03.2026)

### New Features

**Upcoming Maturities — Cumulative Debt (Overview)**
- New full-width card in the Overview below the four main cards
- Eight time windows: 7d, 14d, 30d, 60d, 90d, 180d, 1 year, 2 years
- Main value in USD; sub-line shows other active currencies
- Colour-coded: red ≤ 7 days, yellow ≤ 14 days
- Calculation: principal + interest only (no fees)

**Break-even BTC Price in Roll-Over Simulation**
- New column in the simulation table showing the BTC price at which collateral appreciation covers all costs (interest + fees) for each roll-over
- Total row shows the break-even across the entire chain, highlighted in accent colour

**Break-even BTC Price in Roll-Overs Tab**
- Same column added to the per-loan detail table in the Roll-Overs tab
- Per loan: `btcStart + costUSD / collateralBTC`; falls back to current BTC price if no start price is stored
- Total row uses the first loan's start price and total collateral across the chain

**Break-even BTC in Header Stats Bar**
- New stat showing portfolio-wide break-even BTC price (all loans, active and closed)
- Displays distance in % (green = above break-even, red = below) and the exact price
- Tooltip lists all loans individually with their break-even price and distance
- Active loans marked with ●, closed loans with ○

**Liquidation Price in Overview Risk Card**
- New rightmost tile «Next Liq. Price» in the Risk card
- Shows the nearest liquidation price (95% LTV) across all active loans with collateral
- Colour-coded by distance: red < 5%, yellow < 15%
- Sub-line shows distance in % and the loan name

### Improvements

- **Header stat «Next Maturity»**: fälliger Betrag (due amount) moved to hover tooltip, consistent with other stats
- **Header stat «Next MC»**: renamed from «Distanz MC1» to «Distanz nächster MC»; label now shows MC1/MC2/MC3/Liq. dynamically based on current LTV of the most critical loan; also shown in tooltip per loan
- **Overview Risk card «Next MC»**: label updates dynamically (MC1 → MC2 → MC3 → Liq.) as thresholds are breached; distance shown instead of «Puffer»
- **Statistics tab**: `.mc` tiles now have `border: 1px solid var(--border)` and `border-radius: 12px`
- **Upcoming Maturities grid**: 8 equal columns `repeat(8, 1fr)` — all time windows same width
- **Upcoming Maturities currency**: main value always in USD; other currencies in sub-line

### Bug Fixes

- **Alarm banner**: LTV calculation now uses principal + interest only (`toU + intU`), fees excluded — affects all thresholds in `checkAlarms` and `renderNextAction` (13 occurrences corrected)
- **Overview Risk card «Next MC»**: was always showing MC1 price regardless of current LTV; now correctly advances to next unbreached threshold
- **Overview Risk card «Next MC»**: was using `dueU()` (includes fees) for LTV calculation; corrected to `toU + intU`
- **Liquidation banner**: LTV ≥ 95% now correctly triggers «Kredit liquidiert» with separate banner state; MC3 range narrowed to 86–95%


---

 
## v1.2.0 (17.03.2026)
 
### New Features
 
**BTC Price History (Hybrid)**
- Hardcoded daily price array `BTC_HIST_PRICES` for Jan 2022 – Dec 2025 (~6 KB, ±$5 accuracy)
- Lookup order: localStorage → hardcoded → CoinGecko API (fallback only)
- CoinGecko is never called for loans with start dates in 2022–2025
 
**BTC Start Price Suggestion in Forms**
- When a start date is entered, a hint appears: «Rate on DD.MM.YYYY: $X'XXX [✓ Accept]»
- Applies to both the new loan form and the edit modal
- If a loan without `btcStart` is opened for editing, the suggestion appears immediately
- Error states: ⏳ Loading… / ⚠ API limit / ⚠ Rate not found
 
**Open Debt (BTC) in Header Stats Bar**
- New element shows total debt in BTC (`₿X.XXXX`)
 
**Customisable Navigation Order**
- New «Navigation Order» section in Settings → Display & Navigation
- Items can be reordered via drag & drop or ▲▼ buttons
- Applied immediately to the sidebar and saved to localStorage
- «Settings» is pinned at the bottom and cannot be moved
 
### Improvements
 
- **Time axes**: all charts with a time axis now extend to latest maturity + 2 months
- **Today marker**: red dashed vertical line in all time-axis charts (Monthly Interest, Cashflow, Debt vs. Collateral, Debt History)
- **BTC axis**: second Y-axis (right, gold) showing debt in BTC in Debt History and Debt vs. Collateral charts, using historical prices for past months
- **Header MC1 distance**: now shows price and loan name, e.g. `12.3%  ($74'500) Loan A`
- **Stress Test**: BTC price heatmap moved here from Charts tab; order: Scenarios → Heatmap → Worst-Case Simulator
- **Default nav order**: Overview → My Loans → Charts → Statistics → Calendar → Timeline → Roll-Overs → Stress Test → Tools → Settings
- **Overview**: `#ov-ltv` rendered as responsive grid (`auto-fill, minmax(340px, 1fr), gap: 1rem`)
- **List view**: Roll-Over badge shows 🔗 symbol only with «Roll-Over» tooltip; click navigates to Roll-Overs tab
- **Tool loan dropdowns**: active loans sorted ascending by maturity, closed loans descending at the bottom (all 4 dropdowns)
- **Roll-Over Simulation**: new start date field, auto-filled on loan selection
- **Effective Cost (BTC) chart**: now uses `btcHistPrice()` instead of dead `window._ffdHistPrices` code
 
### Bug Fixes
 
- Dark mode setting not saved — `cfg.darkMode` is now persisted; `se()` reads from `cfg` instead of the DOM class
- Debt vs. Collateral: debt now includes interest (was: principal only); closed loans hidden from today onwards
- Debt vs. Collateral: all 3 tooltip values now visible simultaneously (`interaction: {mode: 'index'}`)
- Axis label colours missing in Debt History and Interest Cost charts
- `btcHistPrice` error handling now distinguishes 429 / 401+403 / other errors
- `defaultCfg` on reset now includes `navOrder` — nav order is correctly restored on reset
- `se-default-tab`: Roll-Overs (`ro`) was missing as a dropdown option

 
---


## v1.1.0 (17.03.2026)

### New Features

**Roll-Over Chains**
- New `chainId` field links multiple loans into a roll-over chain
- Dropdown for chain assignment in loan creation and editing (incl. amount)
- «🔗 Roll-Over» badge on loan cards with direct navigation to the tab
- New «Roll-Overs» tab with chain overview, summary tiles, detail table and effective annual rate

**Tool: Roll-Over Simulation**
- Simulates multiple consecutive roll-overs with correct compounding logic
- Fee calculated automatically (1.5% p.a. × term)
- Select an active loan to auto-fill all fields

**Tool: Future Simulation**
- Simulates collateral value and debt development at a future BTC price
- Optional target date and extension interest rate for already matured loans
- Line chart + detail table with LTV, MC1 price and net P&L

### Improvements

**Statistics: Break-even**
- Break-even average and weighted break-even added to the «Efficiency» section
- Shows whether loans were worthwhile compared to a direct sale of the BTC

**Import / Export**
- `chainId` integrated into JSON import/export and CSV export

**Mobile**
- Sidebar footer (version, links) now visible at the bottom of the page on mobile

### Bug Fixes
- Inactive tool sub-tabs were not hidden correctly
