# SOPtracker – Order tracker for the sales office

One page, `index.html`, served by GitHub Pages at
https://luke5446.github.io/SOPtracker/. Type a sales order number and see the
order, what is in stock, what is missing and why (works order, container,
supplier PO, or nothing on order), the date it was added to Sage, the promised
date and the expected completion date. Tibard and Oliver Harvey, intercompany
orders left out.

## Tabs

- **Find an order** – SO number (leading zeros optional), or a customer, their
  order ref or a product code. Click a line to see every live order that wants
  the same code, in the order the stock goes out.
- **Late & at risk** – live orders past their promised date (late) or whose
  cover arrives after it / on an unknown date / not at all (at risk), split
  into **Bought in**, **Made in house** (works order or Clockwork container,
  including codes usually bought from Clockwork that have a works order on)
  and **Waiting on both**. Tiles filter; each group exports to CSV. The late
  tiles split by what is waited on: production (works order or special make
  with no WO) and suppliers (container or supplier PO, Clockwork included).
  **Bought in – no PO raised** lists late or at-risk orders with a bought-in
  line that has nothing on order at all, for the office to raise the PO. Since
  v2.22 it is two tiles, **stock held** and **not stock held** (Sage analysis
  code 3 / OH website flag), as two different people chase each list.
  **Can ship in full today** (v2.12) lists the live orders the warehouse can
  pick and send complete now, oldest promised date first.
  **Date change** (v2.21) lists part-shipped orders where everything left is
  on a supplier PO or container landing after the promised date, with a
  suggested new promised date (customers that can't part ship are left out).
  **Can't part ship – PO too late** (v2.21) lists no-part-ship orders with a
  bought-in line whose PO lands 7+ days after the promised date (threshold in
  Settings), so the office can move the date or ask the customer to drop the
  line.
- **Can jump the queue** – orders that could go out in full by borrowing stock
  held for an order that cannot go out anyway. Shows the lender, what it is
  waiting on and whether the next delivery of the code backfills it in time.
  Nothing here changes Sage; it is for the sales office to decide.
- **All live orders** – every live order with its status and expected date.
- **Despatched today** (v2.32) – orders and units despatched so far today,
  paste by paste, with a rolling daily history and CSV export. Each paste is
  compared with the paste before: an order counts as despatched when its Sage
  despatched quantity went up or it left the live list (a cancelled order
  leaves the list the same way). Sage has no pick record, so "allocated,
  waiting" (stock Sage holds against a live line) is the nearest thing to
  picked. Anything despatched after the last paste of a day (about 16:30)
  counts to the following day. Published as
  `despatch-log.json` when Publish for team is pressed; the phone widget and
  the KPI app can read that file.
- **Data** – where each feed came from and when.

## Data

1. **Sage** – `ordertracker_live.sql` (the POtracker query with every product
   line on a live order, the comment and free text lines on those orders, and the stock row
   for each code in both companies plus its BULK item). The sales manager refreshes the Excel query, copies columns
   A to AD, opens the page with `?edit`, presses **Paste today's data** and
   then **Publish for team**. Everyone else opens the plain address.
2. **Works orders** – the production planner's published `data.json`
   (`WOs`, `smPending`, buffer `rows`), read when the page opens.
3. **Containers** – the stock planner's published `data.json` (`cPOs`),
   read when the page opens.

Who gets what, per code: Sage allocation on the line; free stock to the oldest
promised date first (then order date, SO, line – the planner's rule); a
special-make works order raised for the line; the back-to-back PO Sage
generated from the order; live works orders oldest raised first; containers in
landing order (+1 working day); purchase orders by date; anything left is
"not on order". Made-in-house codes pool Tibard + BULK + OH stock (Settings
can switch this off); bought-in codes are per company. **Contested** marks a
line that has stock only because it is older than another order that goes
short on the same code.

## Publishing

Same as POtracker: a fine-grained GitHub token on the publishing PC with
**Contents: read and write** on this repo, pasted once via **Set up this PC**.
`data.json` holds the last published paste; viewers read it. Settings are
published with it. A PC that has not pasted today takes the published data when
it is newer than its own.

### Changing a works order's due date (v2.0)

In `?edit` every works order shown against an order line has a pencil (✎).
Click it, pick the new date, Save: the tracker shows the new date at once and
recalculates the order's expected date; the header counts the changes waiting
to be published. **Publish for team** then writes each change into the
production planner's `data.json` in `Luke5446/Tibard-Productionplan`: the
latest file is read from GitHub, only that works order's `due` is changed
(stamped `dueSetAt` and `dueSetBy: "ordertracker"`), and it is put back. The
planner picks the new date up when its editor page opens, and again just
before its own publish, so the change survives. A date the planner moved
after the tracker's change is kept, and the tracker says so.

The planner repo needs a token that can write it. A fine-grained token made
for this repo alone cannot, so **Set up this PC** asks for a second, optional
planner token (Contents: read and write on `Tibard-Productionplan`); left
empty, the main token is tried. If GitHub refuses, the change stays on this
PC and Publish can be pressed again once the token is right.

### Expected dates on the embroidery list (v2.4)

Most embroidery orders have no works order, so there is no due date to move.
In `?edit` each row on the embroidery & transfer list (and the order card of
an embroidery order) has a pencil (✎) by its Expected date: pick the date
agreed at the production meeting, Save. It replaces the worked-out date on
that list, the CSV export and the order card, in green (red when it is after
the promised date). Changes are kept on the PC (`ordertracker_embexp`) and
**Publish for team** sends them inside `data.json` (`embExp`), so the
view-only page shows them and the sales office can put the date on the Sage
order as the new promise date. "Remove date" brings the worked-out date back.
Dates for orders that are no longer live are dropped on the next load.

### Customers that can't part ship (v2.9)

Sage 200 carries a per-customer **No part despatches** flag. The customers
with it set are kept in `no-part-ship.json` (one entry per Sage account:
`co`, `acct`, `name`, `group`; `co` blank means either company), read when
the page opens. Their orders show a red **⛔ No part ship** pill and a light
red row on every list and on the order card, and the **can't part ship**
tile on Late & at risk lists every live order for them (late count and
how many are still waiting on something). The CSV exports gain a
**Part ship** column. The file is the record for the future WMS.

To update it, in `?edit` press **Can't part ship list**, paste the Sage
report (Customer No Part Despatches List, as it comes) or edit the lines
(account, name, group, company – tab separated) and Save. The whole list is
replaced and written straight into the repo with the publishing token
(downloaded for upload when there is no token). Until GitHub takes it the
list stays on that PC (`ordertracker_nops`). The file can also be edited by
hand in GitHub. The flag is not in `ordertracker_live.sql` yet; once the
Sage column holding it is confirmed it could ride along with the daily
paste instead.

### Can't ship reasons (v2.36)

On the **Can ship in full today** list the warehouse ticks the orders that
are not going out and picks a reason from **Can't ship – why?** (No stock –
Sage shows stock but it is not on the shelf; Needs EMB / transfer; Customer
request; After cut-off; Site closed / no collection; Other, with a note),
then **Mark ticked**. Those orders move to **Not shipping – reason given**
under the list, leave the pick list print and the **Sent next day** KPI,
and the KPI table counts them by reason (CSV has a column per reason).
An order carried over with **no** reason still counts as not picked and
packed in time. Tick a held order and mark again to change the reason, or
**clear** it.

Two reasons are automatic and never stored (v2.37: they show as a red pill on the Can ship row and count the order out of the KPI, but the order stays on the list until someone picks a reason on its row): **After cut-off** for an order
entered at or after the cut-off time (Settings, 13:00) on the paste day –
column AE of the paste, `SOPOrderReturn.DateTimeCreated` – which comes back
the next working day; and **Site closed / no collection** from the first
closed day up to the day before the **first stock despatch** date (Settings,
4 Jan 2027; the EMB first despatch of 5 Jan is separate). A manual reason
beats an automatic one.

Reasons are kept in `ship-reasons.json` in the repo
(`orders[key] = {co, so, r, n, d, until}`), written straight away with the
publishing token like the can't-part-ship list, so every PC sees them within
minutes. The marking controls show in `?edit` or on any PC that has the
token; without a token the marks stay on that PC (`ordertracker_noship`)
until one is added. On save the file is tidied: expired holds, marks over
90 days old and orders that have shipped are dropped. In the shippable log
an order's clock restarts on the day a hold ends (`hd`, `rs`), and an order
that left the live list while held is logged as `heldGone`, not `sent`.

## Later

Built so the Sage paste can be swapped for a live Sage link when the apps move
on-prem: the model is built from three plain feeds (SO/PO/STK rows, works
orders, containers) and nothing else.

## Changelog

- v2.37 (24 Dec 2026) – can't-ship follow-ups: the automatic flags (After
  cut-off, Site closed) now stay on the Can ship list as a red pill and only
  drop an order to **Not shipping** when someone chooses a reason; a reason
  drop-down on every row (blank = back on the list); new reason **Booked in
  after 15:00**; dragging over a code to copy it no longer opens the order;
  new **Late supplier POs** tile (requested date passed, stock outstanding,
  grouped by PO with the live sales orders waiting on it, CSV); the late tile
  reads "late sales orders waiting for a supplier PO".

