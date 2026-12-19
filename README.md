# Travel Anchor CRM — Complete Employee/Admin Upgrade

## Project structure
- `app.py` — consolidated Python application. All 44 Python modules are included as readable multiline source in this one file. There are no separate `.py` files.
- `templates/` — one HTML/Jinja file per page, including `dashboard.html`, `employee_dashboard.html`, `notification.html`, `team_message.html`, `packages.html`, `package_form.html`, `customers.html`, `leads_phase2.html`, `visas.html`, and document pages.
- `static/logo.png` — central Travel Anchor logo.
- `static/uploads/` — package images, brochures and uploaded CRM assets.
- `travel_crm.db` — existing SQLite database.
- `reference_templates/` — supplied quotation and service-voucher references.

## Employee workspace
- Employee dashboard separates today's activity from overall pipeline figures.
- Dashboard filters: all time, today, last 7 days and this month; plus lead stage.
- Counts for New, Contacted, Follow-ups, Quotation Sent and Confirmed.
- Trend line and doughnut chart.
- Top-right Logout action remains available.
- Employees can add customers one at a time or upload an Excel file. Each new customer is also added to Lead Management.
- Employee-created customer uploads create a single count summary notification for administrators.
- Employees cannot access billing, invoice, supplier, payment or expense administration routes.

## Administrator workspace
- Admin dashboard includes today and overall counts, period/status filters, lead charts, employee performance and pending Excel batches.
- Excel lead upload creates a pending batch only. No lead is assigned at upload time.
- Leads are assigned only when the administrator presses `Distribute Leads`.
- Each employee receives one summary notification with their assigned count; the administrator receives a distribution-completed notification.
- Customer records added by employees are visible in Lead Management.

## Notifications and messages
- Dedicated `notification.html` page for CRM alerts.
- Dedicated `team_message.html` page for messages to one employee, one administrator, or the entire team.
- Message recipients can mark messages as read and reply by sending a new message.
- Timestamps use Asia/Kolkata local time.

## Tour packages and visas
- Admin can add, edit and delete tour packages.
- Each package accepts up to three images and PDF/image brochure uploads.
- Package cards include image viewing, brochure opening and download links.
- Admin can add, edit and delete visa records with country, adult/child price, required documents and processing time.

## Visual design and scrolling
- Updated premium midnight-navy, antique-gold and warm-ivory palette.
- Improved card, button, form and chart styling with subtle animations.
- Sidebar navigation has its own vertical scroll when the list is longer than the viewport.
- Main page uses normal document scrolling; tables have independent horizontal scrolling.

## Existing functions retained
- Existing lead management, customer workflows, employee access controls, PDF document generation, centered Travel Anchor PDF headers, logo path, PDF-only document downloads, and existing database records are retained.

## Installation
1. Stop the running server with `CTRL+C`.
2. Back up your existing `travel_crm.db`.
3. Extract this ZIP into a new folder.
4. Run `pip install -r requirements.txt`.
5. Run `python app.py`.
6. Open `http://127.0.0.1:5000`.

Do not copy only `app.py`; keep `templates/`, `static/`, `requirements.txt`, and the database alongside it.

## December 2026 CRM workflow update

This build adds the requested lead pipeline and reminder workflow while retaining the existing SQLite database and CRM modules.

### Lead stages

`New` → `Contacted` → `Quotation Need` → `Quotation Sent` → `Follow-up 1` → `Follow-up 2` → `Confirmed` / `Lost`.

- Employee and admin lead tables include a Country field. Excel lead import accepts `Country`, `Country Name`, or `Destination Country` as a column heading.
- Admin dashboard displays every stage count overall and per employee, plus confirmed-lead counts grouped by country and employee.
- Confirming a lead records the confirmation date (defaults to today if not supplied) and creates an admin notification containing employee name/ID and lead details.
- Follow-up 1 and Follow-up 2 require their respective dates and create dated follow-up records. The due date generates an employee in-app reminder. Moving to a later stage closes earlier pending follow-up records.
- Leads in `Quotation Need` receive an in-app reminder every 3 hours. The notification provides **Quotation Sent** and **Not Now** actions. `Not Now` restarts the 3-hour reminder interval.
- Leads in `Quotation Sent` receive one in-app response reminder after 24 hours.
- The employee navigation no longer displays Bookings; the admin navigation retains it.
- Quotation Hotel Details are rendered one entered line per row/paragraph in generated Word/PDF documents.

### Setup / upgrade

1. Back up `travel_crm.db` before upgrading.
2. Install dependencies: `pip install -r requirements.txt` (includes APScheduler for background reminders).
3. Start the application using the existing deployment command (`python app.py`).
4. On startup, the application creates the added columns in the existing SQLite database without dropping existing tables or records.

**Reminder process note:** the in-process reminder scheduler is intended to run with one application process/worker. The reminders are in-app notifications; WhatsApp/email delivery still requires a separately configured messaging/email provider.

## December 10, 2026 — confirmed leads and live desktop alerts

- Added a dedicated **Confirmed** sidebar section. Admin users see all confirmed leads; employees see only their own assigned confirmed leads. The list includes lead reference, customer, mobile, destination, country, employee and confirmation date.
- Added CRM-wide notification polling while an authenticated CRM page is open. New alerts appear as floating in-app popups regardless of which CRM page is currently open.
- Added the **Enable alerts** control. After the user clicks it, the browser can request desktop notification permission and enable a two-tone alert sound using the browser audio engine.
- Browser desktop notifications and sound require the user to enable them and keep the CRM open in a supported browser. This is not a server push service worker, so alerts are not guaranteed after the browser is fully closed or the computer is asleep. HTTPS (or localhost) is required by browsers for desktop notification permission.

## Rich text formatting in travel documents

The quotation, service voucher and invoice editor now provides Word-style formatting controls for multiline content fields: bold, italic, underline, strikethrough, font size, text color, highlight color, bulleted/numbered lists, uppercase/lowercase for selected text, and clear formatting. Formatting is saved with the document and carried into the generated PDF and public share preview. Rich text is sanitized before it is stored/rendered; install the updated dependencies with `pip install -r requirements.txt` (includes Bleach for safe formatting support).
