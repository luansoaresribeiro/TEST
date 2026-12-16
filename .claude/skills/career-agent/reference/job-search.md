# Job / internship search strategy

Decided with Luan on 12/08/2026. **Editable copy:** Luan can edit these criteria on his "Central de carreira" page (Currículo principal → "Como eu procuro vagas"), stored in the artifact db at `state/profile.search`. Where the page differs from this file, the page wins. Commands: **"find jobs"** (on demand), or the weekly digest (scheduled task).

## Scope
| Term | Where | Hours |
|---|---|---|
| **Summer 2027** (primary, most deadlines Dec–Feb) | **Anywhere in the U.S.** (flag relocation/housing cost) | Full-time OK |
| **Spring 2027** (part-time, starts ~Jan) | **Miami area only** (~30 mi of Miami Gardens / Brickell) | Must fit his load: ≤ ~15–20 hrs/week, flexible; flag anything more |

Not now: Fall 2027, full-time post-graduation (revisit mid-2027).

## Tracks (priority order)
1. **Business Development / Partnerships / International Business**: BD, partnerships, commercial, sales strategy, LatAm/international trade, market expansion, client solutions.
2. **Finance (LatAm-facing, Brickell first)**: IB, wealth/private banking, corporate finance, risk, capital markets.
3. **Sports business**: partnerships, activation, operations, ticketing/revenue, business strategy.

## Sources (use all that work, in this order)
1. **ZipRecruiter** tool `search_jobs` (interactive sessions only; scheduled runs have no connectors). Its results are leads only: every one must pass Link verification below.
   - Spring: `location: "Miami, FL"`, `radius_miles: 30`.
   - Summer: one run with `location: "Miami, FL"`, then nationwide runs (omit location) per keyword.
   - Weekly digest: `max_posted_minutes_ago: 10080` (last 7 days).
2. **WebSearch** for company career pages (Greenhouse, Lever, Workday, Paylocity, SmartRecruiters), e.g. `"summer 2027" intern business development site:boards.greenhouse.io`.
3. **Target-company check**: look at each company's careers page below for new intern postings.
4. Not reachable from here: LinkedIn, Handshake (login). Ask Luan to paste those postings; the agent screens and tailors them like any other.

### Keywords per track
- BD/Intl: business development intern · partnerships intern · strategic partnerships intern · commercial intern · international business intern · LatAm intern · market expansion intern · sales strategy intern · client solutions intern · trade intern
- Finance: investment banking summer analyst · wealth management intern · private banking intern · corporate finance intern · financial analyst intern · risk management summer analyst · capital markets intern
- Sports: sports partnerships intern · corporate partnerships intern · sponsorship activation intern · sports business intern · ticket sales intern · fan engagement intern · event operations intern

### Target companies (check careers pages)
- **Finance, Miami/Brickell LatAm:** BTG Pactual · Itaú BBA / Itaú Private · Bradesco BBI / Bradesco Bank · Banco do Brasil Americas · Santander Private Banking · Banco Safra / Safra National Bank · XP Investimentos (Miami) · UBS / Morgan Stanley / J.P. Morgan Private Bank (LatAm desks) · Citi Private Bank · Inter&Co
- **Finance, national summer:** JPMorgan · Goldman Sachs · Morgan Stanley · BofA · Citi · Evercore · Lazard · Moelis (sponsorship policies vary; screen carefully)
- **BD/Intl, Miami LatAm hubs:** TikTok GBS-LATAM · Meta / Google / Amazon LatAm teams · Mercado Libre · Rappi · dLocal · EBANX · Blue Water Shipping · Kuehne+Nagel / DHL / logistics in Doral · Latam Airlines · Embraer · Visa / Mastercard LAC (Miami HQs) · Royal Caribbean · Carnival · Lennar · Burger King / RBI
- **Sports:** Inter Miami · Miami Heat · Miami Dolphins / Hard Rock Stadium (F1 Miami GP, Miami Open) · Florida Panthers · Miami Marlins · Wasserman · CAA Sports · Octagon · Endeavor/IMG · MLS / NWSL / CONCACAF (Miami HQ) · Learfield · Legends · Fanatics · U.S. Soccer · FIFA World Cup 2026 legacy orgs