- v2.36 (24 Dec 2026) – **Can't ship reasons**: tick orders on the Can ship
  list and say why they are not going (no stock / needs EMB / customer
  request / after cut-off / site closed / other + note). They move to a
  **Not shipping – reason given** list, leave the pick list and the Sent
  next day KPI, and the KPI counts them by reason. After-cut-off orders
  (new paste column AE = entry time, Settings cut-off 13:00) and no-collection
  days (24 Dec–3 Jan, first stock despatch 4 Jan, Settings) are marked
  automatically. Kept in `ship-reasons.json`. Older A–AD pastes still load.

- v2.33 (22 Dec 2026) – despatch log: anything despatched after the day's
  last paste now counts to the **following day** (the last paste is about
  16:30, after despatch; the warehouse starts 8:30 and the first paste is 9:00).
  The 10:00 cut-off is gone and the seeded history is rebuilt on the new rule.
- v2.32 (22 Dec 2026) – **Despatched today** tab and `despatch-log.json`.
  Every paste on an editor PC is compared with the one before it to count the
  orders and garment units despatched since (charge lines and intercompany
  orders left out), with running totals per paste, a 120-day daily history and
  the stock allocated in Sage but not yet despatched. The log is kept on the
  editor PC (`ordertracker_desplog`) and published next to data.json; the PC
  reads the published copy before each paste, so two PCs pasting share one
  count. Seeded with 17, 18 and 21 Dec from the published pastes.
