# GOC Builders - Windows apps

Download and install the app you need. The apps **update themselves** when a new version is published here.

| App | Download |
|---|---|
| **GOC Builders** (home page with all 6 systems) | [GOC-Builders-Setup.exe](https://github.com/itsupportgoc-alt/GOC-Apps/releases/latest/download/GOC-Builders-Setup.exe) |
| Project Hub | [GOC-Projects-Setup.exe](https://github.com/itsupportgoc-alt/GOC-Apps/releases/latest/download/GOC-Projects-Setup.exe) |
| Payroll & Manpower | [GOC-Payroll-Setup.exe](https://github.com/itsupportgoc-alt/GOC-Apps/releases/latest/download/GOC-Payroll-Setup.exe) |
| Materials Monitoring | [GOC-Materials-Setup.exe](https://github.com/itsupportgoc-alt/GOC-Apps/releases/latest/download/GOC-Materials-Setup.exe) |
| Project Concerns | [GOC-Concerns-Setup.exe](https://github.com/itsupportgoc-alt/GOC-Apps/releases/latest/download/GOC-Concerns-Setup.exe) |
| Accounting & Purchasing | [GOC-Accounting-Setup.exe](https://github.com/itsupportgoc-alt/GOC-Apps/releases/latest/download/GOC-Accounting-Setup.exe) |
| Tools & Equipment Monitoring | [GOC-Equipment-Setup.exe](https://github.com/itsupportgoc-alt/GOC-Apps/releases/latest/download/GOC-Equipment-Setup.exe) |
| **GOC Builders for Mac** (home page, all systems) | [GOC-Builders-Mac.dmg](https://github.com/itsupportgoc-alt/GOC-Apps/releases/latest/download/GOC-Builders-Mac.dmg) |

All versions: [Releases](https://github.com/itsupportgoc-alt/GOC-Apps/releases)

## How to install

1. Click the download link of the app you need.
2. Open the downloaded `.exe` and follow the installer.
3. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**.

## Mac

1. Download `GOC-Builders-Mac.dmg`, open it, and drag **GOC Builders** to **Applications**.
2. The first time: right-click the app > **Open** > **Open** (the app is not signed by Apple). On a newer Mac: System Settings > Privacy & Security > **Open Anyway**.
3. The Mac app does **not** update itself. Download the newest `.dmg` from this page when a new version is published.

## Updates

- **Changes to the system** (pages, features, data) show immediately: the apps open the online website.
- **Changes to the app itself** are published here. Installed apps check for a new version when they start and every 4 hours, download it in the background, and install it when the app is closed. You can also use **Help → Check for updates**.

## For the developer

This repository only contains the app wrapper (no system code, no passwords). Every push to `main` builds a new version (`v1.1.<build number>`) with GitHub Actions.

## What's new

- **2026-12-18** - Cheque Monitoring: lavender marks the whole next period. Summary of payables shows subtotal, less 2307 and total.
- **2026-12-18** - Payment Summary Report: subtotal, less 2307 and total shown when the layout hides the tax columns.
- **2026-12-18** - Payroll sheet: pick the site inside the Preview; Print opens the Preview.
- **2026-12-18** - BIR 2307: the scanned signature is no longer printed (name only).
- **2026-12-18** - Payment Summary Report: Prepared, Checked and Approved by signatures.
- **2026-12-18** - APV voucher list has Payment Summary Report; cheque monitoring portrait; letterhead on Accounting Excel.
- **2026-12-17** - Cheque downloads cover the recent quarter and upcoming cheques (All dates still available).
- **2026-12-17** - Cheque Monitoring: Cleared same as Funded; colours for cancelled, bounced and replacement cheques.
- **2026-12-17** - All cheques PDF and Excel: period amounts on top.
- **2026-12-17** - Cheque Monitoring: a funded cheque now counts as cleared.
- **2026-12-17** - Cheque Monitoring: Download PDF under the company letterhead.
- **2026-12-17** - Cheque monitoring Excel: company letterhead, bank name, total boxes and colour coding.
- **2026-12-17** - Cheque Monitoring: Remove button for hand-typed cheques.
- **2026-12-17** - Filters take several choices, search finds amounts, All cheques search fixed.
- **2026-12-17** - Cheque monitoring Excel: grand total at the top of each sheet.
- **2026-12-17** - Accounting: Summary of payables can print with the data centred.
- **2026-12-17** - Security improvements; deleted projects and workers are kept as copies.
- **2026-12-17** - Cheque monitoring Excel: all cheques, weekly subtotals and colour legend.
- **2026-12-17** - Cheque monitoring: Excel download with one sheet per bank and the amounts due.
- **2026-12-17** - Accounting: SSS / PhilHealth / Pag-IBIG files dropped together are sorted into their months.
- **2026-12-17** - The Merry Christmas banner behind Santa waves like a flag.
- **2026-12-16** - Accounting: SSS / PhilHealth / Pag-IBIG page accepts attachments per month.
- **2026-12-16** - Accounting: Purchase order print has a thicker border and a shorter header.
- **2026-12-16** - Accounting: Online Payment Voucher payment details aligned.
- **2026-12-16** - Accounting: Mandatory contributions accepts attachments per month.
- **2026-12-16** - Christmas decorations are removed on January 1.
- **2026-12-16** - GOC Assistant knows the new pages and wears a Santa hat.
- **2026-12-16** - Santa pulls a Merry Christmas banner with Christmas lights.
- **2026-12-16** - The reindeer walks its legs.
- **2026-12-16** - Santa is always on and keeps flying.
- **2026-12-16** - A little Santa flies across the top of every page until December 31.
- **2026-12-16** - Accounting: GCash liquidation lines accept attachments.
- **2026-12-15** - 2307 summary shows supplier TIN and address.
- **2026-12-15** - 2307 is dated by its CV/OPV date (summary, quarters, form).
- **2026-12-15** - 2307 summary numbers each 2307 and counts them per quarter.
- **2026-12-15** - 2307 summary shows the Amount column; Layout can resize columns.
- **2026-12-15** - Accounting: BIR 2307 form in white and grey.
- **2026-12-15** - Layout button beside Print on list pages.
- **2026-12-15** - Security: internal notes not shown on the website.
- **2026-12-15** - Security update.
- **2026-12-15** - Accounting: a paid invoice no longer shows as an unpaid 2307.
- **2026-12-15** - Accounting: 2307s of Pioneer and Fortem include unpaid invoices.
- **2026-12-15** - Print previews: font, text size, margins, landscape and columns.
- **2026-12-14** - Attached files are kept safe during updates.
- **2026-12-14** - Accounting: 2307 summary arranged by APV No.
- **2026-12-14** - Accounting: layout of the APV and cash vouchers.
- **2026-12-14** - Accounting: expense report, 2307 summary, amount before tax.
- **2026-12-14** - Project Hub: only the matching card on Ongoing and Completed.
- **2026-12-14** - Project Hub: Project monitoring removed from the menu.
- **2026-12-14** - Project Hub: All projects back in the menu.
- **2026-12-14** - Project Hub: Ongoing and Completed in the menu.
- **2026-12-14** - Accounting: APV layout and payment colors.
- **2026-12-14** - Accounting: invoice scans in the PDF; quarter options.
- **2026-12-14** - Project Hub: click a project's notes to read them large.
- **2026-12-14** - Project Hub: agency drop-down on All projects.
- **2026-12-14** - Accounting: 2307 without an APV; service invoice scans.
- **2026-12-14** - Accounting: all ticked 2307s in one PDF.
- **2026-12-14** - Accounting: fixed Save layout not saving.
- **2026-12-14** - Accounting: saving your own summary layout keeps it.
- **2026-12-14** - Accounting: P.O. and proof of payment on one page.
- **2026-12-14** - Accounting: P.O. number and date stay on one line.
- **2026-12-14** - Accounting: account holder, bank and account number fill in on the payable form.
- **2026-12-14** - Accounting: P.O. in the voucher print choices; shorter P.O. border.
- **2026-12-14** - Accounting: editable layout of the supplier Summary of payables.
- **2026-12-14** - Accounting: receipts log and service invoice log per quarter.
- **2026-12-14** - All apps: downloaded files keep their type (.xlsx, .pdf) even when the name is retyped in the Save window.
- **2026-12-14** - Accounting: fixed the last payment's Period covered in the Summary of payables preview.
- **2026-12-14** - Accounting: Summary of payables rows arrange by date automatically.
- **2026-12-14** - Accounting: last payment shown under the total in the Summary of payables preview.
- **2026-12-14** - Accounting: 2307 by item date; cement under Fortem Cement, other items under Pioneer.
- **2026-12-14** - Accounting: Receipts log Print, PDF and Excel column fixes.
- **2026-12-14** - Accounting: 2307 tick by quarter and summary; receipts log Excel with formulas; better Receipts / Service invoice PDF.
- **2026-12-14** - Accounting: Name & Signature label moved below the Received By line on vouchers.
- **2026-12-14** - Dark mode: Export to Excel menu and two other boxes are readable again.
- **2026-12-14** - Payroll: 13th month appliance by years of service, with a Gift items summary.
- **2026-12-09** - Payroll: 13th month Release sheet is arranged by years of service with subtotals; per site is still in the ▾ menu.
- **2026-12-08** - Accounting: print the summary of payables one page per supplier.
- **2026-12-08** - Accounting: Summary of payables records part payments and keeps the rest in the balance.
- **2026-12-08** - Tools & Equipment: new By site page to see and update each site's equipment and tools.
- **2026-12-08** - Tools & Equipment: weekly import asks about items missing from the list (moved, lost, disposed).
- **2026-12-08** - Accounting: new CONTRADE view with its own summary of payables, P.O., APV and cheque monitoring.
- **2026-12-08** - Tools & Equipment: Import file reads the weekly tools & equipment list as it is.
- **2026-12-08** - Tools & Equipment: Equipment and Tools are now separate menu items.
- **2026-12-08** - Accounting & Purchasing: CORPO has its own APV number series.
- **2026-12-08** - Accounting & Purchasing: taller rows in the Summary of payables preview.
- **2026-12-08** - Accounting & Purchasing: voucher Payment Details lines; General Manager signatures in Approved by.
- **2026-12-08** - Accounting & Purchasing: CORPO view (P.O., Summary, Payment) kept apart from GOC.
- **2026-12-08** - Accounting & Purchasing: Cheque Monitoring (was Issuance of PDC); payment summary report matches the Summary of payables columns.
- **2026-12-08** - Tools & Equipment: Import file button (Excel, CSV, Word, PDF) with a preview of where it goes.
- **2026-12-08** - Tools & Equipment: Select all and Delete selected on Tools & equipment and Repair concerns (a copy is kept).
- **2026-12-07** - Accounting & Purchasing: Petty cash weeks are Saturday to Friday; itemized ledger per month; weekly voucher in landscape.
- **2026-12-07** - Accounting & Purchasing: Cash liquidation is now Petty cash liquidation (weekly vouchers, monthly report, itemized ledger, import of the BOOK).
- **2026-12-07** - Accounting & Purchasing: the P.O. and blank P.O. forms print with a border around the whole form.
- **2026-12-07** - Accounting & Purchasing: Import button on Accounts payable and on Purchase orders.
- **2026-12-07** - Tools & Equipment: pasting a repair list also adds missing units to the equipment list (Under repair).
- **2026-12-07** - Tools & Equipment: Paste message button at the top; units not in the list stay open unless you tick them.
- **2026-12-07** - Import: a CSV file named .xlsx is now accepted; Materials says when a file belongs in Tools & Equipment.
- **2026-12-07** - Materials: Print balance request without the repair units, EVMC only button; Paste message can open the Word file.
- **2026-12-07** - Tools & Equipment: Paste repair list (message or Word file) and Print for repair units.
- **2026-12-07** - Materials Monitoring: new Import button - it finds where your Excel / CSV file goes and previews it before saving.
- **2026-12-07** - Project Hub: new Bidding page in the sidebar (project code, project title, bid amount, date of bidding, remarks For award / Disqualified; Print and Excel).
- **2026-12-07** - Project Hub: Summary of billing has a new By district view (grouped by Client / Agency, with a total per district).
- **2026-12-02** - All systems: removed the footer text at the bottom of every page.
- **2026-12-02** - GOC Assistant: attach an Excel / CSV and say "import only the updates"; it finds the list, shows new / changed / unchanged rows, and saves only after you press Import.
- **2026-12-02** - GOC Assistant: read a photo (Tesseract OCR in the browser, no outside service); a receipt fills the GCash / Cash Add line form and a balance request screenshot fills Paste message. You check and save.
- **2026-12-02** - Payroll: Transfer also brings back an inactive worker (active again, new site and category, back on the 13th Month list).
- **2026-12-02** - 13th Month Pay: posted payroll weeks fill empty week cells by themselves, and a note above the table says why a week is missing (still a Draft, name not in the list).
- **2026-12-02** - Payroll: Pakyawan status Partially Completed; employees listed A to Z within each site; 13th Month import accepts more week headings; a site change by Excel import now moves the 13th Month group too.
- **2026-12-02** - Materials: new Tools & equipment tab - list of tools and equipment with status (Available, In use, Under repair, Lost, Disposed), filters, Excel import / export.
- **2026-12-02** - Materials: Add production button and Production flag on requests (filter, Excel import/export column); list can be grouped per day, site and category.
- **2026-12-01** - Accounting: payables can be Cash or GCash; mode of payment and voucher are chosen to match.
- **2026-12-01** - Accounting: Delete button for payables (APV); cheques and balances correct themselves; Funded / Cleared cheques block it.
- **2026-12-01** - GOC Assistant: new look with a robot icon; drag the button or its top bar to move it.
- **2026-12-01** - All apps: GOC Assistant button (English / Tagalog) to open screens, show how to do tasks and answer about GOC.
- **2026-12-01** - All apps: no installation password. The GOC password is asked once when the app first opens.
- **2026-11-13** - Payroll & Manpower: new 13th Month Pay and Non-Returning Workers pages; Retention column in Pakyawan.
- **2026-11-13** - Payroll & Manpower: import the weekly payroll Excel file (JOY file) as it is, all site sheets at once.
- **2026-11-13** - Project Hub: one Import / Export button; Full backup and Restore backup removed.
- **2026-11-13** - Payroll & Manpower: sort A-Z / Z-A and sortable columns in Years of service, 13th Month Pay and Non-Returning Workers.
- **2026-11-13** - 13th Month Pay and Non-Returning Workers: Designation and Date hired columns beside Site.
- **2026-11-13** - Pakyawan: add and edit additions and cash advance lines.
- **2026-11-13** - Pakyawan list: Update button (was Open).
- **2026-11-13** - Payroll Summary: Other column renamed to Food Allowance.
- **2026-11-13** - All systems: Print and Export to Excel by month or year.
- **2026-11-14** - Payroll Summary: month / year fix.
- **2026-11-14** - Years of service: filter by years of service.
- **2026-11-14** - Payroll Summary: Allowance column; CA / Vale combined.
- **2026-11-14** - Payroll Summary: Vale removed.
- **2026-11-14** - Designation and Years of service filters (Years of service, 13th Month Pay, Non-Returning).
- **2026-11-14** - Payroll cards (workers, payroll, net pay, pakyawan balance) only on the Charts tab.
- **2026-11-14** - Food allowance card on the Payroll Charts tab.
- **2026-11-14** - What's new grouped into one entry per day (fewer popups).
- **2026-11-14** - Edit CA and Motor balance in Workers & balances.
- **2026-11-14** - Payroll sidebar: Summary after Charts, Payroll sheet below it.
- **2026-11-16** - Project Concerns: loading placeholders on the project list.
- **2026-11-16** - Years of service page removed; 13th Month Pay shows Years of service beside Date hired.
- **2026-11-16** - 13th Month Pay print/export: Rate/Day to Total days titles left blank.
- **2026-11-16** - Payroll Summary: Food Allowance per site (client's computation).
- **2026-11-16** - Payroll Summary: CA Request and Total columns.
- **2026-11-16** - Payroll print/export: table only.
- **2026-11-16** - 13th Month Pay: years of service up to Dec 31 of the year.
- **2026-11-16** - Payroll print: title is printed again.
- **2026-11-16** - Updates now come from the GOC website (Hostinger /updates folder) instead of GitHub, so this repository can be made private once every PC has v1.1.30.
- **2026-11-16** - Test update: delivered from the GOC website (Hostinger) with this repository private.
- **2026-11-17** - Payroll sheet: Add. OT hrs and vale columns removed.
- **2026-11-17** - Summary CA DEDUCTION, chart totals; updates folder recreated on Hostinger.
- **2026-11-17** - GOC logo watermark background.
- **2026-11-17** - Updates come from the GitHub releases again (no FTP). The website's /updates/ address sends older apps here.
- **2026-11-17** - GOC logo background on the home page only.
- **2026-11-17** - New system: Accounting & Purchasing.
- **2026-11-17** - Updates: the installer closes the running app itself (no more 'cannot be closed' message).
- **2026-11-17** - New app: GOC Accounting (Accounting & Purchasing).
- **2026-11-18** - Only the changed apps update: release-apps.txt picks the apps; GOC Builders (all systems) always updates.
- **2026-11-18** - Payroll: Deduction column and TOTAL row in the Balances window.
- **2026-11-18** - Payroll: weekly payroll import fix.
- **2026-11-18** - Payroll: 'Workers & balances' renamed to 'Cash Advance Payment Journal'.
- **2026-11-18** - New red GOC logo: GOC Builders app icon and the 'Cannot connect' screen.
- **2026-11-18** - Payroll: 'only with CA balance' switch in the Cash Advance Payment Journal.
- **2026-11-18** - Payroll: the balance switch also keeps workers with a motor loan balance.
- **2026-11-18** - Payroll: no-balance workers hidden by default ('show no balance' checkbox).
- **2026-11-18** - All apps: send the app key, so the online system can be locked to the GOC apps only.
- **2026-11-18** - Project Hub: project search in Add billing.
- **2026-11-18** - Payroll: Salary adjustments table.
- **2026-11-19** - Payroll & Project Hub: restored the 'show no balance' switch and the new GOC tab icon.
- **2026-11-19** - Payroll: salary adjustments table like the payroll sheet.
- **2026-11-19** - Payroll: salary adjustments typed on each employee row.
- **2026-11-19** - Payroll: salary adjustments with the payroll columns.
- **2026-11-19** - Payroll: salary adjustments - search and add the employee.
- **2026-11-19** - Payroll: CA Request section and signatures on the payroll sheet.
- **2026-11-19** - Payroll: CA requests inside the payroll table.
- **2026-11-19** - Payroll: taller payroll table.
- **2026-11-19** - Payroll: no empty CA request blocks.
- **2026-11-19** - Signatures at the bottom of the printed payroll; Excel exports print one page wide.
- **2026-11-19** - Bigger text in the printed payroll and in Excel exports.
- **2026-11-19** - Accounting: bank / account no. removed from the Payable window.
- **2026-11-19** - Payroll: transfer of employees.
- **2026-11-19** - Accounting: voucher returned tick box, supplier VAT auto-computation, Service Invoice log, SSS / PhilHealth log.
- **2026-11-19** - Payroll: Mandatory contributions page (SSS / HDMF / PHIC, weekly deduction).
- **2026-11-19** - Accounting: Receipts log (input VAT).
- **2026-11-19** - Accounting: Pag-IBIG payments; Import / Export of the logs.
- **2026-11-19** - Accounting: fixed 'APV No. is already used' on payables paid in parts.
- **2026-11-19** - Mandatory contributions page also in Accounting.
- **2026-11-19** - Payroll: page fix (Mandatory contributions section).
- **2026-11-20** - Payroll: allowance read from the payroll Excel (Candahug / Kawayan columns).
- **2026-11-23** - Accounting: buttons moved to their pages.
- **2026-11-23** - Accounting: purchase order list fits the screen.
- **2026-11-23** - Accounting: delete a purchase order.
- **2026-11-23** - Accounting: Import all / Export all.
- **2026-11-23** - Accounting: Import all fixes.
- **2026-11-23** - Accounting: P.O. form like the client's.
- **2026-11-23** - Accounting: vouchers, print preview, request slip.
- 2026-11-23: All apps - installation password (asked when installing; updates do not ask).
- 2026-11-23: Accounting - service invoices by project, receipts address, remarks column, find duplicate suppliers.
- 2026-11-23: Accounting - blank P.O. forms with control numbers, blank delivery receipts.
- 2026-11-23: Accounting - download documents as PDF / Excel.
- 2026-11-23: Accounting - Export to PDF on every list.
- 2026-11-23: Accounting - document layout (bigger header, spacing).
- 2026-11-24: Accounting - auto amount paid, CV/OPV = APV No., editable lists with account codes.
- 2026-11-24: What's new - last 3 days only, shorter texts.
- 2026-11-24: Materials - Paste message (daily balance request).
- 2026-11-24: build run again (Materials).
- 2026-11-24: restored the app icons and settings.html (removed by mistake); release Accounting, Materials and GOC Builders again.
- 2026-11-24: Accounting - Summary of payables.
- 2026-11-25: Materials - statuses Hold, Incoming, Ongoing fabrication + Purchasing location column.
- 2026-11-25: Materials - header buttons moved to the pages they belong to.
- 2026-11-25: Accounting - Issuance of PDC (post-dated cheques).
- 2026-11-25: Accounting - cheque payables shown on the Issuance of PDC page automatically.
- 2026-11-25: Accounting - Cheque monitoring by period and bank.
- 2026-11-25: Accounting - cheque monitoring latest due first, Released / Issue PDC buttons removed.
- 2026-11-25: Accounting - Funded status for cheques (money deposited).
- 2026-11-25: Accounting - cheque monitoring by fixed periods (1-8, 9-15, 16-22, 23-end).
- 2026-11-25: Accounting - cheque monitoring per supplier.
- 2026-11-26: Accounting - 1-inch margins on documents and lists.
- 2026-11-27: Accounting - Summary of payables per supplier, Payment summary report.
- 2026-11-27: Accounting - SOA paid in parts, supplier balances.
- 2026-11-27: Accounting - 3/4 inch margins, supplier balance without issued cheques.
- 2026-11-27: Accounting - Summary -> P.O. -> APV -> payment.
- 2026-12-01: Accounting - GCash and Cash liquidation.
- 2026-12-01: Accounting - GCash / Cash liquidation report in the v2 format.
- 2026-12-02: Accounting - GCash / Cash liquidation sheet in landscape, latest date on top.
- 2026-12-02: Payroll - posted payroll days go to the 13th month list; up to 31 days per week cell.
- 2026-12-02: Materials - Print balance request (daily sheet, 3 columns, Print / PDF / Copy text).
- 2026-12-02: Payroll - 13th month matches names with or without a middle name.
- 2026-12-02: Accounting - GCash / Cash top-up lines not bold.
- 2026-12-02: Accounting - liquidation report portrait without ledger; editable signatories.
- 2026-12-02: Accounting - Summary of payables: amounts match the SOA, pay with or without P.O., paid colors, remarks, own layouts, Preview SOA.
- 2026-12-03: Accounting - P.O. 2307 after discount; Payroll - 13th month list by years of service.
- 2026-12-03: Accounting - older P.O.s computed again (2307 after discount).
- 2026-12-03: Accounting - Total unpaid (overall) with details.
- 2026-12-03: Accounting - voucher formatting; Summary of payables balance boxes.
- 2026-12-03: Accounting - Charts: Not yet paid (period) box removed.
- 2026-12-03: Accounting - vouchers: include payment details option, Excel-like payment details.
- 2026-12-03: Accounting - Mandatory contributions page loads again.
- 2026-12-03: Payroll - 13th month summary without the ADMIN group.
- 2026-12-03: Payroll - 13th month release sheet download.
- 2026-12-04: Payroll - payroll Preview (Print / PDF / Excel in their payroll format).
- 2026-12-04: Payroll - 13th month SITES / ADMIN buttons.
- 2026-12-04: Accounting - Cash payments page.
- 2026-12-04: Payroll - SITES / ADMIN on the payroll sheet, designation order, signature column.
- 2026-12-04: Accounting - Cash payments by control number.
- 2026-12-04: Accounting - Cash payments import reads cell notes.
- Materials: Sites material request page (grouped by site; FOR LOCAL, FOR FABRICATION, PENDING, DELIVER, RECEIVE buttons).
- **2026-12-04** - Tools & Equipment Monitoring is now a section of Materials Monitoring; the separate GOC Equipment app is removed (uninstall it if installed). Payroll: CA request box back under the chosen site.
- **2026-12-04** - Accounting: Cash payments - Notes / voucher column (notes, Cash voucher and cash APV).
- **2026-12-04** - GOC Equipment app is back: Tools & Equipment Monitoring is its own system again (home card, own app).
- **2026-12-04** - Accounting: Cash payments import reads a NOTE column into Notes.
- **2026-12-04** - Accounting: vouchers - With 2307 tick (APV with or without the VAT / W/Tax breakdown).
- **2026-12-04** - Payroll: preview - manpower per designation and CA requests laid out like their sheet.
- **2026-12-04** - Materials: MRF - Material Receiving Form for incoming materials per site.
- **2026-12-04** - Materials: new request status Local Purchase.
- **2026-12-04** - Materials: status Hold is now MRF (MRF button follows the status).
- **2026-12-04** - Accounting: Cash payments import reads only the visible sheet of the workbook, skips empty rows, reads the notes.
- **2026-12-04** - Accounting: Cash payments import makes a big workbook light before sending; shows how many payments have notes.
- **2026-12-04** - Materials: Select all and Delete selected on Requests by category (copies kept).
- **2026-12-04** - All apps updated together (latest changes: Cash payments notes, Materials select / delete, MRF, Local Purchase, payroll preview).
- **2026-12-04** - Accounting: Cash payments table full height, bigger text, notes in bold.
- **2026-12-08** - Accounting: overall balance preview per supplier and for all suppliers (printable).
- **2026-12-08** - Tools & Equipment: separate Equipment / Tools summary with under repair.
- **2026-12-08** - Accounting: signature block on Summary of payables printouts; Page style (font, size, spacing) in every preview.
- **2026-12-08** - Accounting: 2307 shown in the Payment summary report breakdown.
- **2026-12-09** - Accounting: merge same APV (one cheque, several SOAs), add SOA to its APV on save, Cheque payable to per supplier.
- **2026-12-09** - Accounting: CONTRADE data imported; Contrade heading and signatories on its vouchers and SOAs.
- **2026-12-09** - Accounting: merged APV line expands to its SOAs (Edit) and payables.
- **2026-12-09** - Accounting: Merge into one SOA for one APV / cheque.
- **2026-12-09** - Accounting: + Add payment (one APV, several payments).
- **2026-12-09** - Accounting: Contrade voucher form.
- **2026-12-09** - Accounting: proof of payment attachments; NOTE / cheque payable to on Summary of payables.
- **2026-12-09** - Accounting: liquidation report uppercase, even rows.
- **2026-12-09** - Accounting: liquidation report fit to pages; Contrade Rockwell font.
- **2026-12-09** - Accounting: new P.O. forms page.
- **2026-12-09** - Accounting: P.O. forms like their Excel (7 kinds, 2 per page, numbered blank forms).
- **2026-12-09** - Accounting: Contrade logo, proof of payment fit to pages.
- **2026-12-09** - Accounting: P.O. forms match their GOC P.O. 2026 sheet; Fuel Link picks the Fuel P.O.
- **2026-12-09** - Payroll & Manpower: 13th Month Excel download grouped by site.
- **2026-12-09** - Accounting: P.O. forms have their own number series.
- **2026-12-10** - Accounting: GCash/Cash search all months, cash payments voucher returned, Received by signatory, bigger Contrade logo.
- **2026-12-10** - Accounting: Word download in the print preview.
- **2026-12-10** - Accounting: Received by kept per supplier.
- **2026-12-10** - Accounting: BIR Form 2307.
- **2026-12-10** - Accounting: BIR 2307 page.
- **2026-12-10** - Accounting: BIR 2307 one per issuance, separate PDF files.
- **2026-12-10** - Accounting: BIR 2307 full page, preview zoom.
- **2026-12-10** - Accounting: BIR 2307 per supplier by quarter, cancel/restore.
- **2026-12-10** - Accounting: BIR 2307 Update and signatory.
