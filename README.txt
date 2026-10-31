MYMONEY CASA V3 — personal salary planner + Casablanca market research
===================================================================

START
1. Use GitHub Pages (or another static HTTPS host) to publish ALL files in this folder.
2. Open the HTTPS URL on your phone; on iPhone Safari -> Share -> Add to Home Screen.
3. The Budget, Invest and Goals menu sections are private to that browser's local storage.
   Export backups from Settings and protect them. No bank-account login is needed.
4. The Stocks tab shows a VERIFIED DATED SAMPLE of 22 equities with 1-month
   performance from casabourse.ma/screener/ and the MASI close of 30 Oct 2026.
   It is NOT an all-share universe and NOT current live quotes.

TWO-YEAR RETURNS
The official exchange offers up to 3 years of free historical quotes:
https://www.casablanca-bourse.com/en/market-data/Cours
Download each company history as Excel, then combine/export as CSV with columns:
symbol,date,close
ATW,2024-10-30,<VERIFIED_ADJUSTED_CLOSE>
ATW,2026-10-30,<VERIFIED_ADJUSTED_CLOSE>
Use ISO dates, a dot for decimals, one row per date, and the SAME ticker for
both dates. In the app, ⚙ Menu -> Casablanca stocks -> Import prices CSV. Calculations use the most
recent date per company and a prior trading day within 12 days of exactly
2 calendar years earlier, with at least 700 days between closes. A share listed
less than 2 years ago is excluded from the 2-year ranking.
IMPORTANT: do not compare unadjusted prices across share splits; check cash
rights, stock splits and corporate actions. Price returns exclude dividends.
CSV imports stay in your browser's local storage; they are not sent to servers.

AUTOMATED NEWS (REQUIRES DEPLOYMENT; NOT INSTANTLY RUNNING)
Option A: publish this repo on GitHub Pages from the MAIN branch root.
Open GitHub Settings -> Pages -> Deploy from branch -> main / (root).
Open Settings -> Actions -> General and allow GitHub Actions read/write access
if required for scheduled bot commits. Open Actions and enable workflows.
The included .github/workflows/refresh.yml schedules checks 4 times daily.
Scheduled jobs require the repo to be on GitHub and can be delayed or suspended
by the platform. A private or paid licensed market-data feed may be required
for reliable commercial-scale coverage.

The Python job parses publicly available Casabourse 1-month quote listings,
then reads AMMC public notices and Google News RSS searches about Casablanca
companies and IPOs. It does NOT bypass access restrictions or pretend to offer
real-time exchange data. If fetching/parsing fails, old data stays displayed
with its ORIGINAL snapshot date. Make sure your use respects publishers' terms
and that professional exchange market-data licences are obtained if needed.

If you have a licensed bulk historical feed, you can add data/historical.csv
into your GitHub repo (symbol,date,close). The Python job computes actual
2-year price returns from it each time it runs.

LIMITATIONS
- Never label an AMMC prospectus approval as 'already trading'.
- Market data may be delayed; fees, FX, taxes and dividends are excluded.
- Public GitHub Pages is a PUBLIC website; only the browser-stored salary data
  is private. Do not commit salary JSON backups or private financial data.
- No portfolio recommendations, push notifications or continuous background
  real-time network connections. Scheduled scans update after deployment.
- No trading functionality. A Play Store native release requires Android
  packaging, signing, policy compliance and Google Play submission.

V3 NAVIGATION UPDATE
The top-right ⚙ Menu opens a slide-out navigation for all sections.
Salary editing and backup management are under Settings, away from the dashboard.
Tap outside, hit ×, or press Escape to close the drawer.