- v2.30 (21 Dec 2026) – the **Can ship once booked in** list (and its CSV) now
  follows the *No EMB / transfer, no stock clash* tick, so an embroidery order
  whose EMB works order is complete but not yet booked into Sage (e.g. OH 118813)
  no longer appears under the No EMB view.
- v2.29 (21 Dec 2026) – **shippable-but-not-sent log** for a warehouse KPI.
  Each paste day, every order on the *No EMB / transfer, no stock clash* list is
  logged with the first day it appeared. The Can ship list gains a **Shippable
  since** column, a **Not sent – shippable before today** filter and a *Sent
  next day – KPI* table (per paste day: clean orders, carried over from earlier
  days, sent since the last paste, % sent within one working day, average
  working days waited). Kept on the editor PC (`ordertracker_shiplog`) and
  published in data.json as `shipLog`; the CSV export carries the two new
  columns. The log only moves when the daily paste is published.
- v2.28 (21 Dec 2026) – a logo typed into the garment line's own description
  (e.g. "Black S/S Stud Fasten Chef Jacket Sz Large + Las Iguanas Logo & (NAME /
  TITLE) In orange" on a plain stock code) now counts as embroidery, so the order
  is left out of the **No EMB / transfer, no stock clash** list and shows on the
  embroidery list. Branded stock codes whose Sage stock description already
  names the brand or logo (NHSP dresses, Bella Italia tees) are still plain stock,
  and so are screen-printed logos (bought in already printed).
