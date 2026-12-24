# FRAM check-in page

Static copy of the staff check-in page (FRAM Automation, workstream H, decision H-D9).
Built from `apps/attendance/src/CheckIn.html` in `dayn228/Fram-Automation` with
`node apps/attendance/web/build.js <exec-url> <TEST|PROD> index.html`.

It holds no data and no secrets: each worker's link carries their own code
(`?t=…`), and the page sends taps to the Apps Script web app.
