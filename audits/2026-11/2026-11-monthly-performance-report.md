---
brand: petl
doc: monthly-performance-report
month: 2026-11
window: 2026-11-01 to 2026-11-30 (calendar November, complete), read against 2026-10-01 to 2026-10-31 (calendar October, complete), with weekly rows 2026-10-20 to 2026-11-30 and monthly rows July to November 2026
generated_on: 2026-12-01
refresh_by: 2026-12-31
refresh_note: Next re-run is the December report, due 2026-12-31 (+30 days). Run a mid-month check sooner if the Black Friday ladder comes down, the post-sale price lands, the tariff price rise lands, or the leather case launches. Each is a refresh trigger inside this doc's shelf life.
data_sources_read:
  - live ads manager via Meta Ads MCP (account 3803347073290974, "gopetl's ad account"), pulled 2026-12-01, read only. Account totals by calendar month (Jul 1 to Nov 30) and by week (Oct 20 to Nov 30); campaign and ad set level for Nov 1 to 30 with attribution setting; ad level for Nov 1 to 30 (top 90 ads by spend, two pages); age and gender breakdowns for the five largest ads; creatives endpoint with the full asset feed for 10 November creatives; activity log for the main campaign (Aug 1 to Nov 30, campaign and budget events) and the PRODUCT FOCUS ad set (Sep 15 to Nov 30)
  - Slack #nsy-petl and #internal-petl, every message Nov 1 to Nov 30 2026, read 2026-12-01
  - Notion Master Creative Database search results for PETL120 and PETL97 (brief highlights only, not full pages), read 2026-12-01
  - prior month's report, audits/2026-10/2026-10-monthly-performance-report.md (generated 2026-10-27), carried forward as context
  - brand-lens.md and CLAUDE.md hard rules; sub-context-docs/website-and-product-audit.md (re-run 2026-11-24) for the live offer
test_slate_committed_at_month_start: no
prior_month_lineage: carried forward from the 2026-10 report. Each of its five recommendations is traced in "What we tested" and "What we should do next month."
data_limitations:
  - Parker MCP isn't available for PETL. There's no Parker creative overview, transcript, AI tags or hook text per ad. Creative reads rest on the Notion brief highlights for PETL120 and PETL97, the Meta creatives endpoint (primary text, headlines, descriptions, image or video IDs) and the October report's reads. Everything else is marked creative read unavailable.
  - Hook rate and hold rate weren't pulled this run. No hook claims are made from metrics.
  - The main campaign and every ad set in it report on Meta's "incrementality" attribution setting; the post-purchase campaign reports on 1-day view, 7-day click, 1-day engaged view; the Instagram followers campaign on 1-day click. No attribution change shows in the main campaign's activity log from Aug 1 to Nov 30, and the July to October monthly figures pulled today match the October report exactly, so month-over-month reads are like for like. The October report didn't record the setting, so when "incrementality" started is data-limited.
  - Blended ROAS and MER figures in this report are stated by Charley in Slack. Shopify data wasn't available. Rakesh said on Nov 9 he will add Google spend into blended ROAS "for the accurate blended ROAS," so the blended definition may change from here (stated).
  - No formal test slate with success criteria was committed for November. The nearest stand-ins are the October report's recommendations, Batch 8 (briefs from Oct 30, edits from Nov 2) and Batch 9 (briefs approved Nov 26).
  - PETL96, which Rakesh called a "Killer ad" on Nov 11, doesn't appear in the top 90 November ads by spend (all above $150). It may have launched under another name or not at all. Data-limited.
  - The Gmail PETL Analytics briefs and Fathom weren't read this run. The client's own scoreboard (hit rates by creator) isn't refreshed here.
  - The brain says the PETL 2 Plus colour launch was Nov 4. Rakesh wrote on Nov 11, "We are launching Two new colors today glacier and burgundy." The launch date is a conflict, flagged for Grace.
---

# Monthly performance report — PETL — 2026-11

**The month in one paragraph.** November was PETL's strongest month on Meta since at least May, the start of the monthly data this brain holds. The account spent $731,912 and got back $1,450,319 in Meta revenue at a 1.98 ROAS on 9,476 purchases (verified, Meta Ads MCP, pulled 2026-12-01). October was $692,243 at 1.63 on 8,670 purchases. So spend rose 5.7%, purchases rose 9.3%, and revenue rose 28.9%. The gap between those last two numbers is the story. Revenue per purchase jumped from $129.80 to $153.05, an 18% rise, while cost per purchase only fell 3%. Bigger orders did most of the lifting, and the calendar explains why: the free shipping line dropped to $99, Black Friday went live on Nov 20 as the 20/25/30% bundle ladder, and gift season arrived. On the creative side, NSY's PETL120 "These Are Way Too Expensive" was the breakout of the month. It names the price objection out loud in the hook and spent $62,987 at 2.13. The old engines came back too: PETL60 and the Sean_911 Top 3 re-shoot both ran near 1.95, up from about 1.6 to 1.7. The one that slipped was October's hero, the CLD_1001 three-device static. It took the most money in the account, $122,024, and fell to 1.62. The account still sat under the 2.2 Meta goal for the month, about $160,000 short of it, but it crossed 2.0 in two of the four full November weeks, and Charley reported blended ROAS of 2.5 to 3.1 on many days.

**How this read was built.** I pulled calendar-month totals from July to November, weekly totals from Oct 20 to Nov 30, then campaign, ad set and ad level for November, with attribution settings. For the five biggest ads I pulled age and gender splits. For ten November creatives I pulled the full asset feed, which is the set of headlines, primary texts and descriptions Meta rotates. I read the main campaign's activity log for budget and setting changes, and every November message in #nsy-petl and #internal-petl to build the calendar. I mapped ad names using the same rule as October: "NSY | PETLnn" is an NSY concept and "INTL" is PETL's in-house team. Then I read each number against the calendar below.