## Link verification (MANDATORY, Luan's rule 12/08/2026)
Never give Luan a posting unless its link was opened **in this run** and the position is confirmed **open**:
1. Open the employer/ATS page itself (not an aggregator snippet). Follow redirects to the final URL.
2. Treat as **closed/expired** if: HTTP 404/410, a redirect to a generic careers/search page, text like "no longer accepting applications", "position has been filled", "job not found", "expired", or a deadline in the past.
3. Confirm **open** only if the page shows the posting itself with an active Apply button/link, or says it is accepting applications.
4. Give Luan the **final working URL** (employer/ATS link, not aggregator or redirect-tracking links), plus "Verified open on MM/DD/YYYY".
5. If a page can't be loaded (network block, login wall), it is **not** a pick: list it under "Couldn't verify" with the reason, no link presented as working.
6. Read the eligibility details (sponsorship, grad window, GPA, hours, deadline) **from that verified page**, not from search snippets.
7. Recheck any tracker row with status "Found – not applied" each run; mark closed ones "Closed (verified MM/DD)".

## Screening (every result, before it reaches Luan)
Apply the eligibility deal-breakers in `SKILL.md`. Mark each result:
- ✅ **Eligible:** no conflicts found
- ⚠️ **Check:** unclear sponsorship wording, GPA minimum, hours/relocation, unpaid, graduation window
- ❌ **Drop:** excludes F-1/CPT, closed, wrong term, or spring role outside Miami. List dropped ones in one line with the reason; don't hide them.

Also drop: retail store-management, pure engineering/data science (ML gap), unpaid roles in other cities, duplicates already in `tracker.md`.

## Ranking (score 0–10, show the top 10)
- Track fit (BD/Intl highest, then Finance, then Sports): 0–3
- LatAm / Portuguese / international angle: 0–2
- Miami-based: 0–2 (summer roles elsewhere can still rank high if fit is strong)
- Paid + reputable brand: 0–2
- Deadline urgency (closes within 3 weeks): 0–1

## Digest format (save to `digests/YYYY-MM-DD.md`, also give in chat)
1. **Top picks this week** (≤10): Company · Role · Location · Term · Pay · Deadline · Score · ✅/⚠️ · one-line "why you" · apply link · which resume track to start from
2. **Deadlines in the next 3 weeks** (from tracker + new finds)
3. **Dropped** (one line each, with reason)
4. **Suggested next action:** e.g., "Build resume + CL for #1 and #2"

Then add new top picks to `tracker.md` with status "Found – not applied". Commit and push.

## How to verify (this environment)
- Session must run in the **"test (career agent)"** cloud environment (allows the main ATS hosts). Other employer hosts are blocked → "Couldn't verify" (or ask Luan to add the host).
- Headless Chromium via Playwright, through the HTTPS proxy: `chromium.launch({ proxy: { server: process.env.HTTPS_PROXY } })`, `waitUntil: 'networkidle'`, then read `body` text for open/closed signals. Many ATS pages (TikTok, TeamWork, Paylocity) need JS; plain curl isn't enough.
- Workday (`*.myworkdayjobs.com`) loads in Playwright once the myworkday/myworkdaycdn hosts are allowed (done 12/11). A redirect to "The page you are looking for doesn't exist" = closed.
- TeamWork Online is behind a Cloudflare bot check that headless Chromium can't pass: list those under "Couldn't verify" and give Luan the link to open himself.
- FIFA (jobs.fifa.com, Pinpoint ATS): read `https://jobs.fifa.com/postings.json` for the full list.
- Paylocity: `Details/<id>` redirecting to `JobNotFound` = closed. TeamWork: "This job is closed to new applications" = closed.