- v2.27 (17 Dec 2026) – a Tibard line for a code bought from Oliver Harvey
  (preferred supplier OLIVER, e.g. Birkenstock clogs) is now covered by **OH's
  own supplier PO** when OH has no shelf stock, after OH's own orders take their
  share. Before, the line showed "bought in – needs a PO" until the overnight
  routine raised the Tibard PO on OLIVER, which only happens after the despatch
  (SO 877532 / 877623 vs OH PO 19231). Shown as "on OH PO 19231 (Oliver Harvey's
  PO)" with the PO's due date; the OH PO rows were already in the paste.
- v2.26 (14 Dec 2026) – silent OTIF log for the Operations KPIs app. The editor
  PC logs every live order from the daily paste into `otif-log.json` (published
  with Publish for team, next to data.json): the promised date the order was
  first seen with (later Sage date changes are counted, never followed), the
  day it first went past that date with the reason the tracker saw (on hold /
  no PO raised / Clockwork container / supplier PO / needs a works order / in
  production / embroidery or transfer / awaiting Sage book-in / in stock, not
  picked) and whether the goods were on the shelf on the due day, and the day
  it left the live list. Closed orders roll into monthly totals once the month
  after they closed has ended. Nothing is shown on this page; the KPI app reads
  the file. Intercompany orders are left out; viewers log nothing.
- v2.25 (10 Dec 2026) – EMB despatch date tile lists **problem orders only**:
  EMB / transfer orders placed from the cut-off whose despatch date is later
  than the Sage promised date. Orders already promised on or after it drop off.
