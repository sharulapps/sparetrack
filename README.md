# SpareTrack

Spare part management PWA (single-file `index.html` + Firebase), hosted on Cloudflare Pages.

## Layout

```
public/              ← Cloudflare Pages output dir (everything here is public)
  index.html         the app
  manifest.json      PWA manifest
  sw.js              service worker (cache: sparetrack-v2)
  _headers           Cloudflare Pages headers
  icon-192.png, icon-512.png
  tutorials/         Help videos (*.mp4, *.jpg posters, tutorials.json) — demo data only
tools/
  setup-tool.html    config patcher for new customers — NOT deployed, open locally
```

## Deploy (Cloudflare Pages)

- Framework preset: None
- Build command: (empty)
- Build output directory: `public`

When you change cached files, bump `CACHE` in `public/sw.js` so clients pick up the new version.

## Help videos

The **Help** menu (and "How to use SpareTrack" on the sign-in screen) plays the videos in
`public/tutorials/`. They are recorded on Firebase emulators with a demo company (ABC Sdn Bhd),
never live data, by `tools/record-tutorials.mjs` in the sharulapps/sparetrak repo:

```bash
# in sparetrak, with this repo checked out next to it
TUT_APP=../sparetrack/public TUT_OUT=../sparetrack/public/tutorials npm run tutorials:v1
```

## Part Lifespan

OUT / RETURN / Request OUT have an optional **Machine / Location used** field (stored as `machine`).
**Reports → Part Lifespan** shows, per part + machine, the days between OUTs (average / min / max), estimated use per year,
last OUT, **Next change** (overdue / within 14 days) and "Failed early". RETURNs cancel the latest
earlier OUT, same-day OUTs count once, stocktake adjustments are ignored. Export Excel included.
- **MTTF** (mean time to failure) per part + machine = average calendar days between replacements (also shown in calendar hours), with the number of failure intervals. Sort by MTTF shortest / longest; Excel export has MTTF (days), MTTF (hours) and Failure intervals.

## PM Schedule

