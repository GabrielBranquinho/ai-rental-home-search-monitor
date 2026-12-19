# Methodology — AI Rental & Home Search Monitor — monitor listings by real total cost, not bait price

## Mechanism

The mechanism is **total cost with missing data declared**. Judgment never uses advertised rent alone: it sums rent, condo fee and property tax and compares against the ceiling. Data the listing does not inform stays "not informed", never estimated — and an item with incomplete cost receives no inside/outside classification, because the known sum is not the cost. The search runs on the same portals, in the same order, every round: that is what makes "new", "gone" and "price changed" checkable claims rather than impressions, and each finding keeps publication date, round date and link because a price without a date becomes rumor in a week. Validation of counts, prices and links closes the round before the report, duplicates are kept out across cycles, and borderline listings (total just above the ceiling) stay on a short list for the next update; when nothing fits the ceiling in the main neighborhood, widen to the nearest neighboring areas before widening the price. On purchases, financing figures are reported only when verified in an official source on the consultation date, with known conflicts between sources flagged instead of silently resolved, and cash-only or repossessed/auction listings marked with their warnings. Evidence the method was measured before becoming public: its validator checked a real round on 2026-12-05 with 109 validated findings (8 rentals inside the ceiling configured at the time + 35 apartments + 46 houses + 20 land listings for purchase = 109) — aggregate only, with no neighborhood, individual price, link or personal ceiling published.

## What is mechanical and what is judgement

Mechanical checks count, compare, deduplicate, validate required fields and detect change against a declared source of truth. Judgement interprets ambiguous meaning, chooses among legitimate options and approves external consequences. A script or checklist may collect and compare; it must not decide meaning or publish by itself.

## Measurement

- Findings per round by category and status (inside ceiling, above ceiling, to confirm, gone), with the round date and portals actually searched as denominator.
- New, gone and price-changed counts per round, compared against the previous dated record in the same portal order.
- Share of rental findings with incomplete cost, so "to confirm" never silently inflates the inside-ceiling count.
- Validation output per round (counts, prices, links) and duplicates removed, recorded before the report is sent.

Every rate names its denominator and date. A small sample is reported as a small sample, not as a forecast. Missing measurement is “not measured”, never zero.

## Verification

The person or agent that performs the work does not verify it alone. Verification reads the source back, checks each done criterion, and records confirmed, divergent or not verifiable item by item.