- v2.24 (10 Dec 2026) – **sales name under the order number.** Every order
  list and the order card show who put the order on in Sage (column AD of
  the paste, Sage's "created by" login). Settings → Sales names maps a login
  to a display name (amanda = Amanda Harris); unmapped logins are tidied
  automatically (jaime-leigh.thompson → Jaime-Leigh Thompson, Import → Web).
  The name is searchable in the filter box. No change to the paste or SQL.
- v2.23 (9 Dec 2026) – **EMB despatch date** tile (purple) on Late & at risk:
  big date = despatch date for an EMB order placed today, red flag when any
  order lands after its promised date.
  Embroidery / transfer orders placed from 10 Dec 2026 get a despatch date =
  10 working days after the order date, skipping weekends, bank holidays and
  the shutdown 24 Dec–3 Jan; anything landing before the first despatch day
  (5 Jan 2027) moves to it. Red when later than the Sage promised date. Quick
  date checker above the list, CSV export, date on the order card. Lead time,
  cut-off, shutdown and first despatch are in Settings.
- v2.22 (7 Dec 2026) – **back-to-back POs stay with their own order.** A PO
  Sage raised from a sales order (linked in MMS123BackToBackPO, or carrying
  the SO number in its supplier reference, e.g. "874435 Import") is reserved
  for that order's line before the date-order pass, so an order promised
  sooner can no longer take it (SO 874435 / PO 710150). Units the linked line
  does not need go back to the pool. **Bought in – no PO raised** tile split
  into stock held / not stock held.
- v2.20 (1 Dec 2026) – **warehouse pick list** from the Can ship in full
  today list: a tick box per order (and one in the header to tick every
  order shown), then **Print pick list** prints one tidy Sage-style picking
  document per ticked order: company, service (NextDay etc. when an order
  analysis code or note names one), dispatch date, invoice account, delivery
  address and contact, account ref / SO / order date / customer order / due
  date / created by, then the lines with the bin (from BinFinder's
  `stock.csv`, read on page open), stock ID, description, ordered, to pick
  and a tick, with the order's comment and free text lines in sequence, and
  a signature strip. The query gains a fifth row type, **DEL** (one per live
  order, the delivery address pipe-packed in column E, both companies);
  the A–AD layout is unchanged, older pastes load with the address line
  blank on the print, and POtracker skips the row. Refresh the Excel query
  after merging. Reference copies of Sage's own OH pick lists are in the
  project files under `wms/templates/`.
- v2.19 (1 Dec 2026) – OH web orders with a name embroidery (customer ref
  `OHEMB-…`) showed as plain stock orders. Their free text line reads
  "Beth Worrall - Right Chest As Worn - Evening News Font In Burgundy", with
  none of the logo / name / text words the free-text test looked for, so the
  garment was never badged EMB and the order sat on Can ship in full today
  even with the No EMB toggle ticked. The free-text test now also takes
  placement and font words (as worn, chest, sleeve, bib, font, script), and an
  `OHEMB-` customer ref marks the order as embroidery on its own.
- v2.18 (1 Dec 2026) – **No EMB / transfer, no stock clash** toggle on the Can
  ship in full today tile. Ticked, the list and its CSV leave out orders with
  embroidery or a transfer still to do and orders with a contested line (stock
  held only because the order is older than another live order that goes
  short), so the warehouse can pick what is left without taking stock from
  anyone. The badge on the toggle shows the count. Stored data unchanged.
- v2.17 (30 Nov 2026) – **Paste no longer freezes the page.** The paste is
  caught on the clipboard event, blank rows (a whole-column Excel selection
  brings a million rows of tabs) are dropped there, and only an 8-row preview
  goes into the box. Before, the browser tried to lay out the full paste in the
  textarea and Chrome showed "Page Unresponsive". Processing itself takes well
  under a second. Stored keys and the A–AD layout are unchanged.
- v2.16 (27 Nov 2026) – **BULK codes retired.** Clockwork container stock
  now sits on the home codes in HOME (the BULK codes were written off into
  them on 27 Nov 2026). A code the stock planner tracks counts as stock held,
  so a Clockwork code is never read as a special make once its BULK record
  goes. The BULK pooling in the page and `ordertracker_live.sql` is left in
  place and harmless (the BULK rows are empty); it can be dropped once the
  BULK items are deleted from Sage.
- v2.15 (25 Nov 2026) – **Full works order quantity on the line.** The WO
  pill now reads "6 of 60 on WO-1857 · due 27 Nov" instead of "6 on WO-1857",
  so sales can see the whole WO without opening the pencil. The same figure
  appears as "WO-1857 (60 on WO) due 27 Nov" in the Waiting on / Garments
  columns of the lists and the production list. The quantity is the WO's total
  of that stock code (all sizes); a special make shows its own total.
- v2.14 (25 Nov 2026) – **Planner feeds kept fresh.** The works orders
  (production planner) and containers (stock planner) were only read when the
  page opened, so a tab left open all day showed a line as "needs a works
  order" after a WO had been raised for it (OHAP3005248L on SO 876066, covered
  by WO-2024). The tracker now re-reads both feeds after every data paste,
  when the tab comes back into view (if the last read is over 5 minutes old)
  and every 15 minutes while it is in view. The WO/container matching itself
  was right.
- v2.13 (25 Nov 2026) – **Which lines get the logo.** `ordertracker_live.sql`
  now returns the free text lines on each order (row type `TXT`, LineTypeID 1:
  the web "personalisation ... logo" lines and typed embroidery / transfer
  notes). The tracker ties each free text line, logo / text application
  charge line and transfer line to the garment line(s) printed just before it
  in Sage (by quantity; a charge typed above its garments is matched to the
  lines that follow; logo origination is one-off and skipped). The order card
  shows an **EMB** / **Transfer** pill and the instruction under each garment
  that gets one. On the embroidery list the Embroidery / transfer column has
  an EMB pill (orders whose embroidery is only on a free text line are now
  listed too), and the Garments column lists the garments that get the logo or
  transfer with whether they are in stock, then lines that are only short of
  stock as **No EMB**. Until the new query is pasted the Garments column
  works as before and says so. Settings and stored data unchanged; POtracker
  skips the new row type.
