# 2027 College & CS ROI Calculator (`ExitCode 1` Ep 05)

Free, zero-dependency, browser-based calculator to evaluate whether a Computer Science degree or college debt makes sense for you in 2027.

## Run Locally
Open `index.html` directly in any browser (zero build step, zero network calls).

## How the Math Works
- **Total Debt Borrowed:** `max(0, Total 4-Yr Cost - Scholarships / Cash Paid)`
- **50% Safety Rule:** Keep total undergraduate debt at or below **50% of conservative Year-1 salary** (`<= $40K` if starting around `$80K`).
- **Monthly 10-Year Loan Payment:** Standard amortization `M = P * r * (1+r)^120 / ((1+r)^120 - 1)`, where `r = (APR / 100) / 12`.
- **10-Year Cumulative Net Cashflow:** Models study delay years (`4` years for degree paths vs `1` year portfolio ramp for self-taught), initial post-prep job search gap (`0–18` months), conservative `~28%` tax deduction placeholder (`0.72` multiplier), `7%` annual early-career pay growth, and full 10-year student loan payments.

## Verified Primary Sources
- **Federal Reserve Bank of New York** — *The Labor Market for Recent College Graduates* (`https://www.newyorkfed.org/research/college-labor-market`): CS recent-grad unemployment (`~7.0%`), Computer Engineering (`~7.8%`), CS underemployment (`~19.1%` vs `>42%` all recent grads), early-career median (`~$87,000`), mid-career median (`~$120,000`).
- **National Student Clearinghouse Research Center (NSCRC)** — *Preliminary Fall 2026 Enrollment Trends* (`https://nscresearchcenter.org/`): Computer & Information Sciences (`-12.4%` 4-year undergrad, `-12.3%` 2-year, `-10.4%` graduate).
- **U.S. Bureau of Labor Statistics (BLS)** — *Occupational Outlook Handbook: Software Developers* (`https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm`): `$135,980` developer median (`$134,040` combined), `+10%` growth (2025–2035), `106,100` openings/year.

MIT License.
