WRD Dashboard V13

New in V13:
- "Download Excel" and "Download PDF" buttons export only the records that match
  the current filters (district, taluk, village, basin, tank, status, search).
- Excel export is a real .xlsx (header row, filters, frozen header) made in the browser.
- PDF export opens the print dialog with a report layout; choose "Save as PDF".
- Both work offline, with no extra libraries.

V12:

New:
- Last Updated now comes from data.js.
- Shows exact data.js generation time.
- Also shows the selected Excel file's last-modified time when available.

GitHub update:
Replace:
- index.html
- data.js
- manifest.webmanifest
- service-worker.js

Future updates:
Use WRD_Admin_Excel_Updater_V12.html.
Generate a new data.js and replace only data.js in GitHub.
