# Application process (agreed with Luan 12/08/2026)

**Rule: nothing is submitted without Luan's explicit "approve" on that specific package.** One approval = one application.

## Pipeline per job
1. **Verify** the posting is open (see `job-search.md` → Link verification). Check tracker: never apply twice to the same posting.
2. **Screen** eligibility (SKILL.md deal-breakers). Note the company's application limit (e.g., TikTok max 2).
3. **Build** tailored resume + cover letter (.docx + PDF) in `output/`, following SKILL.md rules; render and confirm one page.
4. **Pre-fill answers**: open the form, list every question with the proposed answer, using the Standard answers below. Anything not covered → ask Luan.
5. **Approval package** to Luan: verified link, files, full Q&A list, "check before you submit" items.
6. **Submit** after "approve":
   - Public forms (Paylocity, Greenhouse, Lever, Workable without login): Claude fills and submits via headless browser, then saves a screenshot of the confirmation page in `output/confirmations/`.
   - Login-required portals (Workday, SmartRecruiters, Taleo, TikTok, Oracle/JPM, etc.): since 12/16/2026 Luan wants **Claude to create the accounts and submit**.
     - Use his Gmail address plus the standard password in the environment variable `JOB_SITES_PASSWORD`. Never print, log, echo, commit, store or screenshot the value; pass it to the browser script only through the environment.
     - Never use "Sign in with Google".
     - Email verification codes: read them from his Gmail. SMS codes and captchas: ask Luan (do not bypass captchas or anti-bot checks).
     - If a site blocks remote submission (TikTok did, with mobile verification), hand him a submission kit (files + copy-paste answers + link) and he submits from his device.
     - Since 12/16/2026 the Sunday run submits verified ✅ picks automatically (his decision). ⚠️ picks (unclear sponsorship, GPA, hours, unpaid, relocation) still wait for his "aprovo".
     - Standing permission (Luan, 12/16/2026): do not ask him before routine steps. Accept the standard privacy, legal and terms agreements of application portals, create accounts, fill and submit forms, and update the hub, this skill's docs and the tracker without asking. Still go to him only for what needs him in person: SMS/phone codes, captchas or anti-bot checks, ⚠️ picks, and anything that would state something untrue or sign him up for paid services.
7. **Track**: after submitting, status = **"Submitted MM/DD – awaiting confirmation email"**. It becomes **"Applied MM/DD (confirmed by email)"** ONLY when the employer's confirmation email arrives in Gmail (Luan's rule 12/08/2026). No confirmation within 48h → tell Luan; the submission may have failed.
8. Follow-up reminder ~10 business days after the confirmation.

## Email watch (Luan's rule 12/08/2026)
- Check Gmail regularly for employer/ATS emails about his applications: confirmations, interview invites, assessments, rejections, offers, recruiter replies.
- **Notify Luan every time a new one arrives** (push notification + short summary: company, role, what they want, deadline/action).
- Update the application status.
- Keep email-derived details (senders, thread IDs, email content) ONLY in `private/` (gitignored, never pushed). Log handled thread IDs in `private/email-log.md` so nothing is announced twice.
- Ignore newsletters, job alerts and marketing.

## Standard answers
| Question | Answer |
|---|---|
| Legal name | Luan Soares Ribeiro |
| Email / phone | luan26ribeiro@gmail.com · (786) 656-6926 |
| Address (all applications) | 16401 NW 37th Avenue, Miami Gardens, FL 33054, Miami-Dade County, USA (St. Thomas University; Luan's choice 12/08/2026) |
| LinkedIn | linkedin.com/in/luansoaresribeiro |
| School / degree | St. Thomas University, BBA, Finance Minor, International Business focus; expected December 2027 |
| GPA | 3.8 |
| Legally authorized to work in the U.S.? | **Yes**, F-1 with CPT for internships (confirm with Luan if the form defines this differently) |
| Will you now or in the future require sponsorship? | **Yes** (Luan's decision 12/08/2026: always answer truthfully) |
| Languages | Portuguese (Native), English (Fluent), Spanish (Intermediate). Never "fluent Spanish" |
| Availability | State exact start/end dates from the posting; flag clashes |
| EEO / gender / race / veteran / disability | "Decline to self-identify" unless Luan says otherwise |
| How did you hear about us? | Company careers site (or the actual source) |
| SMS / text consent | Always Yes (Luan 12/08/2026) |
| Salary expectations | Ask Luan |
| Certification / signature ("I certify the info is true") | Only on an approved package |
