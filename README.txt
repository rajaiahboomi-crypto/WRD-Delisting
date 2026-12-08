WRD Dashboard V14

New in V14:
- Each row has an "Update Status" button. It opens a form to change the Current
  Status (pick from the list or type a new one) and the stage dates (DD.MM.YYYY).
- Updates are saved in the browser you used and show at once in the table,
  charts, filters, Excel and PDF. Updated rows are marked "Updated".
- To publish updates for everyone: click "Download updated data.js" (below the
  table), then upload that data.js to GitHub. The site has no server, so updates
  are not shared until data.js is uploaded.
- "Clear my updates" removes the updates saved in this browser.
- If a newer data.js changes a field you updated, the newer data.js wins.

V13:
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
