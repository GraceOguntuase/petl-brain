# Routine log

Newest first.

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
