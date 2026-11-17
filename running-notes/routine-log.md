# Routine log

Newest first.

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