**PM** in the menu: PM date = last OUT on that machine + 85% (adjustable) of the part's usual life,
for part + machine pairs with 3+ OUTs and a steady life (or **Per part (any machine)** for OUTs with no
machine recorded; an empty schedule explains why). Stock check, "Done → record OUT", and
**Export for VELOXA** (an .xlsx for VELOXA's Import Excel; re-importing updates the same tasks).

## Spare Part Budget

**Reports → Spare Part Budget**: next 12 months per part = estimated use per year × Unit Cost, with
contingency (default +10%), "to buy" after stock on hand, breakdown by category / supplier / location,
and Excel export. Parts without a Unit Cost are flagged.

## Disable a user (staff who left)

Users → **Disable** on the person (not on yourself). Stored as `users/{uid}.status = 'disabled'`.
They are signed out at once if the app is open and cannot sign in until **Enable**. Their history stays.
For a full lock-out also disable the login in Firebase Console → Authentication → Users → ⋮ → Disable account
(the app check runs in the browser; Firestore rules decide what a signed-in account can reach).
Test (emulators): `npm run e2e:v1-users` in sharulapps/sparetrak.

## Stock Valuation

KPI card **Stock Value** (stock × Unit Cost, change vs 30 days ago) and **Reports → Stock Valuation**:
total, dead stock (no OUT for 6/12/24 months), value above Max Stock, breakdown by category / location /
supplier, Excel export.

## PDF Reports

**Reports → PDF Reports**: Inventory list, Reorder list (low stock + near finish, suggested order qty up to
Max Stock, supplier, cost, signature lines), Stock valuation, PM schedule, Spare part budget. Company name
on the reports is set in the dialog (remembered per device). jsPDF 2.5.1 + autoTable 3.8.2 from cdnjs,
loaded only when a report is made.
## Team Stocktake

Stocktake → **Team stocktake (each person picks categories)**. Admin / manager / engineer / production / finance / purchasing starts it and ticks the categories to include.
- Everyone who signs in (technicians too, via a banner on Inventory) opens it and taps **Take** on the categories they will count. A taken category is locked for others (first come); **Release** gives it back, and a lead can **Free up** anyone's category. Counts already saved are kept.
- Each count is saved to the cloud at once (`stocktakes/{id}/counts/{partId}`, claims in `stocktakes/{id}/claims/{category}`), so several people count at the same time and nothing is lost if the app closes. The category table shows who is counting what and progress, live.
- Admin / manager / engineer **Finalize**: each counted part is adjusted by its counted difference on today's stock (IN / OUT after the count are kept), with a transaction "Stocktake adjustment (… counted by …)" and an Excel report. Finished team stocktakes are listed with their report.
- **Blind count**: the person counting does not see the system qty; the variance shows once the actual qty is typed.
- **Priority by value**: parts are listed highest stock value first (qty × unit cost) with an A / B / C tag (A = parts making 80% of the store value, B next 15%, C the rest); categories with the most value are listed first with their A count. Sort by location or name is also available. The single-person stocktake lists parts by value too.
- The single-person stocktake still works and keeps its progress on the device until finalized.

Data: root `stocktakes/{id}` with `counts/{partId}` and `claims/{category}`.

## Suppliers

Menu → **Suppliers**. One record per supplier: contact person, phone, email, lead time, payment terms, address, notes.
- Parts link to a supplier by the **Supplier** name on the part (case and punctuation ignored). Each supplier shows its parts, stock value and the parts to reorder.
- **Add N from parts** creates records for supplier names already used on parts.
- Call / WhatsApp / Email buttons; Malaysian numbers starting with 0 become 60… for WhatsApp.
- Renaming a supplier offers to change the name on its parts. Deleting a supplier keeps the name on parts.
- The part form suggests supplier names. Export Excel lists every supplier with its figures.
- **Excel template** → fill in → **Import Excel**. The template lists current suppliers plus the names on parts (sheet *Suppliers*), a *Parts by supplier* reference sheet and *Instructions*. Import matches by name: filled cells update, empty cells keep the current value, new names are added, nothing is deleted. Phone is a text column; a Malaysian number that lost its leading 0 gets it back.
- Admin, manager, engineer and purchasing can add / edit / delete; everyone else can view.

Data: root collection `suppliers/{id}`.

## Audit Trail

Menu → **Audit Trail** (admin and manager). Every change is recorded with date/time, user, role, action, item and old → new values:
parts added / edited / deleted, stock IN / OUT / return / stocktake, OUT requests approved / rejected, users added / role changed / disabled / enabled, suppliers, settings.
- Filter by type and period (7 days to 12 months), search, Export Excel. **View history** in Edit Part opens the trail for that part.
- Stock moves are logged by their transaction (no duplicate "Part edited" line); a stock change typed in Edit Part is logged as an edit.
- **Last updated** — each part stores `lastBy` / `lastAt`; Edit Part shows "Last updated <date> by <name>".
- How: the block wraps `window._fs` writes, so existing functions are unchanged. An entry is written after the change succeeds; if it cannot be saved the change itself still goes through.
- Recording starts from the day this version is deployed.

Data: root collection `auditLog/{id}`. Tip: in the live rules allow create for signed-in users and block update/delete on `auditLog` so entries cannot be changed.

## Tools Register

**Tools** in the menu: who took which tool and when it came back. Tools are not stock (no quantity, no value)
and do not appear in Inventory, reports or valuation.
- Admin / manager / engineer add tools (form or Excel template → Import Excel), edit and delete them.
- Anyone signed in taps **Take out** (taken by, expected return, purpose) or **Return** (returned by,
  condition: Good / Damaged / Needs calibration / Incomplete, note). Take out / return run in a Firestore
  transaction, so a tool that is out cannot be taken again until it is returned (needs a connection).
- Filters Available / Out / Overdue; history per tool and for all tools; Export Excel (status + history).
- **Codes and QR:** a blank code becomes the next `TL-0001`…; **Assign codes** fills in missing codes.
  Tool QR = `STT:<toolId>` (parts stay `ST:`); **Print QR labels** prints 52 mm labels sorted by code.
  Scanning a tool QR (Tools → Scan QR or the main Scan QR) opens Take out, or Return when it is out.

Data: root collections `tools/{id}` and `toolLog/{id}`. Works with the simple "any signed-in user" rules;
`firestore.rules` (see below) also covers them.
Test (emulators): `npm run e2e:v1-tools` in sharulapps/sparetrak.

## Import Transaction History

Reports → Import / Restore → **Import Transaction History (.xlsx)** (admin, manager). Loads past IN / OUT / RETURN records, e.g. from an old logbook.
- Columns: Date, Part Code (or Part Name), Type (IN / OUT / RETURN), Qty, User, Machine, Note. Sheet named "Transactions" (else the first sheet). Dates as Excel dates, YYYY-MM-DD or DD/MM/YYYY.
- **Stock is not changed** — these are history records; Import Excel Inventory sets the current stock.
- Rows already in SpareTrack are skipped (same part, date, type, qty, machine, note — counted, so real repeats still import), unknown parts and bad rows are listed and skipped.
- The audit trail gets one summary line, not one per row.

## Demo data

`demo/ABC_SpareTrack_Demo_Data.xlsx` — fictional company ABC Sdn Bhd: 100 spare parts with unit cost, min/max, location, supplier and lead time; 15 suppliers with contacts; ~18 months of IN / OUT / RETURN with machines and notes. Some parts end low / near / over max, some are dead stock, and machine parts have regular replacements so Lifespan, PM Schedule, Valuation and Budget all have content.
Load it as admin: Reports → Import Excel Inventory, then Suppliers → Import Excel, then Reports → Import Transaction History (same file each time). Use a company on a paid plan (trial = 10 parts).
Generated by `tools/make-demo-data.mjs` in sharulapps/sparetrak.

## Firestore rules

`firestore.rules` (not deployed by Pages: paste it in Firebase Console → Firestore → Rules → Publish).
Compared with "allow read, write: if request.auth != null" it also:
- blocks users disabled in User Management from all data (their own users doc stays readable, so they see "account disabled");
- lets only admin / manager create users, change roles and disable / enable;
- keeps `auditLog` and `toolLog` add-only (no edit, no delete).
Accounts without a users doc still work (the app treats them as technician).
Tested with the v1 tests in sharulapps/sparetrak (`e2e:v1-users`, `e2e:v1-tools`) on the emulators.