- v2.12 (24 Nov 2026) – **Can ship in full today** tile (green, first on Late & at risk) and header count: live orders where every line still to go is in stock now (Sage allocation, free stock to the oldest promised date first, OH shelf stock). Sage only allocates at despatch, so the allocated column is not relied on. A second list shows orders that can go once completed works orders are booked in. Can't part ship customers are marked. Recalculated with every data paste; CSV export.
- v2.11 (23 Nov 2026) – Late & at risk lists: the Waiting on column shows one line per item, "qty × code · WO / container / PO and date", like the production 10-day list. Overdue or missing cover shown in red.
- v2.10 (18 Nov 2026) – Tibard codes bought from Oliver Harvey (Sage
  preferred supplier OLIVER, e.g. clogs) are covered by OH's shelf stock.
  The warehouse picks OH stock and despatches it in Tibard; Sage's overnight
  routine raises the Tibard→OH back-to-back PO afterwards, so these lines
  used to show "not on order – needs a PO" and land on the no-PO tile. They
  now show **OH stock** (counted as in stock, after OH's own orders take
  what they need); only the part OH cannot cover is still flagged. No query
  or layout change.
- v2.9 (17 Nov 2026) – customers that cannot take part despatches (Sage
  flag, 42 accounts from the Sage report) are listed in `no-part-ship.json`;
  their orders get a ⛔ No part ship pill and light red rows everywhere, a
  **can't part ship** tile on Late & at risk, a sentence on the order card
  and a Part ship column in the CSVs. Editor button to replace the list.
- v2.8 (12 Nov 2026) – comment lines typed on the Sage order show under the
  item lines on the order card (a 💬 count sits in the card heading). The
  query gains a fourth row type, **CMT** (comment lines, LineTypeID 3, text
  in column E); the A–AD layout is unchanged and older pastes still load.
- v2.7 (11 Nov 2026) – the v2.6 POs tile is replaced by **bought in – no PO
  raised (late or at risk)**: late or at-risk orders with a bought-in line
  that has nothing on order, from the daily paste as it is. The suppliers
  tile already covers orders waiting on a PO that exists.
- v2.6 (11 Nov 2026) – a fourth late tile for orders waiting on supplier POs
  (replaced in v2.7).