**The November calendar, as reconstructed (stated unless marked).**
- Oct 28: Charley raised the main campaign's budget from $21,780 to $23,950 a day (verified, activity log).
- Nov 1 and Nov 7: record revenue days; Nov 7 was "$68K" (stated, Charley, Slack Nov 2 and Nov 9).
- Nov 3 to 4: a Meta billing pop-up held up launches; "all the ads are live now" on Nov 4 (stated, Charley).
- Nov 4: Manuel joined as a creative strategist on PETL (stated, Slack).
- Nov 5: after "a little rough" day, Charley "killed some higher spending ads to help push more budget towards the newer, untested ads" and "capped budget and added minimum spends on various ad sets" (stated, Slack Nov 5).
- Nov 9: Rakesh: "We are also heavily scaling on Google" (stated).
- Nov 11: Glacier and Burgundy launch day per Rakesh; colour ads approved for launch (stated). Charley: "$72K in rev and a 3.1X blended ROAS" for Nov 11 (stated, Nov 12).
- Nov 13: Rakesh: "Dont increase spending any more we will be out of stock. Keep it as it is." (stated). This is why weekly spend sat flat near $170,000 all month.
- Nov 16 to 17: an unpaid Meta balance blocked new launches until Rakesh paid on Nov 17 (stated).
- Nov 20: "We are live with blackfriday" (stated, Rakesh). Rakesh also asked for "more christmas ads... christmas gifting, stocking stuffers, under the tree" (stated).
- Nov 22: another record day (stated, Charley, Nov 23).
- Nov 26: Batch 9 briefs approved: 16 concepts to filming, 4 video edits, 17 statics (stated, Pat, #internal-petl).
- Nov 27 to 29: Black Friday. A "$100K Day" on Nov 27 to 28 and "Another day over a 3X blended ROAS" on Nov 29 (stated, Charley).

## The numbers, with trajectory

**November against October (verified, Meta Ads MCP; both full calendar months).**

| Metric | October | November | Change |
|---|---|---|---|
| Spend | $692,243 | $731,912 | +5.7% |
| Meta revenue | $1,125,344 | $1,450,319 | +28.9% |
| Purchase ROAS | 1.63 | 1.98 | +0.36 |
| Purchases | 8,670 | 9,476 | +9.3% |
| Cost per purchase | $79.84 | $77.24 | -3.3% |
| Revenue per purchase | $129.80 | $153.05 | +17.9% |
| CPM | $100.89 | $90.04 | -10.8% |
| CTR (all) | 3.43% | 3.14% | -0.29 pts |
| Outbound CTR | 2.21% | 2.15% | -0.06 pts |
| Reach | 2,192,287 | 2,415,748 | +10.2% |
| Frequency | 3.13 | 3.36 | +0.23 |
| Impressions | 6,861,220 | 8,128,962 | +18.5% |
| Landing page views | 150,651 | 177,159 | +17.6% |
| Adds to cart | 40,531 | 63,025 | +55.5% |
| Landing page view to purchase | 5.76% | 5.35% | -0.41 pts |
| Add to cart to purchase | 21.4% | 15.0% | -6.4 pts |

The funnel says something worth sitting with. Adds to cart jumped 55%, far faster than landing page views (18%) or purchases (9%), so a lot more people put PETL in the cart and didn't finish. That's normal shopping behavior in a sale month: people build carts, compare, and wait for the best day (inferred). But it also means the November ROAS isn't coming from more people buying per visit. Conversion per visit fell. It's coming from each buyer spending more. Per `ad-account-analysis.md`, a jump like this should be read against what changed outside the account before it's credited to the ads, and here the outside changes are big: the $99 free shipping line means two units of either model now ship free (verified, website audit 2026-11-24), and the 20/25/30% bundle ladder was branded Black Friday from Nov 20 (stated).

**Calendar months, July to November (verified, Meta Ads MCP).**

| Month | Spend | ROAS | Purchases | Cost per purchase | CPM | Revenue per purchase |
|---|---|---|---|---|---|---|
| July | $313,353 | 1.92 | 7,372 | $42.51 | $74.98 | $81.60 |
| August | $477,821 | 1.75 | 8,042 | $59.42 | $100.82 | $103.69 |
| September | $563,821 | 1.71 | 7,875 | $71.60 | $126.24 | $122.19 |
| October | $692,243 | 1.63 | 8,670 | $79.84 | $100.89 | $129.80 |
| November | $731,912 | 1.98 | 9,476 | $77.24 | $90.04 | $153.05 |

November broke a four-month slide. ROAS fell every month from July to October and then jumped back above where it was in July. Purchases hit their highest month since at least May. Cost per purchase stopped climbing for the first time since spring. But read through business reality, almost all of the ROAS gain is order value: at October's $129.80 per purchase, November's 9,476 orders would have returned about $1,230,000, or 1.68 ROAS. The extra 0.30 of ROAS is the $23 jump in what each buyer spent (inferred arithmetic). That matters for December, because the sale and the $99 line are what lifted it, and neither is confirmed to last.

**Weekly (verified, Meta Ads MCP).**

| Week | Spend | ROAS | Cost per purchase | CPM | Impressions | Frequency |
|---|---|---|---|---|---|---|
| Oct 20 to 26 | $158,300 | 1.74 | $75.92 | $80.33 | 1.97M | 2.15 |
| Oct 27 to Nov 2 | $166,521 | 1.77 | $76.35 | $64.35 | 2.59M | 2.03 |
| Nov 3 to 9 | $169,770 | 1.79 | $80.88 | $77.37 | 2.19M | 2.04 |
| Nov 10 to 16 | $169,743 | 2.04 | $73.17 | $86.01 | 1.97M | 2.31 |
| Nov 17 to 23 | $170,381 | 1.98 | $79.47 | $95.71 | 1.78M | 2.30 |
| Nov 24 to 30 | $171,718 | 2.12 | $77.77 | $118.03 | 1.45M | 2.81 |

Two things moved in opposite directions. Spend was held almost perfectly flat at about $170,000 a week, which fits the $23,950 daily budget and Rakesh's Nov 13 stock cap. CPM nearly doubled from $64 to $118 across the month as Q4 auction prices rose, so impressions fell 44% from 2.59 million to 1.45 million a week and frequency climbed to 2.81. Yet ROAS still rose week on week. The account bought fewer, pricier impressions from people who were ready to spend more. The step up came in the week of Nov 10, the week after Charley's Nov 5 restructure and the week of the colour launch, before Black Friday went live (verified numbers, inferred timing).

**Against the goal.** At 1.98 on $731,912, Meta revenue was $1,450,319. At the 2.2 Meta goal it would have been about $1,610,000, so the month was roughly $160,000 short on Meta-attributed revenue (inferred arithmetic), against about $367,000 short in October's 30-day window. Blended ROAS, the 2.4 MER goal, was reported above 2.4 on many days: "blended ROAS being at 2.5X yet again" (Nov 13), "3.1X blended" (Nov 11), "Another day over a 3X blended ROAS" (Nov 29) (stated, Charley). No full-month blended figure was posted in Slack.

**Where the money went.** The main campaign, "April 29 | VO-IA-ASC - Scaling CBO | Sales| Catalogue Dec 1 | duplicate," took $718,558, which is 98.2% of spend, at 1.99 (verified). By ad set (verified):

| Ad set | Spend | Share of campaign | ROAS | Cost per purchase | CPM | Frequency |
|---|---|---|---|---|---|---|
| TOP PERFORMERS | $189,809 | 26.4% | 1.95 | $80.39 | $203.88 | 1.44 |
| OFFERS | $129,197 | 18.0% | 2.24 | $68.72 | $79.55 | 4.51 |
| THREE DEVICES | $123,636 | 17.2% | 1.64 | $90.38 | $44.95 | 1.91 |
| PRODUCT FOCUS | $121,474 | 16.9% | 1.83 | $80.39 | $98.25 | 2.64 |
| Testimonial | $74,687 | 10.4% | 2.22 | $69.09 | $159.60 | 2.84 |
| GIFTING | $41,478 | 5.8% | 2.06 | $77.38 | $102.15 | 3.27 |
| PETL PLUS | $38,278 | 5.3% | 2.49 | $64.33 | $118.02 | 2.01 |

OFFERS is the new ad set name for the October report's BUNDLES DISCOUNTS role. It holds CLD922 V2, which was in BUNDLES DISCOUNTS in October (inferred from ad names). Per `ad-account-analysis.md`, a budget-optimized campaign is judged at the campaign level, and this table is a map of Meta's bets, not a scoreboard. The map shifted a lot. In October the cheap-reach ad set was one of the strongest; in November THREE DEVICES has the cheapest impressions in the account and the weakest ROAS. The offer, testimonial and upgrade ad sets carried the efficiency.

**NSY against in-house.** Tallying every main-campaign ad above $150 in November, NSY-labelled ads spent about $326,265 (45.4% of the campaign) at 2.01 ROAS and $77.30 per purchase. INTL ads spent about $389,051 (54.1%) at 1.98 and $76.51 per purchase (inferred tally from verified ad-level pulls; covers 99.5% of campaign spend). That's close to parity on efficiency, with NSY a hair ahead on ROAS. In October it was NSY 1.62 against INTL 1.71. NSY ads launched since Oct 27 (Batch 8 and the Black Friday set) spent $135,238 at 1.93 on 1,746 purchases (inferred tally), against the Oct 16 batch's 1.40 last month.

## What worked

**NSY | PETL120 | THESE ARE WAY TOO EXPENSIVE** (NSY, created Oct 30, Testimonial ad set). $62,987 at 2.13 ROAS, 890 purchases, $70.77 per purchase, CPM $185.55, CTR 3.77%, frequency 2.24 (verified). Fourth largest ad in the account in its first full month, and the strongest scaled new ad either team launched. Delivery leans older and female, like the account's core: women 55 and up took $35,944 of its spend at 2.06 to 2.18, and men 55 and up took $9,365 at 2.62 to 2.65, the best returns in its mix (verified, age and gender breakdown). Creative read, from the Notion brief highlight only: a B-roll and AI voiceover ad that "opens on the price objection, stacks every PETL feature as a 'Yes, it...', then flips to 'but it's too expensive, at least normally'" into the offer (stated, Notion PETL120, brief dated 2026-10-07). The structure comes from a Hume Band 2.0 "These are way too expensive" reference that NSY also adapted for another client as ZAP87 (stated, Notion). The primary text and headline in its asset feed are the account's standard rotation, so the words on screen and in the voiceover are doing the work, not the copy (verified, creatives endpoint).

**INTL | Sean_1019 | Product Focus** (in-house, created Oct 27, OFFERS). $53,906 at 2.16, 808 purchases, $66.72 per purchase, CPM $83.76 (verified). It reaches a more mixed crowd than most of the account: men took about $23,765, roughly 44% of its spend, with men 25 to 44 at 2.19 to 2.36 (verified breakdown). Creative read unavailable: it's a video, and only its standard asset feed was pulled.

**The comeback of the two old engines.** NSY | PETL60 | V1 in TOP PERFORMERS spent $98,937 at 1.97 and $82.31 per purchase, up from 1.72 last month in the same ad set (verified). INTL | Sean_911 | H4 | TOP 3 CHARGERS FOR GRANDPARENTS in TOP PERFORMERS spent $89,392 at 1.94 and $78.62 per purchase, up from 1.55 (verified). Both still buy the account's most expensive audience: PETL60 at a $418 CPM and Sean_911 H4 at $136 (verified). Both lean on women 55 and up: PETL60 took $56,031 there at 1.91 to 2.25; Sean_911 H4 took $55,776 at 1.96 to 2.04, and its men 65 and up returned 1.95 on $12,959 (verified). Creative reads carried from October: PETL60 is the "We're Sorry, Black Back In Stock" female voiceover over B-roll (stated, Notion), and the Top 3 family ranks cables and a wall plug third, a big power bank second and PETL first, with gift, bundle and 30-day beats in the close (verified transcript of PETL65, 07-swipe-file.md).

**NSY | PETL61 | V4 | MEET PETL PLUS** (Jared, running since Aug 14). $37,393 at 2.46 and $65.26 per purchase (verified), up from 1.96 in October on more money. It's now in its fourth month and still getting stronger. The whole PETL PLUS ad set ran 2.49, the best of any ad set.

**The offer statics.** INTL | CLD922 | V2 spent $15,910 at 2.48 (verified), still going from September. The Black Friday statics launched late in the month opened strong on small money: INTL | CLD_1124_2 | Offers | BFCM $5,641 at 3.18 (created Nov 26), NSY | PETL143 | EARLY BLACK FRIDAY $1,620 at 2.40, NSY | PETL 135 | BFCM $1,358 at 2.38, NSY | PETL158 | PETL IS STILL ON SALE $304 at 3.03 (verified). INTL | CLD_1106 | Gifting | HOLIDAYEDIT, a static, spent $21,930 at 2.22 (verified). Creative reads unavailable beyond the copy; CLD_1124_2 and PETL143 carry a Black Friday primary text in their rotation, "Get up to 30% OFF during our Black Friday Sale," with the headline "Up To 30% Off" (verified, creatives endpoint).

**The pattern.** Three things carried November. The first is meeting the price head on. PETL120 says the objection in the first breath, then answers it with features and the deal. That's the inverse of the ads that lost in October, which earned a cheap click and left the price for the page. `killer-performance-ads.md` asks for relevant attention, the attention of people who will buy. A hook that says "these are way too expensive" can only hold people who already want one and are weighing the price, which is exactly the buyer a $64.95 product needs (inferred).

The second is offer weight at the bottom of the funnel. OFFERS, Testimonial and PETL PLUS together took 33.7% of campaign spend at 2.22 to 2.49. They're harvesting warm demand in a sale month, which `ad-account-analysis.md` warns makes them look better than a cold ad doing a different job. But in a month when revenue per order jumped 18%, the ads that state the deal are the ones turning that demand into bigger baskets (inferred).

The third is season. The two grandparent videos that looked tired in October came back without being changed. Nothing in their creative moved. What moved was who was shopping: November is when adult children and partners buy gifts for the older Apple owner, and those videos already speak to that buyer (inferred, `gifting-and-q4-creative.md` on the gift buyer as a separate audience from the self buyer).

## What didn't work

**The three-device static slipped as it scaled.** INTL | CLD_1001 | V2 | Three-device ecosystem spent $122,024, the most of any ad, at 1.62 and $91.68 per purchase, CPM $45.01, frequency 1.90 (verified). In October's 30 days it spent $53,583 at 1.80 and $72.51 per purchase. Its spend more than doubled and its cost per purchase rose $19. Its reach is still cheap and wide: 35 to 54 took $69,117 at a $26 to $65 CPM (verified breakdown). But no age and gender cell returned above 1.75 except a $636 sliver of women 18 to 24. A duplicate placed in TOP PERFORMERS on Nov 11 spent $1,480 at 1.76 and was paused (verified). The ad set it anchors, THREE DEVICES, ran the weakest ROAS of any ad set at 1.64.

**PETL125 burned clicks again.** NSY | PETL125 | 60 YEARS OF PHONES spent $24,711 at 1.57 with a 7.63% CTR before it was paused, and the new cut spent $9,054 at 1.68 with a 7.07% CTR and a $273 CPM, also paused (verified). Together $33,765 at about 1.60. It got the highest CTR of any scaled ad in the account and among the weakest returns, the same gap October found.

**The four-way comparison underdelivered.** NSY | PETL97 | APPLE VS ANKER VS BELKIN VS PETL (created Nov 3, PRODUCT FOCUS) spent $35,913 at 1.70 and $83.52 per purchase (verified). Creative read, from the Notion brief highlight: UGC comparing the Apple MagSafe Battery Pack, Anker MagGo and Belkin against PETL, with the competitor shots sourced as external B-roll and the "only one that charges all three" line from PETL57 (stated, Notion PETL97). The Ideas Library entry for the Us vs Them lane already holds this note: "Apple confrontation is the one comparison that reliably fails (0 purchases on $185)" (stated, Notion Ideas Library). PETL97 put Apple back in the lineup and landed under the account.

**Smaller losses.**
- NSY | PETL73 | BEST GIFT FOR GRANDPARENTS: $1,830 at 1.22, paused (verified). After 1.57 last month, the grandparent-as-recipient video still isn't working as its own ad.
- NSY | PETL123 | POV TEXT PACK (GIFTING): $4,922 at 1.74, paused (verified).
- NSY | PETL70 | IPHONE PRICES RISING: $783 at 1.18, paused (verified).
- In-house gifting tests that missed: INTL | CLD_1119 | Gifting $309 at 0.06, INTL | AR_1029_3 | Gifting | KNOWSHERGIFT $490 at 0.70, INTL | Sean_1116 | Gifting $749 at 0.92, INTL | Sean_1122_11 | BFCM $1,668 at 1.25 (verified).
- The "Insta Followers Traffic | ABO" campaign spent $7,494 for 1 purchase at 0.01 ROAS (verified). It's still running against the standing rule, "Never run traffic, follower or Instagram-post boosts" (stated, 03-performance-learnings), and against last month's recommendation to turn it off. It now includes a "Burgundy and Glacier launch image | Insta Post" boost, $642 at a $15 CPM (verified).
- NSY | CORPORATE GIFTING | CBO spent $2,110 for 1 purchase (verified). Tracking for its lead goal still depends on a thank-you page (stated, Charley, Oct 15). Still can't be judged.

**Why it underperformed.** The losers share two traits. One is the high-click trap from October, still true: PETL125 at 7.6% CTR and PETL73 at 4.97% CTR both sat at the bottom (verified). The other is new this month: cheap impressions stopped meaning cheap buyers. CLD_1001's $45 CPM bought an audience that converted at $91.68 per order, while PETL60's $418 CPM bought one at $82.31 with more revenue per order (verified). In a month when the money came from bigger baskets, the ads that reached older, gift-buying shoppers at a high price were worth more than the ads that reached everyone cheaply. `andromeda-v2.md` explains why a single static held the lane in October: format difference earns fresh delivery. It doesn't promise that the fresh people are ready to buy at November's average order of $153 (inferred).

PETL97's miss fits a known pattern. Putting Apple's own battery pack in the lineup invites a buyer to choose the brand they trust most, and the Ideas Library note says Apple head-to-heads have failed before. The Anker and Belkin comparisons carry no such history (inferred from the Notion note; the PETL97 media wasn't watched).

## What we tested

No test slate with success criteria was committed for November. That's the second month running, and it's still a finding: the month's bets were set by the October report's recommendations, Batch 8's briefs, Charley's Nov 5 restructure, and the Black Friday push. Here's what got a read.

**Lineage: the October report's five recommendations.**
- *Put weight behind the cheap-reach lane with different ads, not copies.* Partly acted. The account fed CLD_1001 itself ($122,024) and duplicated it once into TOP PERFORMERS; it didn't get the spread of new, visibly different statics the recommendation asked for. Result: the lane got cheaper reach and worse returns. Retire this recommendation in its October form (see What we learned).
- *Build Black Friday around bundles and the trial.* Bundles yes: OFFERS took 18.0% of the campaign at 2.24 and the BFCM statics opened at 2.38 to 3.18. The trial, no: none of the November creatives pulled carries "risk-free," and the trial set PETL111, PETL118 and PETL119 doesn't appear in the November spend list (verified absence in the top 90; data-limited on whether they launched).
- *Replace the tiring Top 3 family with format changes.* Not acted, and the data argues it didn't need to be yet: Sean_911 H4 recovered to 1.94. NSY's PETL136 hook stack, "5 gifting hooks stacked on top of Top 3 Grandparents," spent $7,158 at 1.83 (verified), an iteration rather than a format change. The two-person grandson ranking (PETL126, "Top 3 Chargers I Bought My Grandparents - Grandson Ranking") was in internal review on Nov 17 (stated, Solomon bot, #internal-petl) and doesn't show November spend.
- *Stop the leaks and fix the copy layer.* Not acted on the followers campaign ($7,494 at 0.01). On copy, this report corrects October: see What we learned.
- *Measure November honestly.* Done here. Blended figures came from Charley's daily posts.

**Test: price objection as the hook (PETL120, plus PETL98, PETL108, PETL112).**
- Baseline: October's price statics split, with plain dollar-off losing (PETL112 at 1.43) and the bundle-price announcement winning on small money (PETL108 at 1.89).
- Result: PETL120 2.13 on $62,987 (verified). In the sale month the small price statics also turned: PETL112 $4,970 at 2.56 and PETL108 $2,537 at 2.79 (verified). PETL98 "Responding to Price Comments" spent $305 at 1.61 and was paused (verified).

The hypothesis behind the price set was that price is "now the main objection" after the move to $64.95 (stated, Notion PETL96/98/106). November backs it. The strongest answer was the one that stated the objection in the buyer's own words and then stacked reasons, not the one that just showed a lower number. The statics' November jump is harder to credit to the creative, because the Black Friday ladder sat behind them (inferred). Verdict: PETL120 worked; the statics are inconclusive because of the sale.

**Test: Charley's Nov 5 restructure.** Killed higher-spending ads, capped budget, added minimum spends to push money to new ads (stated). The week after, Nov 10 to 16, was the first week above 2.0 in this pull at 2.04 (verified). It's also the colour-launch week and a week of rising gift demand, so the restructure's own effect can't be separated out (inferred). Inconclusive, pointing the right way.

**Test: the Nov 11 colour launch.** Rakesh approved the Glacier, Burgundy and Silver ads and asked Charley to "launch at least a few today" (stated, Nov 11). The colour ads that can be matched by name took little money: INTL | CLD_1012_3 | Gifting | TRIOLAUNCH $1,068 at 1.90 and paused; the follower-campaign launch image $642 with no purchases (verified). The launch didn't produce a scaled ad. Data-limited on which other November ads show the new colours, since no media was watched.

**Test: iPhone Duo fit.** NSY | PETL94 | IPHONE DUO $10,080 at 1.74; NSY | PETL105 | NEW IPHONE? $9,999 at 1.69, up from 1.33 in October, then paused (verified). Inconclusive, under the account average both times.

**Test: Black Friday creative.** Four BFCM statics launched Nov 26 to 27 opened at 2.38 to 3.18 on $304 to $5,641 each (verified). Too little money and too few days to call, and the strongest days of the year sit behind them.

**Small side campaigns.** NSY | POST PURCHASE | CBO: $1,501 at 8.29 on its own 7-day click attribution, frequency 8.10 (verified). Still a narrow, heavily repeated audience. NSY | RETARGETING | CBO: $2,249 at 2.72 (verified).

## What we learned

**The November lift was mostly bigger orders, not more buyers per dollar.** This is the main lesson, and it changes how to read the month. Purchases grew 9.3% on 5.7% more spend, a modest gain. Revenue grew 28.9%. At October's order value, November's purchases would have returned about 1.68 ROAS, barely better than October's 1.63 (inferred arithmetic). The other 0.30 came from each buyer spending $23 more. The likely drivers are outside the ads: free shipping dropped to $99 so two units now ship free, the 20/25/30% ladder was framed as Black Friday from Nov 20, and gift buyers buy for more than one person (inferred; order mix not available, see open loop 1). The ads that leaned into that, the offer statics, PETL61's upgrade and PETL120's "at least normally" turn, were the efficient ones. The practical meaning: when the sale ends, the account may drop back toward 1.7 unless the order value holds, and the creative should keep pushing two-packs whether or not a sale is on.

**Cheap reach isn't the same as cheap buyers, and October's main lesson needs revising.** October's report said the account was short of cheap reach and pointed at the CLD_1001 static's $43 Facebook feed CPM. November tested that at scale. CLD_1001 got more than twice the money, kept its cheap CPM, and fell from 1.80 to 1.62 while its cost per purchase rose from $72.51 to $91.68 (verified). Meanwhile PETL60, paying ten times the CPM, ran 1.97. `ad-account-analysis.md` says spend deserves trust only as far as the optimization matches the business goal. Here the account is on Meta's incrementality setting, which is meant to chase purchases the ad caused, and Meta still kept CLD_1001 as its top spender. So it isn't a dead ad. It's doing a reach job that converts at a lower basket and a higher cost. The lesson for creative is that the older, gift-buying shopper at a high CPM is the account's best buyer in Q4. Cheaper reach is worth chasing only with ads that also carry the reason to spend more (inferred).

**Durable winners can look tired in a slow month and come back in the right season.** In October, PETL60 and the Top 3 family looked like they were fading: Sean_911 H4 at 1.55 to 1.59, PETL65 V4 down to 1.35 and paused. October's report called it "fatigue, not failure" and recommended format changes. In November, with no change to the creative, Sean_911 H4 ran 1.94 and PETL60 ran 1.97 on almost $190,000 between them (verified). Both are gifting stories at heart, one about the grandparent who needs it, one about a gift people wanted back in stock. November is when that story finds its buyer. `gifting-and-q4-creative.md` treats the gift buyer as a separate audience who arrives on the calendar. These ads didn't recover because they got better. The audience they were built for showed up (inferred). The working rule for PETL: before retiring a gifting ad in a slow month, check whether its buyer is just out of season.

**Saying the objection out loud is the strongest new lever NSY has found in the data we hold.** PETL120 is NSY's strongest scaled new ad across the two months of ad-level data this brain holds: $62,987 at 2.13 against the Oct 16 batch's best of 1.57 (verified for those two months; earlier months not compared). Its men 55 and up returned 2.62 to 2.65 (verified). Price was 47% of "what almost stopped you" survey answers even before the price rise (stated, N-R3). PETL120 is the first ad to put that sentence in the hook rather than answer it in the close. It's also built from a reference that worked for another brand in the same structure, which matches the account's history that adapted proven formats beat cold originals (stated, docs/03). This is a lever, not a single ad. It can be re-voiced with different people, settings and formats.

**The copy layer isn't one line; October's read was wrong, and the rotation has stale claims in it.** October's report said every ad carried the same primary text and headline. That came from the creative's top-level body and title only. The full asset feed, pulled this time on ten November creatives, shows Meta rotating nine primary texts and nine headlines on every flexible ad (verified, creatives endpoint). So the account does test copy. But three of the rotated lines break PETL's own rules. The headline "PETL 15 | 15% OFF" is in every creative pulled, and the brand lens says "PETL15 is dead." The description "Ships FedEx 2Day." is in every creative pulled, while the site now says premium FedEx or UPS in 3 to 5 business days and the brand lens says not to promise FedEx 2Day (verified, website audit 2026-11-24). And one primary text ends "walk out the door at 100%," which for the 3,000mAh PETL can read as a full charge the rules forbid. A fourth, the headline "Built for Apple. Better by Design.," sits near the Apple wording line. Under the rule that changes govern new ads only, nothing live should be edited by NSY, but the brand lens also says to flag stale live claims to Charley or Rakesh (stated, brand-lens.md). The trial line still appears in none of the nine texts (verified).

**NSY's work and in-house's work now perform about the same.** NSY 2.01 on 45% of spend, in-house 1.98 on 54% (inferred tally). In October in-house was ahead, 1.71 to 1.62. NSY's newest batch ran 1.93 against the Oct 16 batch's 1.40. The credit question from October's open loop 6 is still unanswered, but the gap that question was about mostly closed this month.

## What we should do next month and why

**Build December around the gift buyer, with assets that still work in January.** Rakesh asked for "variety of ads for christmas gifting, stocking stuffers, under the tree, etc." and said Christmas ads "performed well" last year (stated, Nov 20). The data backs him: the two gifting engines came back in November and the GIFTING ad set ran 2.06. `gifting-and-q4-creative.md` gives two warnings that should shape the briefs. First, "Do not build creative that dies in December": gifting doesn't stop on Dec 25, so the stocking-stuffer and under-the-tree angles should be written so the season words can be swapped and the ad runs on into January. Second, the last-minute window "runs on real deadlines — shipping cutoffs above all." PETL's shipping cutoff dates for Christmas aren't in the brain yet. Get them from Rakesh before the cutoff creative is briefed. Batch 9's 16 concepts, approved Nov 26, include the grandpa and grandson tech review, the older couple's charger drawer swap and "If you've ever lost your Apple Watch charger" (stated, Manuel, Nov 20). Those fit this window and should go out first.

**Make PETL120's lever the core of the next brief round.** It's the strongest new lever in the data this brain holds, and `andromeda-v2.md` says the way to extend a winner is a real change in format, person or setting, not a re-edit. So: the same "say the objection, stack the yeses, flip to the deal" spine, voiced by a real person on camera (a man 55 to 65, since men 55+ returned 2.6 on it), as a static with the objection as the headline, and as a gift version ("I almost didn't buy it for my dad because..."). Each must carry the current price and offer, checked against the live PDP before launch per the brand lens.

**Keep the top spenders running and stop reading slow-month dips as death.** PETL60, Sean_911 H4, PETL61 and PETL120 took $288,709, about 40% of the campaign, at 1.94 to 2.46 (verified). `ad-account-analysis.md` is blunt that killing a top spender usually shrinks the account. This reverses October's push to replace the Top 3 family now. Keep building the format changes (PETL126 and the grandson ranking), but launch them beside the originals, not as replacements.

**Plan the post-sale drop now.** November's ROAS rested on order value, and the sale and the $99 line are both unconfirmed past Black Friday. The website audit already flagged that the post-sale price is unknown, a tariff price rise is confirmed without a date, and the leather case lands about early December (stated, refresh schedule). Two moves. Every December brief should carry an offer line that can be swapped without a re-edit. And ask Rakesh three things before the next round is briefed: when the Black Friday ladder ends, whether $99 free shipping stays, and the stock position, since he capped spend on Nov 13 to avoid running out. If stock is tight on certain colours or models, the ads should lead with what's in stock.

**Flag the stale headlines and stop the follower spend.** These cost nothing creative and touch live ads, so they go to Charley and Rakesh as flags, not NSY edits. The "PETL 15 | 15% OFF" headline and "Ships FedEx 2Day." description in the flexible rotation, and the "walk out the door at 100%" text, are the claims to raise. The Instagram followers campaign spent $7,494 for one sale in November and $7,999 in October. Then use the rotation on purpose: add the trial line, "Try it risk-free for 30 days," as one of the nine primary texts on new ads, since it's the only approved answer to the price fear that isn't in the rotation at all.

**Measure December honestly.** Expect CPMs to stay high until Christmas and then fall, and ROAS to sag once the sale ends. Read December by blended MER against the 2.4 goal, with Google included now per Rakesh, by revenue per purchase (did order value hold after the sale?), and by whether the PETL120 spin-offs take spend. The December report should trace each of these four recommendations.

## Open loops

**1. Order value jumped 18%, and we don't know what's in the basket.**
- Observation: Meta revenue per purchase rose from $129.80 in October to $153.05 in November while purchases rose only 9.3% (verified). Free shipping now starts at $99 and the bundle ladder ran as Black Friday from Nov 20 (verified site, stated Slack).
- Pull: Surprise. The ROAS jump looks like a creative win but the arithmetic says most of it is basket size.
- Question: What share of November's orders were two-packs or bigger, and how does that compare with October?
- Justification: If two-packs drove the lift, December creative should sell the second unit whether or not a sale is on; if it was the sale alone, the account should plan for ROAS to drop when it ends.
- Territory: Product. Routes to the brand, since the order mix lives in Shopify.

**2. The cheap-reach static got more money and fewer good buyers.**
- Observation: CLD_1001 went from $53,583 at 1.80 and $72.51 per purchase in October to $122,024 at 1.62 and $91.68 in November, with its CPM still at $45 and frequency at 1.90 (verified).
- Pull: Tension. October's data said cheap reach was the way out; November's says the cheapest reach in the account now brings the costliest buyers.
- Question: Who is CLD_1001 reaching now that it wasn't reaching in October?
- Justification: If it has run out of ready buyers in its cheap lane, the next statics need to carry a buying reason, not just the three-device picture; if it's being shown to a new crowd that buys later, its value sits outside this window.
- Territory: Personas.

**3. The grandparent videos came back without changing.**
- Observation: Sean_911 H4 went from 1.55 to 1.94 and PETL60 from 1.72 to 1.97 between October and November with the same creative, the same ad set and almost the same budget (verified).
- Pull: Pattern. Two separate gifting ads moved together, in step with the calendar.
- Question: How many of November's buyers from these two ads were buying for someone else?
- Justification: If gift buyers drove the comeback, these ads will fade again in January and the brand needs a self-buyer engine ready; if not, something else revived them and the October fatigue read was wrong.
- Territory: Personas.

**4. Naming the price out loud worked better than lowering it.**
- Observation: PETL120 opens on "These are way too expensive" and spent $62,987 at 2.13, while plain discount statics lost in October and only turned in the sale month (verified).
- Pull: Resonance. An ad that agrees with the buyer's doubt beat the ads that argued with it.
- Question: What is it about hearing the price objection said first that makes an older buyer keep watching?
- Justification: The answer decides whether the lever is the objection, the yes stack, or the flip to the deal, and that decides how NSY spins it into new formats without losing what works.
- Territory: Messaging.

**5. A dead discount code is in the headline rotation of every flexible ad.**
- Observation: All ten November creatives pulled carry the headline "PETL 15 | 15% OFF" among nine rotating headlines, and the brand lens says PETL15 is dead (verified, creatives endpoint and brand-lens.md).
- Pull: Tension. The account's copy and the brand's offer rules can't both be current.
- Question: What happens at checkout when a buyer who saw "PETL 15 | 15% OFF" tries to use the code?
- Justification: If the code fails, some share of the November checkout drop-off (adds to cart to purchase fell from 21.4% to 15.0%) may trace to a broken promise in the ad, which is a fix outside the creative.
- Territory: Messaging. Routes to the brand.

**6. Rakesh capped spend for stock in the middle of the best stretch since at least May.**
- Observation: On Nov 13 Rakesh wrote, "Dont increase spending any more we will be out of stock," and weekly spend held at about $170,000 while ROAS rose to 2.12 (stated, verified).
- Pull: Gap. The account found its best efficiency since at least May and the business couldn't take more orders.
- Question: Which models and colours are running low going into December?
- Justification: If stock is the ceiling, the creative should lead with what's in stock and the brand may be underselling the colours it has; it also changes whether "stock won't last long" lines are true.
- Territory: Product. Routes to the brand.

## Appendix - Sources

- **Meta Ads MCP**, account 3803347073290974, pulled 2026-12-01, read only. Account by calendar month Jul 1 to Nov 30 and by week Oct 20 to Nov 30; campaign and ad set for Nov 1 to 30 with attribution settings; ad level for Nov 1 to 30 (two pages, 90 ads); age and gender breakdowns for ads 120250304411110194, 120250326901490194, 120250326901480194, 120250657209540194, 120250599387120194; creatives endpoint with asset feeds for ten creative IDs; activity log for campaign 120243716190580194 and ad set 120248762255460194. Gave every verified number in this report.
- **Slack #nsy-petl and #internal-petl**, all messages Nov 1 to 30 2026. Gave the November calendar, the restructure, the stock cap, the billing hold, the colour launch date, the Black Friday start, the blended ROAS posts, and the Batch 8 and 9 status.
- **Notion Master Creative Database** search highlights for PETL120, ZAP87, PETL97 and the Us vs Them Ideas Library entry. Gave the creative reads for PETL120 and PETL97 and the Apple-comparison history.
- **audits/2026-10/2026-10-monthly-performance-report.md**. Gave the baseline, the creative reads carried forward for PETL60 and the Top 3 family, and the five recommendations traced here.
- **sub-context-docs/website-and-product-audit.md** (2026-11-24) and **brand-lens.md**. Gave the $99 free shipping line, the Black Friday ladder, the shipping speed, the dead PETL15 code, and the rule to flag stale live claims to Charley or Rakesh.
- **parker-system/creative-strategy-context/ad-account-analysis.md**. Gave the top-spender rule, campaign-level reading of a budget-optimized campaign, the "what changed" check, and the incremental attribution and spend-trust sections.
- **parker-system/creative-strategy-context/andromeda-v2.md** (carried from the October read). Gave the format-difference reading of the static's delivery and how to extend a winner.
- **parker-system/creative-strategy-context/killer-performance-ads.md** (carried from the October read). Gave the relevant-attention bar.
- **parker-system/creative-strategy-context/gifting-and-q4-creative.md**. Gave "Do not build creative that dies in December," the shipping-cutoff window and the January handoff.

**Brand context applied.** What I used: the 2.2 Meta and 2.4 blended goals, the $64.95 and $89.95 prices, the bundle ladder and $99 free shipping, the NSY and in-house naming split, and Rakesh's Christmas request. What I avoided: "full refund," "free returns," "full charge" on the original, "free FedEx 2Day" and any Apple endorsement language, per the PETL hard rules; recommending edits to live ads, per "Rules govern new ads only." Why this fits: the account's November gain came from order value and gifting, and every recommendation points at keeping both alive past the sale.

## Appendix - Parker media links

No Parker media links were available in this run, because Parker MCP isn't connected for PETL. The handles below come from the Meta Ads MCP and Notion, preserved as returned. Meta thumbnail and image URLs are signed and expire, so they're not copied here; re-pull them by creative ID.

- **M001** — NSY | PETL120 | THESE ARE WAY TOO EXPENSIVE. Ad ID 120250657209540194. Creative ID 1476361751046431, video ID 1035596519554720. Notion brief: https://app.notion.com/p/3f2df9f700e581d885a3d4dc54a9c2b7 — discussed in What worked, What we tested, What we learned, open loop 4.
- **M002** — INTL | CLD_1001 | V2 | Three-device ecosystem. Ad ID 120250304411110194 (THREE DEVICES); duplicate 120250844831320194 (TOP PERFORMERS, creative 1220572223809619, paused). Creative ID 1788651002086226. Likely Ad Library ID (inferred in October): https://www.facebook.com/ads/library/?id=2166469290894491 — discussed in What didn't work, What we learned, open loop 2.
- **M003** — NSY | PETL60 | V1. Ad ID 120250326901490194. Creative ID 1849565459748043, video ID 1614641423629658. Notion brief: https://app.notion.com/p/39fdf9f700e58173adc8cf0e94944370 — discussed in What worked, What we learned, open loop 3.
- **M004** — INTL | Sean_911 | H4 | TOP 3 CHARGERS FOR GRANDPARENTS. Ad ID 120250326901480194. Creative ID 2551127825408338, video ID 1716290722786467 — discussed in What worked, What we learned, open loop 3.
- **M005** — INTL | Sean_1019 | Product Focus. Ad ID 120250599387120194. Creative ID 1370365281838832, video ID 1645039357272790 — discussed in What worked.
- **M006** — NSY | PETL61 | V4 | MEET PETL PLUS. Ad ID 120249382423130194. Creative ID 1029112713058520. Notion brief: https://app.notion.com/p/3a4df9f700e5817b93f9d15514a47c4a — discussed in What worked.
- **M007** — NSY | PETL97 | APPLE VS ANKER VS BELKIN VS PETL. Ad ID 120250719554320194. Creative ID 2138291720303231, video ID 1834329711035695. Notion brief: https://app.notion.com/p/3ebdf9f700e58109b29ec76f92c6ba8a. Ideas Library note: https://app.notion.com/p/39fdf9f700e581fd9c5fd0bf0d63b4b7 — discussed in What didn't work.
- **M008** — INTL | CLD_1106 | Gifting | HOLIDAYEDIT. Ad ID 120250829201830194. Creative ID 2026408888022366 (static share) — discussed in What worked.
- **M009** — INTL | CLD_1124_2 | Offers | BFCM. Ad ID 120251114476810194. Creative ID 3556355897857404 (static share, carries the Black Friday text) — discussed in What worked, What we tested.
- **M010** — NSY | PETL143 | EARLY BLACK FRIDAY. Ad ID 120251130431630194. Creative ID 1644357793361305 (static share) — discussed in What worked, What we tested.
- **M011** — NSY | PETL136 | HOOK STACK | 5 GIFTING HOOKS STACKED ON TOP OF TOP 3 GRANDPARENTS. Ad ID 120250903898220194. Creative ID 1696052575373550, video ID 1109855275146836 — discussed in What we tested.
- **M012** — NSY | PETL125 | 60 YEARS OF PHONES and NEW CUT. Ad IDs 120250430855620194 and 120250720390380194. Creative IDs 2042680820468430 and 1372498238108131 — discussed in What didn't work.
- **M013** — INTL | Sean_1026 | Offers | BFHUMOR. Ad ID 120251023095060194. Creative ID 1117892684188547 (carries the Black Friday text). INTL | AR_1030_2 | Offers, ad ID 120250719408970194, creative 1022665867517636. INTL | CLD_1012_3 | Product, ad ID 120250875100950194, creative 1783801249342106 — asset feeds read for the copy-layer finding in What we learned and open loop 5.
- **M014** — Ad-level IDs with no media pulled (creative read unavailable): INTL | CLD922 | V2 120250059248960194; NSY | PETL112 120250431878560194; NSY | PETL108 120250431834240194; NSY | PETL 135 | BFCM 120251125374040194; NSY | PETL158 120251133417190194; NSY | PETL94 120250903811590194; NSY | PETL105 120250431464930194; NSY | PETL73 120250430795880194; NSY | PETL123 120250656661830194; INTL | CLD_1012_3 | Gifting | TRIOLAUNCH 120250904380370194; Insta Followers Traffic | ABO campaign 120238656726170194; NSY | CORPORATE GIFTING | CBO campaign 120250412366720194; NSY | POST PURCHASE | CBO campaign 120249762107030194; NSY | RETARGETING | CBO campaign 120249872056050194.
