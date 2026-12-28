# Charabanc Financial — SEO Log

## 2026-12-28 — Trim over-length meta descriptions (5 pages)

**What changed:** Sitewide audit of every page's `<meta name="description">` against
the ~155–160 character guideline Google generally won't truncate in search results
(the same guideline the 2026-12-07 log entry applied to `<title>` tags). Five pages
were over 160 characters; all five are now 152–159. Only wording was tightened
(removed redundant words like "and" before "floorplan," "with" before "100%
financing," "approvals" where "to" already implies it) — no fact, rate, term, or claim
was added, removed, or changed:
- `commercial-financing.html`: 170 → 159 chars.
- `industries.html`: 175 → 154 chars.
- `limo-party-bus-financing.html`: 189 → 159 chars.
- `resources.html`: 193 → 156 chars.
- `manufacturing-printing.html`: 161 → 152 chars (the one page already right at the
  edge of the guideline; included for consistency while doing this pass).

Because `page()`'s single `description` argument also supplies `og:description` and
`twitter:description` (see `write()`'s comment on how OG/Twitter tags are derived),
each edit updated all three tags on that page in one place — no separate OG/Twitter
params to touch.

**Why:** With every "more landing pages" backlog item shipped (confirmed this week:
used bus, TRAC vs. loan, shuttle/cutaway, start-up charter, school bus, motorcoach
refinancing, plus the interactive tow-truck and limo/party-bus additions — all ten are
live and cross-linked), and every other backlog item blocked on Search Console, Google
Business Profile, directory logins, or facts only Alex/Frank have, this was the clearest
concrete, public-research-only gap: a sitewide description-length check (the sibling of
the already-completed title-length check) turned up five pages Google was likely
truncating or rewriting in search snippets.

**Needs Alex:** none — wording-only trim, no new claims.

**Found but out of scope this week — flagged for a future title-length cleanup pass:**
three page titles are over the ~60-character guideline (pre-existing, not touched by
this change): `construction-forestry.html` (64 chars, "Logging & Construction
Equipment Loans | Charabanc Financial"), `corporate-services.html` (63 chars, "Business
Valuation & M&A Advisory | Charabanc Financial"), and `services.html` (63 chars,
"Equipment Finance & Advisory Services | Charabanc Financial").

**Also noted, not built:** last week's log flagged Crestmont Capital's "Passenger Van
Financing" as a possible future landing-page topic. On review, it's a bigger leap than
prior additions like limo/party buses (still buses) — passenger vans (e.g., shuttle
vans) aren't mentioned anywhere on the site today as financeable equipment, so building
that page would mean implying a vehicle category Charabanc finances without
confirmation. Per the "skip and list under Needs Alex" rule, this is flagged as a
question rather than built: **does Charabanc finance passenger vans (e.g., Sprinter/
Transit-style shuttle vans), and if so, is a dedicated landing page worth building?**

**Validated:** every JSON-LD block parses, exactly one `<h1>` per page, no broken
internal `.html` links (sitewide check), every meta description now ≤160 characters
(max is now exactly 160, on `construction-forestry.html`, unchanged by this PR).
Screenshots not taken: this change only touches `<head>` meta tags (description/og:
description/twitter:description), so rendered page body and layout are byte-for-byte
unchanged from before — nothing visible to screenshot. Playwright's Python package also
isn't installed in this environment, consistent with the 2026-10-22 log note.

**What's next:** Candidate for a future week: fix the three title-length overages
found above. Items still blocked on Alex/Mike/Steven or external access: Search Console
sitemap/indexing status and baseline pull, Google Business Profile address fix +
directory citation cleanup, expanding the thin industry pages with real detail, and the
footer "Equipment Inventory" link decision. The passenger-van-financing question above
is a new "Needs Alex" item; if confirmed, it would be next week's or a future week's
landing-page addition following the same building blocks as the other bus pages.

## 2026-12-21 — Fix: "Specialized Bus Financing" card grid was missing 4 of 10 pages

**What changed:** The `BUS_CARDS` list that powers the "Specialized Bus Financing"
card grid on both the home page and the Industries page only had 6 entries
(motorcoach, used bus, church bus, start-up charter, shuttle/cutaway, school bus).
Added the 4 missing landing pages to that same list: tow truck financing, TRAC lease
vs. loan, motorcoach & bus refinancing, and limo & party bus financing. Each new card's
title/pill/description is a short restatement of that page's own hero copy — no new
facts, rates, terms, or claims anywhere.

**Why:** The 2026-11-16 and 2026-12-14 log entries both flagged this grid as a fixed
6-card list that hadn't kept up with new landing pages as they shipped. With every
"more landing pages" backlog item now built (10 bus/truck pages total), this was the
clearest concrete, public-research-only gap to close — it's pure internal linking and
discoverability (helps crawlers and visitors actually find the newer pages), not a new
content or market decision, so unlike recent weeks it needs no Alex fact-check on new
vehicle categories or buyer segments.

**Needs Alex:** none — no new facts or wording, only links added from existing page
copy.

**Validated:** JSON-LD parses on every page, exactly one `<h1>` per page, no broken
internal `.html` links (sitewide check), no page title changed so none newly exceed the
~60-character guideline. Screenshotted the home page and Industries page (desktop
1440px and mobile 390px) — both now show all 10 bus/truck cards in the existing
two-column (desktop) / single-column (mobile) grid, large font scale preserved, no
layout regressions.

**What's next:** Items still blocked on Alex/Mike/Steven or external access: Search
Console sitemap/indexing status and baseline pull, Google Business Profile address fix
+ directory citation cleanup, expanding the thin industry pages with real detail, and
the footer "Equipment Inventory" link decision. The limo/party bus page from last week
is still awaiting Alex's confirmation that it's a market Charabanc wants to target; this
week's change makes that page easier to find either way. No further public-research-only
backlog items are queued; next week's pick will likely need one of the above to unblock,
or a fresh idea from competitor/keyword research (noted this week: Crestmont Capital
markets a dedicated "Passenger Van Financing" page — a vehicle category not on this site
at all — as a possible future candidate, flagged here rather than built, since it would
be a new vehicle category needing Alex's confirmation same as limo/party bus).

## 2026-12-14 — New landing page: Limo Bus & Party Bus Financing

**What changed:** Added `/limo-party-bus-financing` using the existing landing-page
building blocks (`lp_hero`, `stat_strip`, `reasons`, `finance_tiles`, `steps`,
`faq_block`, `cta_band`), targeting "limo bus financing" / "party bus financing"
searches from limousine companies and party bus operators. Added "Limo & Party Buses"
to the Transportation page's equipment tag list, a new sentence in its "Specialized
Bus Financing" cross-link paragraph, the Industries nav dropdown, `sitemap.xml`, and
`_redirects`. FAQPage + BreadcrumbList JSON-LD included, consistent with the other
landing pages.

**Why:** Last week's log noted backlog item #4 (more landing pages) was fully shipped
and the next pick would need either an Alex/Mike/Steven unblock or a fresh idea from
competitor/keyword research. A web search of competitor bus-finance lenders (Crestmont
Capital, TopMark Funding) showed "limo bus financing" and "party bus financing" are
established, separately-marketed keyword categories — distinct from the charter/tour,
church, daily-route-shuttle, start-up-charter, and school segments Charabanc's existing
pages already target — and not mentioned anywhere on this site before now, so it's new
coverage rather than a duplicate of an existing page.

**All claims reused from existing site copy:** 100% financing available, 90-day
deferred payment options, seasonal payment options, A+ to C credit window, start-up
underwriting, $750K application-only path, new/used vehicles, TRAC-vs-loan comparison
(linked to the dedicated comparison page), and The Bus Coach affiliate callout — the
same generic "buys, sells, and consigns pre-owned motorcoaches and buses" wording used
on every other bus sub-type page, not a specific claim about limo/party bus inventory.
No new rates, terms, approval stats, lender claims, or client names were introduced.

**Needs Alex:** this is a new vehicle/market category for the site (unlike shuttle/
cutaway or school bus, which generalized facts already stated elsewhere on the site,
nothing previously said Charabanc finances limo or party buses). Please confirm before
merging that this is a market Charabanc actually wants to target, and that the buyer-
segment framing (limousine companies, party bus operators, wedding/prom/corporate event
transportation) is accurate.

**Validated:** JSON-LD parses on every page, exactly one `<h1>` per page, no broken
internal `.html` links (checked site-wide), new page's title is 48 characters with the
" | Charabanc Financial" suffix. Screenshotted the new page (desktop 1440px and mobile
390px) and the updated Transportation page — layout matches the other landing pages,
large font scale preserved.

**What's next:** Items still blocked on Alex/Mike/Steven or external access: Search
Console sitemap/indexing status and baseline pull, Google Business Profile address fix
+ directory citation cleanup, expanding the thin industry pages with real detail, and
the footer "Equipment Inventory" link decision. If Alex confirms the limo/party bus
market is a good fit, a future week could add it to the home/Industries "Specialized
Bus Financing" card grid (currently a fixed 6 cards from the original page set — tow
truck, TRAC lease vs. loan, and motorcoach refinancing aren't in that grid either, so
this follows existing precedent rather than a gap specific to this page).

## 2026-12-07 — Title-tag length cleanup (motorcoach + manufacturing/printing)

**What changed:** Shortened the two page titles flagged over the ~60-character
guideline in the last two weekly logs:
- `motorcoach-financing.html`: "Motorcoach &amp; Charter Bus Loans and TRAC Leases |
  Charabanc Financial" (68 chars) → "Motorcoach &amp; Charter Bus Financing | Charabanc
  Financial" (56 chars).
- `manufacturing-printing.html`: "Manufacturing &amp; Printing Equipment Loans |
  Charabanc Financial" (62 chars) → "Manufacturing &amp; Printing Financing |
  Charabanc Financial" (56 chars).

Only the `<title>`/`og:title`/`twitter:title` tags changed (both pages' `seo_title` in
`build_pages.py`); meta descriptions, H1s, and body copy are untouched, so the "loans
and TRAC leases" / "equipment loans" detail still shows in the description and page
body — it's only trimmed from the title tag. No new facts, rates, or claims.

**Why:** Every landing page in the original backlog list (#4) has shipped as of last
week, and every remaining backlog item needs Search Console, GBP, directory logins, or
facts only Alex/Frank have. These two titles were the one concrete, public-research-only
cleanup item explicitly flagged as the next candidate in the 2026-10-26 and 2026-11-16
log entries, so that's this week's one meaningful change.

**Needs Alex:** none — this is a pure title-length trim with no new claims.

**Validated:** JSON-LD parses on every page, exactly one `<h1>` per page, no broken
internal `.html` links, every page's title is now ≤60 characters (full sitewide
title-length check re-run, not just the two changed pages). Diff is limited to the two
pages' `<title>`, `og:title`, and `twitter:title` tags — no other markup changed.

**What's next:** All items still blocked on Alex/Mike/Steven or external access: Search
Console sitemap/indexing status and baseline pull, Google Business Profile address fix
+ directory citation cleanup, expanding the thin industry pages with real detail, and
the footer "Equipment Inventory" link decision. No further public-research-only backlog
items are queued; next week's pick will likely need one of the above to unblock, or a
fresh idea surfaced from competitor/keyword research.

## 2026-11-16 — New landing page: Motorcoach & Bus Refinancing

**What changed:** Added `/motorcoach-refinancing` using the existing landing-page
building blocks (`lp_hero`, `stat_strip`, `reasons`, `finance_tiles`, `steps`,
`faq_block`, `cta_band`), targeting "motorcoach refinancing" / "bus refinancing"
searches. Previously "Refinancing" only appeared as a `finance_tiles` entry on the
motorcoach, used-bus, shuttle/cutaway, school bus, and tow truck pages, plus two short
FAQ answers (on the motorcoach and used-bus pages); this pulls that into its own
dedicated resource, the same way the TRAC lease vs. loan page was carved out of the
motorcoach page's compare block. Added to the Industries nav dropdown, a new "Already
Own It?" cross-link section on the Transportation page, `sitemap.xml`, and
`_redirects`. The motorcoach and used-bus FAQ answers that mentioned refinancing now
link to this page instead of just stating the fact inline. FAQPage + BreadcrumbList
JSON-LD included, consistent with the other landing pages.

**Why:** Backlog item #4 (more landing pages) — the last of the originally-listed
topics (used bus, TRAC vs. loan, shuttle/cutaway, start-up charter, and school bus all
shipped in prior weeks; tow truck was an interactive addition from Alex). The prior
weekly log questioned whether a standalone refinancing page was still worth it given
refinancing already appears as a tile on five pages — a quick check of competitor bus
and motorcoach finance sites (ABC Companies, Customers Bank) showed several list
refinancing as its own named offering alongside new/used financing, which supports
giving it a dedicated keyword page here too.

**All claims reused from existing site copy:** "we refinance existing coaches as well
as financing purchases" (used-bus FAQ) and "we also refinance coaches you already own"
(motorcoach FAQ) generalized to the vehicle types that already carry a "Refinancing"
tile (motorcoaches, used buses, shuttle/cutaway, school buses, tow trucks); the A+ to C
credit window, $750K application-only path, and loan-vs-TRAC-lease structuring reuse
the site-wide `BUS_STATS`/`APPLY_STEPS` copy and the `trac-lease-vs-loan.html` compare
block. No new rates, terms, approval stats, lender claims, or client names were
introduced.

**Needs Alex:** none — this page only restates financing-structure facts already live
elsewhere on the site. Nothing here needs a fact check beyond the usual read-through.

**Validated:** JSON-LD parses on every page, exactly one `<h1>` per page, no broken
internal `.html` links (checked site-wide), new page's title is 52 characters with the
" | Charabanc Financial" suffix. Screenshotted the new page (desktop 1440px, mobile
390px) and the updated Transportation page (desktop) — layout matches the other
landing pages, large font scale preserved. (Pre-existing, unrelated to this change:
`motorcoach-financing.html`'s title is still 68 characters and
`manufacturing-printing.html`'s is 62, both over the ~60-char guideline — flagged
again here for a future cleanup pass.)

**What's next:** Backlog item #4 (more landing pages) is now complete — every topic on
the original list has a dedicated page. Items still blocked on Alex/Mike/Steven or
external access: Search Console baseline pull, Google Business Profile address fix +
directory cleanup, expanding the thin industry pages, and the footer "Equipment
Inventory" link decision (item #6). Next candidate for a future week, once those
unblock or a new public-research-only idea comes up: tidy the two pre-existing
over-length titles noted above.

## 2026-10-26 — New landing page: TRAC Lease vs. Loan

**What changed:** Added `/trac-lease-vs-loan` using the existing landing-page building
blocks (`lp_hero`, `stat_strip`, `reasons`, the `.compare` block, `finance_tiles`, `steps`,
`faq_block`, `cta_band`), targeting "TRAC lease vs loan" / "equipment loan vs TRAC lease"
searches. It lays out the loan-vs-TRAC-lease comparison that previously only lived as a
small block on the motorcoach page, plus a mention of municipal leases for public fleets.
Added to the Industries nav dropdown, a new "Loan or TRAC Lease?" cross-link section on
the Transportation page, `sitemap.xml`, and `_redirects`. FAQPage + BreadcrumbList JSON-LD
included, consistent with the other landing pages.

**Why:** Backlog item #4 (more landing pages) — the last of the originally-listed pages
other than motorcoach refinancing (used bus, shuttle/cutaway, start-up charter, and school
bus financing all shipped in prior weeks). The "Loan or TRAC lease: which is better for a
[coach/shuttle/bus/truck]?" FAQ on the start-up charter, shuttle/cutaway, school bus, and
tow truck pages previously linked to the motorcoach page's comparison block; those four
links now point to this dedicated page instead, since it's the canonical resource.

**All claims reused from existing site copy:** the equipment-loan vs. TRAC-lease
descriptions (ownership/equity vs. residual value and lower payment) are taken verbatim
from the existing `.compare` block on `motorcoach-financing.html`; municipal, capital, and
operating lease mentions reuse language already on the transportation and
commercial-financing pages; A+ to C credit, start-up underwriting, and the $750K
application-only path reuse the site-wide `APPLY_STEPS`/`BUS_STATS` copy. No new rates,
terms, approval stats, lender claims, or client names were introduced.

**Needs Alex:** none — this page only restates financing-structure facts already live
elsewhere on the site. Nothing here needs a fact check beyond the usual read-through.

**Validated:** JSON-LD parses on every page, exactly one `<h1>` per page, no broken
internal `.html` links (checked site-wide), new page's title is 41 characters with the
" | Charabanc Financial" suffix. Screenshotted at desktop (1440px) and mobile (390px)
widths — layout matches the other landing pages, large font scale preserved. (Separately,
and out of scope for this PR: `motorcoach-financing.html`'s existing title tag is 68
characters, over the ~60-char guideline — pre-existing, not introduced by this change,
flagged here for a future cleanup pass.)

**What's next:** The one remaining backlog landing page is motorcoach refinancing — worth
checking first whether a standalone page is still useful now that "Refinancing" already
appears as a `finance_tiles` entry on the motorcoach, used-bus, shuttle/cutaway, school
bus, and tow truck pages. Items still blocked on Alex/Mike/Steven or external access:
Search Console baseline pull, Google Business Profile address fix + directory cleanup,
expanding the thin industry pages, and the footer "Equipment Inventory" link decision.

## 2026-10-19 — New landing page: School Bus Financing

**What changed:** Added `/school-bus-financing` using the existing landing-page
building blocks (`lp_hero`, `stat_strip`, `reasons`, `finance_tiles`, `steps`, `faq_block`,
`cta_band`), targeting "school bus financing" searches from private schools, daycares,
Head Start programs, and student transportation contractors &mdash; explicitly not public
school district fleets, since the site has no claims or application process built for
district procurement. Added to the Industries nav dropdown, the home/Industries
"Specialized Bus Financing" card grid, the Transportation page's cross-link paragraph,
`sitemap.xml`, and `_redirects`. FAQPage + BreadcrumbList JSON-LD included, consistent
with the other bus landing pages.

**Why:** Backlog item #4 (more landing pages) &mdash; of the remaining pages listed
(TRAC lease vs. loan, school bus financing, motorcoach refinancing), this was the
clearest fit for the existing keyword-landing-page template: a distinct buyer segment
with real site content to draw on (school buses are already named as financeable
equipment on the Transportation and Used Bus Financing pages).

**All claims reused from existing site copy:** 100% financing available, 90-day deferred
payment options, A+ to C credit window, start-up underwriting, $750K application-only
approvals, new/used vehicles, TRAC-vs-loan comparison (linked to the motorcoach page),
and The Bus Coach affiliate callout. No new rates, terms, approval stats, lender claims,
or client names were introduced.

**Needs Alex (flagged on the PR):** the buyer-segment list (private/parochial schools,
daycare/Head Start, special-needs/paratransit contractors, student transportation
contractors) is new wording for the site &mdash; please confirm these are segments
Charabanc actually wants to target, and confirm it's correct to exclude public school
district fleets from this page.

**Validated:** JSON-LD parses, single `<h1>`, no broken internal links, title 52 chars
with suffix, screenshots taken at desktop and ~390px widths.

**What's next:** Remaining backlog landing pages &mdash; TRAC lease vs. loan (dedicated
page; currently only a comparison block on the motorcoach page) and motorcoach
refinancing. Items still blocked on Alex/Mike/Steven or external access: Search Console
baseline pull, Google Business Profile address fix + directory cleanup, expanding the
thin industry pages, and the footer "Equipment Inventory" link decision.

## 2026-10-14 — New landing page: Shuttle & Cutaway Bus Financing

**What changed:** Added `/shuttle-cutaway-bus-financing` using the existing landing-page
building blocks (`lp_hero`, `stat_strip`, `reasons`, `finance_tiles`, `steps`, `faq_block`,
`cta_band`), targeting "shuttle bus financing" / "cutaway bus financing" searches from
operators running daily routes (hotel/resort, senior living, daycare/camp, airport/corporate,
paratransit) rather than seasonal charter/tour work. Added to the Industries nav dropdown,
the home/Industries "Specialized Bus Financing" card grid, the Transportation page's
cross-link paragraph, `sitemap.xml`, and `_redirects`. FAQPage + BreadcrumbList JSON-LD
included, consistent with the other bus landing pages.

**Why:** Backlog item #4 (more landing pages) — this was the next bus-financing vertical
not yet covered (motorcoach, church, used-bus, and start-up-charter pages already existed).

**All claims reused from existing site copy:** 100% financing available, 90-day deferred
payment options, seasonal payment skips, A+ to C credit window, start-up underwriting,
$750K application-only approvals, new/used vehicles, TRAC-vs-loan comparison (linked to
the motorcoach page), and The Bus Coach affiliate callout. No new rates, terms, approval
stats, lender claims, or client names were introduced.

**Needs Alex (flagged on the PR):** the buyer-segment list (hotel/resort, senior living,
daycare/camp, airport/corporate, paratransit) is new wording for the site — please confirm
these are segments Charabanc actually wants to target before merge.

**Validated:** JSON-LD parses, single `<h1>`, no broken internal links, title ~53 chars
with suffix, screenshots taken at desktop and ~390px widths.

**What's next:** Remaining backlog landing pages — TRAC lease vs. loan (dedicated page;
currently only a comparison block on the motorcoach page), school bus financing, motorcoach
refinancing. Items still blocked on Alex/Mike/Steven or external access: Search Console
baseline pull, Google Business Profile address fix + directory cleanup, expanding the thin
industry pages, and the footer "Equipment Inventory" link decision.

## 2026-10-19 (follow-up)
- School bus page now includes public school districts (Alex confirmed Charabanc finances districts). District wording reuses the existing municipal-lease copy; title changed from "Private School Bus Financing" to "School Bus Financing".

## 2026-10-20 (follow-up)
- Frank: "school-style buses" changed to "school buses" everywhere; italics removed from heading accents site-wide (green color kept).

## 2026-10-22 (interactive, Alex)
- New `/tow-truck-financing` landing page for Charabanc's tow truck finance expansion. Added to the Industries nav, sitemap, and a short link section on the Transportation page.
- Facts from Alex: any truck size; trucks generally under 10 years old. Everything else reuses the site-wide industry features and APPLY_STEPS. Truck-type tiles (wreckers, rollbacks, rotators, integrated) are standard categories, flagged for review.
- Validated: JSON-LD parses, single `<h1>`, no broken internal links. Screenshots not taken (Playwright not installed locally); check the Deploy Preview at desktop and phone width.
