# MarTechJobs.io handover (written Dec 24 2026)

Read this with CLAUDE.md when you come back. CLAUDE.md holds the standing rules;
this file holds where things stood when the founder took a break.

## 1. State on Dec 24 2026

| Item | State |
|---|---|
| Live jobs | 287 (428 on Nov 24, 460 on Nov 16) |
| Jobs from Workday boards | about 158 of the 287, shrinking |
| Google clicks per week | about 40 (70 in the week of Nov 9) |
| Accounts | about 100; 137 weekly-email subscribers |
| Revenue | none; no sponsors or paid posts yet |
| Site health | no errors; emails delivering |

## 2. The main problem: Workday blocks our server

Since about Nov 14 2026, Workday (the hiring system behind Adobe, Salesforce, Visa,
Zillow, Dentsu and ~45 other employers we poll) answers our daily refresh with
HTTP 429. The body is a Cloudflare block page with no Retry-After, so this is a block
on the Render server's internet address, not a pace limit. Waiting does not fix it.

Effect: no new Workday jobs arrive, and existing Workday jobs are hidden once they
go 14 days without their board confirming them. The job count falls every day.

What was already changed (all live):
- PR #229: retry and log the HTTP status of Workday failures.
- PR #230: refresh reads boards before checking single jobs; single-job checks run
  3 at a time; a failed poll no longer auto-disables a board; stale rule 7 days.
- PR #232: Workday jobs get 14 days before being hidden; the first 429 of each run
  is logged with its headers ("Workday 429 detail" in the cron logs).

**The planned fix (not built yet):** run the daily refresh from GitHub Actions'
free scheduler, which uses different internet addresses, and switch off the Render
cron job. It needs two repository secrets added by the founder in GitHub →
Settings → Secrets and variables → Actions:
- `DATABASE_URL`: Render → martech-db → Connect → External Database URL
- `OPENAI_API_KEY`: the same key as in Render → MarTechStack → Environment

It is not certain Cloudflare allows GitHub's addresses either; test one run first.

## 3. Money

| Service | Plan | About per month |
|---|---|---|
| Render website | Free (since Nov 21; sleeps after 15 min idle) | $0 |
| Render database | basic_256mb | $6 |
| Render daily refresh (cron) | Starter, about 13 min a day | $1–2 |
| OpenAI | pay as you go, capped in code at $4.50/month (PR #231, `jobs/ai_budget.py`) | under $1 so far |
| Resend, PostHog, Search Console | free tiers | $0 |
| Namecheap | martechjobs.io domain + hello@ Private Email | yearly |
| Apollo | ended Dec 9 2026 | $0 |

**martechjobs.io expires Jan 2 2027 and auto-renew was OFF on Dec 24.** Renew it.
martechroles.com (expires Jan 2) and martechstack.io (expired Dec 11) are not used.

Because the website is on Render's free plan, outbound email uses Resend's port 2587
(env var `EMAIL_PORT=2587` on the web service); ports 25/465/587 are blocked there.
If the website moves back to a paid plan, 2587 still works.

## 4. Unfinished items

- **Held job submissions** (not MarTech; recommendation: reject): Outfame "Head of
  Growth" and "Performance Marketing Manager" (Dec 16), OpenTrain AI "Revenue
  Operations Specialist, part-time" (Dec 12), LeadApp "Senior SMM lead" (Dec 22),
  Benchline Reports "Senior Researcher" (Nov 15), Verdica (Nov 7).
- **Three unread outreach replies** in the hello@ mailbox (Nov 10–16): Brett Hughes,
  Hughes Recruitment Partners (Australia); "Utkarsh Global", Orange Global (Noida,
  India); Karen Hague, Edifai (UK). Never read; may have gone cold.
- **Search fixes proposed but not built** (Dec 21 review): rewrite the homepage title
  and description for "martech jobs" (position slipped 6.6 → 7.9); rework the
  Marketing Automation Specialist jobs page (about 1,000 views in Google, 1 click).
- **LinkedIn company posts** via Typefully stopped on Nov 18: each scheduling call
  needed an approval that nobody answered. The Typefully account is registered to a
  different person's name; check who owns and pays for it.
- **Uptime monitor**: a free UptimeRobot check of https://martechjobs.io/ every 5
  minutes was recommended so the free website plan doesn't sleep. Unknown if set up.

## 5. Outreach already done (don't repeat)

Founder rules: never pitch a company twice; one follow-up only; honour "no thanks";
never email anyone at Vanguard; outreach countries India, UK, Australia, US only.

Pitched by direct email (pitch + one follow-up, no replies seen): Clevertouch, KORE1,
Growth Natives, Sloane Staffing, HubSearch, Mason Frank, Market Recruitment, ADLIB,
Etumos, The Pedowitz Group, Sojourn Solutions, CS2, Leadous, Hoosh Marketing,
4Thought Marketing, MarCloud, Supermums, Niswey, Forward Role, iknowho, MarketPro.
Demand Spring: pitch cancelled (Canada).

Apollo sequences (Nov 10 – Dec 9, about 500 contacts, ~260 emails delivered, 3 replies
above): founding sponsors, course partners, bigger companies, India, UK and Australia.

Not yet pitched (addresses each company publishes itself; check before using):

| Company | Type | Country | Email |
|---|---|---|---|
| CRMT Digital | Marketing ops consultancy | UK/US | info@crmtdigital.com |
| saasguru | Salesforce training | AU/IN/US | support@saasguru.co |
| TransFunnel | HubSpot partner | India | support@transfunnel.com |
| Sercante | Pardot / Marketing Cloud training | US | training@sercante.com |
| MarTech Alliance (LXA) | MarTech training | UK | hello@martechalliance.com |
| GoLogica | SFMC training | India/US | info@gologica.com |
| Talentfoot | Digital / MarTech search | US | info@talentfoot.com |
| EMR | Marketing recruitment | UK | hello@emr.co.uk |
| Intelligent People | Marketing recruitment | UK | enquiries@intelligentpeople.co.uk |
| Grazitti Interactive | Marketo services | India/US | info@grazitti.com |
| Relationship One | Eloqua consultancy | US | info@relationshipone.com |
| DemandLab | Marketo agency | US | contact@demandlab.com |
| Bluprintx | Adobe / Salesforce consultancy | UK | growth@bluprintx.com |

Contact form only (no published email): Revenue Pulse, Third Republic, The Salesforce
Recruiter, Focus on Force, Kapturall, Stony Point, Datarati, Celarity, CRS Info
Solutions, Mondo.

Offer used: staffing firms get a free first month of Featured roles, then $99/month;
consultancies and training firms get a free first month of a "Sponsored by" panel on a
platform jobs page plus a weekly-email line, then $200/month.

## 6. Coming back: first steps

1. Renew martechjobs.io if it hasn't been (Namecheap → Domain List → Manage).
2. Open Claude Code on the `akashachanta01/martechstack` repository; CLAUDE.md loads itself.
   Reconnect connectors on claude.ai: Render, Resend, PostHog, Namecheap, Search Console.
3. Ask for a full health check: live job count, Workday status, errors, Google clicks.
4. Fix Workday first (section 2), then the search fixes (section 4).
5. The scheduled check-ins (daily check, weekly research, Monday search review, Tuesday
   LinkedIn post) were switched off on Dec 24 2026; set new ones up only if wanted.

Infrastructure IDs, analytics setup and all standing rules are in CLAUDE.md.
