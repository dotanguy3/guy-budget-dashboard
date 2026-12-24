# Family Budget Dashboard

A static, mobile-friendly dashboard based on the columns in your screenshot. It displays historical annual totals, 2027 category budgets, variances, and a selectable projection method. It does not write to your spreadsheet.

## What the current version assumes

The sheet has:
- Column A: category
- Column B: expense name
- Column C: 2024
- Column D: 2025
- Column E: 2026 actual
- Column F: variance (ignored/recalculated)
- Column G: 2027 budget

The first row is a header/year row and expense items start on row 2. Blank 2027 budget cells are treated as zero. The dashboard starts with sample values transcribed from your screenshot until you connect the live sheet.

## Quickest free setup (published CSV)

1. In Google Sheets, keep the budget tab in the same A:G layout. Avoid merged cells and extra title rows.
2. Open **File → Share → Publish to web**.
3. Choose the specific budget worksheet (not the whole spreadsheet), select **Comma-separated values (.csv)**, and publish.
4. Copy the published URL. It should be a Google Sheets CSV URL. In the dashboard click **Connect spreadsheet**, paste the URL, then **Save & load**.
5. Whenever you update the spreadsheet, click **Refresh data**. The dashboard reads the latest published CSV; it never edits the sheet.

**Privacy warning:** Publishing a worksheet makes its contents accessible to anyone who obtains the published URL and may make it publicly accessible. Your budget includes personal financial information. Only use this quick method if you are comfortable with that exposure. Do not put account numbers, names, or other sensitive details in the published tab.

## Free hosting

### GitHub Pages (simple)
1. Create a GitHub account if you do not already have one.
2. Create a new public repository, e.g. `family-budget-dashboard`.
3. Upload `index.html` (and optionally this README).
4. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. GitHub Pages will provide a free address similar to `https://YOUR-USERNAME.github.io/family-budget-dashboard/`.

A public GitHub repository exposes the website source code. Do not put passwords, API keys, private sheet URLs, or secrets in it.

### Custom domain
A free hosting subdomain is enough to start. A custom `.com` domain normally costs an annual registration fee (often roughly $10–$20/year, depending on registrar and renewal pricing). Buy from a reputable registrar, then add the domain under GitHub Pages → Custom domain and copy the DNS records GitHub provides. Enable HTTPS after DNS verification. The website itself can remain on free hosting.

## Important privacy recommendation: use a private data connection

Because this is a household budget, I recommend **not publishing the sheet publicly** unless you explicitly accept that risk. A stronger design is:
- Keep the Google Sheet private.
- Use a Google Apps Script web app or a small Cloudflare Worker as a controlled data endpoint.
- Require Google sign-in or an access token, and return only the budget tab's rows.
- Keep credentials in server-side script properties / hosting secrets, never in `index.html` or a public Git repository.

This starter build intentionally does not pretend that a public CSV URL is private. If you want, the next implementation step can be a private Google sign-in integration. It needs your preferred access model (only your Google account, or you and your wife) and the actual spreadsheet URL/ID.

## Projection interpretation

The sheet only provides annual totals, not monthly actuals. Therefore the dashboard currently offers:
- **2027 budget pace:** projection equals the annual 2027 budget.
- **2026 actual run rate:** projection equals the 2026 annual actual amount (a comparison baseline, not a forecast trend).
- **50/50 blend:** average of the 2027 budget and 2026 actual.

These are transparent planning scenarios, not a month-by-month cash-flow forecast. To forecast within 2027, add monthly actual columns or a separate transactions tab; then we can add month-to-date spend, remaining budget, end-of-year projections, and alerts.