- v2.5 (11 Nov 2026) – works orders marked complete on the production
  planner but not yet booked into Sage now show on the order line as
  "made – awaiting Sage book-in" and count as stock until 7am the next day
  (the planner's pipeline rule). Special makes tie back to their own order
  line; stock codes pool by code after free stock.

- v2.4 (11 Nov 2026) – editable Expected date on the embroidery & transfer
  list, set at the production meeting and published to the view-only page
  (`embExp` in data.json) so the sales office can update the Sage promise date.
- v2.3 (10 Nov 2026) – the embroidery list now includes orders with transfers
  to apply: a transfer line still to go (Sage product group 53 with "transfer"
  in the name or an ID/TX code; tax tabs left out) or a DTF: / Print: order
  reference. Transfer lines show with a Transfer pill and their quantity.
- v2.2 (10 Nov 2026) – an order due today whose goods are still in production
  (on a works order, a special make with no works order yet, or a made-in-house
  code with nothing on order) now counts as late. Two new tiles on Late & at
  risk for the morning meetings, each one list in promised-date order with CSV
  export and print: **production list** (late or due in the next 10 working
  days, goods still in production or needing a works order) and **embroidery
  list** (same dates, orders with an embroidery charge line still to go –
  LOGOAPPLICATION, TEXTAPPLICATION, LOGOORIGINATION – an EMB: order reference
  or a line on an embroidery-only works order; shows the logo details and
  whether the garments are in stock). Transfers / print are not counted. No
  change to the Sage paste or stored data.
- v2.1 (9 Nov 2026) - opening an order from a list scrolls the order card into
  view (it sat below the header, tabs and Find box, out of sight on a small
  screen), and the back arrow returns to where the list was scrolled to.
- v2.0 (9 Nov 2026) – works order due dates can be changed from the editor
  (pencil beside the works order on an order line). Publish for team writes the
  change into the production planner's data.json, touching only that works
  order's due date; an optional second token for the planner repo in Set up
  this PC.
- v1.9 (9 Nov 2026) – the Find box searches as you type: 874 lists every order
  containing 874, each further digit narrows the list, and the full number
  shows just that order. Find / Enter still work; the box keeps the cursor.
- v1.8 (9 Nov 2026) – two more tiles on Late & at risk: late orders waiting on
  production (a works order, or a special make with no WO yet – Clockwork not
  counted) and late orders waiting on suppliers (a container or supplier PO,
  Clockwork included). An order waiting on both shows in both.
- v1.7 (9 Nov 2026) – the back arrow now steps back: an order opened from a
  search list returns to that list, one opened from another tab returns to that
  tab; with nothing to go back to it clears the search as before.
- v1.6 (9 Nov 2026) – back arrow (←) beside the Find box, shown once a search
  or order is on screen. It clears the search and returns to the blank Find
  tab, the same as the × in the box. Asked for by the sales office.
- v1.5 (6 Nov 2026) – clearing the Find box (backspace or its ×) clears the
  results straight away; before, the last search stayed on screen until Find
  was pressed again.
- v1.4 (6 Nov 2026) – Special makes tile on Late & at risk: orders with a
  made-in-house line whose code is not stock held in Sage (or that the planner
  lists as a special make), with how many are still in production. SM pill on
  the order and the line. Orders needing embroidery: planned for later.
- v1.3 (6 Nov 2026) – the Find an order tab opens blank: just the search box
  until you type an order number, customer, order ref or code. The late /
  at-risk counts are on the Late & at risk tab.
- v1.2 (6 Nov 2026) – whole-column pastes from Excel bring 150,000+ empty
  rows with them, more than the browser will store, so Publish found nothing
  saved ("Paste today's data first"). Blank rows and the header are now
  dropped on load, Publish sends the paste held in memory, and a paste the
  browser cannot keep says so and still publishes.
- v1.1 (6 Nov 2026) – tested on the first real paste (6,127 SO lines).
  A works order or PO whose date has passed and is still not in now makes
  the line **at risk** and shows "overdue"; proforma and web accounts
  (PROFORMA, PROFEURO, XONLINE) show the customer's name from the order
  reference. SQL rewritten to read each Sage table once (table variables)
  and run without locks.
- v1.0 (6 Nov 2026) – first version: find an order, late & at risk in three
  groups, can jump the queue, all live orders, Sage paste + planner data.

## Wagamama code switch (wagamama/)

`wagamama/index.html` is a sales office dashboard for the Wagamama T-shirt
codes: https://luke5446.github.io/SOPtracker/wagamama/ (`?edit` for the
editor). It reads this repo's published `data.json` (so there is nothing extra
to paste) and shows every open Wagamama line that is short on the code the
customer ordered, which alternative code in the same colour and sleeve length
has the stock (same size first, then a size up or down), a "Switch in Sage"
checklist, and Sage write-off / add-stock files for stock moved between codes.
Decisions are published to `wagamama/decisions.json` with the same token.
`wagamama/wagamama_live.sql` is a stand-alone Wagamama-only version of the
query for SQL 1.xlsx. From tracker SQL v2.9 (19 Nov 2026) `ordertracker_live.sql`
returns a STK row for every WAGTS stock item, on an order or not.
