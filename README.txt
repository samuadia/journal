SAMU JOURNAL - standalone version
=================================
Your data (trades + screenshots) is stored only on the device/browser you use. Nothing is sent anywhere.
Use "Export CSV" regularly as a backup - clearing browser data deletes the journal.

Quick try: double-click index.html (works, but can't be installed as an app from a local file).

Install as an app (needs the folder hosted on https, free options):
1. Netlify Drop (app.netlify.com/drop): drag this whole folder in. You get a https link.
2. Or GitHub Pages / Cloudflare Pages / Vercel - upload these files.
3. Open the link on your phone:
   iPhone (Safari): Share > Add to Home Screen
   Android (Chrome): menu > Install app
   Desktop (Chrome/Edge): install icon in the address bar
It then opens full-screen with its own icon and works offline.

Note: each device keeps its own separate journal (no sync).

Excel integration
-----------------
Export Excel : saves all trades as samu-journal-trades.xlsx (opens in Excel, Google Sheets, WPS).
Import Excel/CSV : add trades from an .xlsx or .csv file. The first row must be headings.
  Required headings: Symbol (or Pair/Ticker), Entry, Exit.
  Optional: Date, Side (Long/Short or Buy/Sell), Size (or Lots/Qty), Stop, Fees, Setup, Mood, Followed plan, Notes.
  Dates like 2026-11-03 or 03/11/2026 (day first) both work. Duplicates are skipped. Old .xls files: re-save as .xlsx.
Tip: click Export Excel first and use that file as your template.
