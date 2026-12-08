# Routine log

Newest first.

## 2026-12-08 — refresh-context (scheduled)

**Checked:** `refresh_by` frontmatter on all 10 dated docs against today (frontmatter and `refresh-schedule.md` agree; the October report's 2026-11-26 date is retired with it as history), the trigger list, and Slack #nsy-petl and #internal-petl from 2026-12-01 to today.

**Due:** nothing overdue. Due soon: `sub-context-docs/website-and-product-audit.md` on 2026-12-22 (14 days). The competitive landscape's watch-closely check was pencilled for about today, but its due date is 2027-01-15, so it isn't overdue. Next after that: the December performance report and the one-pager, both 2026-12-31.

**Re-ran:** nothing. The routine only re-runs overdue docs.

**Trigger check (Slack, read only):**
- **Black Friday may be ending.** Charley asked Rakesh on 2026-12-01 whether to "pause the BFCM ads today and shift focus to Holiday gifting." No reply on the sale ending or the post-sale price was found. When the site drops the Black Friday label or prices move, the website audit is due now. *(stated · Slack #nsy-petl, 2026-12-01)*
- **Account numbers moved up again.** Charley, 2026-12-07: "Up to a 2.50X ROAS in the account now and a blended ROAS of 3.28X, currently at a run rate of 2.47M in revenue for December." He also put November at "$1,934,407.12 and a blended ROAS of 2.69x" (blended, so not the same number as the report's $1,450,319 Meta revenue at 1.98). Goes into the December report on 2026-12-31. *(stated · Slack #nsy-petl)*
- No price change, leather case launch or new competitor push showed up in either channel. Colours requested for creators (Sahara Gold, Blush Gold, Red, Silver) are all already in the brain.
- Meta, AdWhispr, Notion and Fathom weren't pulled; nothing was due that needed them.

**Skipped and why:** nothing was overdue. No "not built yet" doc was built. Still open for Grace from earlier runs: free shipping $99 vs $129 in `brand-lens.md` and CLAUDE.md, the stale "PETL 15 | 15% OFF" and "Ships FedEx 2Day." lines rotating in live ads, the colour launch date (2026-11-04 vs Rakesh's 2026-11-11), and the homepage "simultaneously" and "Made for Apple Watch." wording.

## 2026-12-01 — refresh-context (scheduled)

**Checked:** `refresh_by` frontmatter on all 9 dated docs against today (frontmatter and `refresh-schedule.md` agree), the trigger list, and the phase spine (no Phase 2 or 3 docs exist yet, so nothing is stale by dependency).

**Due:** overdue since 2026-11-26: `audits/2026-10/2026-10-monthly-performance-report.md` (the November report) and `sub-context-docs/brand-profile-narrative.md`. Nothing else is due by 2026-12-15. Next up: `website-and-product-audit.md` 2026-12-22, and the competitive landscape's watch-closely check pencilled for about 2026-12-08 (its due date is 2027-01-15).

**Re-ran (two, the cap):**
1. **November monthly performance report**, new file `audits/2026-11/2026-11-monthly-performance-report.md`, via `parker-system/prompts/audits-monthly/monthly-performance-report.md`, October report carried forward. Generated 2026-12-01, refresh by 2026-12-31. Sources: Meta Ads MCP (account 3803347073290974, read only: monthly, weekly, campaign, ad set, ad, age and gender for the top five ads, asset feeds for ten creatives, activity log), Slack #nsy-petl and #internal-petl for all of November, Notion brief highlights for PETL120 and PETL97. The October report stays as history.
2. **Brand one-pager**, `sub-context-docs/brand-profile-narrative.md`, via `parker-system/prompts/brand-profile/brand-profile-narrative.md`, prior version carried forward, built on the re-run website audit and the November report. Generated 2026-12-01, refresh by 2026-12-31. Kept to one-pager length.

**What changed (for Grace — nothing in the brand lens or CLAUDE.md was overwritten):**
- **November: $731,912 spend at 1.98 ROAS, 9,476 purchases, $1,450,319 Meta revenue** (October 1.63). Most of the lift is order value: revenue per purchase rose from $129.80 to $153.05. Still about $160,000 under the 2.2 Meta goal for the month.
- **PETL120 "These Are Way Too Expensive" was NSY's breakout,** $62,987 at 2.13. NSY and in-house ran at parity: NSY about 45% of spend at 2.01, in-house about 54% at 1.98.
- **Stale claims live in the ad rotation.** Every flexible creative pulled rotates nine headlines and nine primary texts, including the headline "PETL 15 | 15% OFF" (PETL15 is dead per the brand lens), the description "Ships FedEx 2Day." (site says 3 to 5 business days), and a text ending "walk out the door at 100%." Per "rules govern new ads only," NSY shouldn't edit these; the brand lens says to flag stale live claims to Charley or Rakesh. This also corrects the October report, which said every ad carried one primary text and one headline.
- **Colour launch date conflict:** the brain says 2026-11-04; Rakesh wrote on 2026-11-11, "We are launching Two new colors today glacier and burgundy."
- **Stock:** Rakesh capped spend on 2026-11-13, "Dont increase spending any more we will be out of stock."
- **Free shipping $99 vs $129** is still unresolved in `brand-lens.md` and CLAUDE.md (flagged 2026-11-17 and 2026-11-24). The one-pager now follows the website audit ($99) and notes the lens conflict.
- The Instagram followers campaign spent $7,494 for one purchase in November, still running against the standing rule.
- PETL96, which Rakesh called a "Killer ad" on 2026-11-11, doesn't show in November's top 90 ads by spend. Data-limited.

**Skipped and why:** nothing else was overdue. No "not built yet" doc was built. `audits/INDEX.md` doesn't exist yet, so there was no index to regenerate. AdWhispr, Fathom and Gmail weren't needed for these two docs and weren't read.

## 2026-11-24 — refresh-context (scheduled)

**Checked:** `refresh_by` frontmatter on all 9 dated docs against today (frontmatter and `refresh-schedule.md` agree), plus the trigger list.

**Due:** overdue by trigger: `sub-context-docs/website-and-product-audit.md` (trigger fired 2026-11-17, held one week for the Black Friday offer). Due soon (2 days, 2026-11-26): `audits/2026-10/2026-10-monthly-performance-report.md` and `sub-context-docs/brand-profile-narrative.md`. Not overdue yet, so not re-run; they'll be overdue for the 2026-12-01 run.

**Re-ran:** `website-and-product-audit.md`, via `parker-system/prompts/brand-profile/website-and-product-audit.md`, prior version carried forward. New stamp: generated 2026-11-24, refresh by 2026-12-22. Sources: gopetl.com homepage, Silver PDP and refund policy (read live), Slack #nsy-petl and #internal-petl. The original PETL PDP and products.json hit HTTP 429, so original prices came from the homepage bundle module and the PDP upsell modal.

**What changed (for Grace — nothing in the brand lens or CLAUDE.md was overwritten):**
- **Free shipping is $99+ now, not $129,** Premium FedEx/UPS 3–5 business days; any order of 2+ PETL ships free. Under $99: $9.99 USPS Economy or $12.99 Premium. `brand-lens.md`, CLAUDE.md's hard rules and the one-pager still say "free shipping over $129." Confirm whether $99 is permanent or a Black Friday setting before updating them.
- **"Your third one costs $32" no longer works** (two originals now ship free; the step to three is $42.24). And "free shipping on 2+" for the original, flagged as wrong in older ads, is now true.
- **Black Friday is live** (Slack 2026-11-20: "We are live with blackfriday"). On site it's the standing 20/25/30% ladder labeled "Black Friday Deals: Up to 30% off packs" with a countdown. No extra discount on top, no end date in the page text. Single prices unchanged at $64.95 and $89.95.
- **Apple Watch wording on the site got stronger:** homepage says "Charge your iPhone with MagSafe while simultaneously powering your Apple Watch" and has a "Made for Apple Watch." heading. Our rules say never "at the same time" and avoid "Made for…" wording. Rules held; worth a word with Rakesh.
- Burgundy, Glacier and Silver PETL 2 Plus are all live at $89.95. The Silver PDP carries a stray "Cosmic Orange" heading and original-PETL Quick Specs (3000mAh, 70mm), a site fix for PETL's team.
- Proof counts: 1,602 reviews on the homepage, 1,522 on the PDP; PDP says "Sold out 9 times" (brand lens line says 7). "Over 1,400 reviews" stays true.

**Skipped and why:** monthly performance report and one-pager, not overdue until 2026-11-26. The one-pager's "two or more foundation docs re-run" trigger hasn't fired (one so far). No Meta, AdWhispr, Notion or Fathom pulls were needed for this doc.

## 2026-11-17 — refresh-context (scheduled)

**Checked:** `refresh_by` frontmatter on all 9 dated docs against today (frontmatter and `refresh-schedule.md` agree), plus the trigger list.

**Due:** nothing overdue. Due soon (9 days, 2026-11-26): `audits/2026-10/2026-10-monthly-performance-report.md` and `sub-context-docs/brand-profile-narrative.md`. Both become overdue before next Tuesday's run (2026-11-24 is still 2 days early), so they'll most likely re-run on 2026-12-01.

**Re-ran:** nothing. The routine only re-runs overdue docs.

**Trigger check (gopetl.com homepage, HTTP 200, 2026-11-17):**
- **Nov 4 colors are live.** Homepage banner reads "New Colors · PETL 2 Plus Burgundy & Glacier Are Here," both listed at $89.95. Silver isn't shown as a product. So `website-and-product-audit.md` is due now by trigger; marked in `refresh-schedule.md`. Not re-run this week: it isn't calendar-overdue, the PETL 2 Plus product page URL I tried returned 404 so I couldn't get a clean PDP read (needs data), and the Black Friday offer hasn't landed yet, so a re-run now would go stale within days.
- **Free shipping threshold contradicts the brand lens.** Site header says "Free Premium Shipping (FedEx/UPS) $99+" and the cart says "Spend $99.00 more to unlock FREE Premium shipping (FedEx/UPS), 3–5 days!" `brand-lens.md` and `website-and-product-audit.md` say free shipping starts at $129 (standard 2–3 days). Not overwritten; flagged for Grace. Correction: last week's log called the $99 line a match to the brand lens. It wasn't.
- Prices unchanged: $64.95 PETL, $89.95 PETL 2 Plus, "Bundle & save up to 30%." No Black Friday offer on the homepage yet.
- Email pop-up still offers 15% off on signup (already noted in the audit as WELCOME15). No change.
- Slack, Notion and Fathom weren't checked this run; site check only.

**Skipped and why:** monthly report and one-pager, not overdue yet. Website audit, held per the above.

## 2026-11-10 — refresh-context (scheduled)

**Checked:** `refresh_by` frontmatter on all 9 dated docs against today, plus the trigger list in `refresh-schedule.md`.

**Due:** nothing overdue. Nothing due within two weeks (by 2026-11-24). Next up, both due 2026-11-26 (16 days out): `audits/2026-10/2026-10-monthly-performance-report.md` and `sub-context-docs/brand-profile-narrative.md`. Next week's run will catch them as due soon.

**Re-ran:** nothing.

**Trigger check:**
- gopetl.com homepage loaded this time (HTTP 200). No mention of Burgundy, Glacier or Silver, and no Black Friday offer. Offer line reads "Bundle & save up to 30%" and "Free FedEx Premium Shipping $99+", which matches `brand-lens.md` (verified 2026-10-27). No contradiction to flag. *(verified · gopetl.com homepage, 2026-11-10)*
- The Nov 4 PETL 2 Plus color launch still isn't visible on the homepage. Homepage only, not the PDP, so this is data-limited. If it went live, `website-and-product-audit.md` is due now.
- Slack and Notion tools weren't available in this session, so no team-side trigger check.

**Skipped and why:** nothing was due, so nothing to skip.

## 2026-11-04 — refresh-context (scheduled)

**Checked:** every built doc's `refresh_by` against today, plus the trigger list in `refresh-schedule.md`.

**Due:** nothing overdue. Nothing due within two weeks (by 2026-11-18). Next up: `audits/2026-10/2026-10-monthly-performance-report.md` and `sub-context-docs/brand-profile-narrative.md`, both due 2026-11-26.

**Re-ran:** nothing.

**Skipped and why:**
- Trigger check, PETL 2 Plus Burgundy, Glacier and Silver launch (scheduled 2026-11-04): could not confirm it went live. Slack search since 2026-10-28 found no mention, and gopetl.com returned HTTP 429. If it is live, `website-and-product-audit.md` is due now (needs data: a clean PDP read). Left for next run or Grace.
- No Black Friday offer seen yet, so no price or offer contradiction to flag.

**Fixed:** `refresh-schedule.md` listed `brand-profile-narrative.md` under "not built yet", but the doc exists (built 2026-10-27, refresh_by 2026-11-26). Moved its line into the built section to match its frontmatter. No doc content changed.

## 2026-10-27 — routine armed

Weekly refresh set up as a local scheduled task on Grace's Mac (`petl-weekly-refresh`, Tuesdays 07:00, Auto mode). Re-runs up to two overdue docs per run; never builds "not built yet" docs; read-only on every tool. No other routines armed.
