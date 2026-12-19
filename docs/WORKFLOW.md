# Workflow — AI Rental & Home Search Monitor — monitor listings by real total cost, not bait price

## Plain-language view

Stop digging through portals by hand: your agent monitors rentals by real total cost against your ceiling and reports only what changed. The owner answers the adaptation interview, approves external or irreversible items exactly, and receives a record that separates checked fact, inference, proposal and blocker.

## Steps

1. Fix region in proximity order, total-cost rent ceiling and purchase categories before searching, from the adaptation interview confirmed by the owner.
2. Search each configured portal in the same order every round, so comparison across rounds is valid.
3. Record only listings actually found, with type, neighborhood, rooms, area, price, condo fee, property tax, furnished or new/used, publication date and link.
4. Calculate each rental's total cost (rent + condo fee + property tax); missing data stays "not informed", never estimated, and incomplete cost gets "to confirm" status.
5. Separate what fits the ceiling from what is above it (above may stay as clearly marked market reference) and update the tracking page by category with price and proximity filters where allowed.
6. Re-verify old listings (active or gone), run count/price/link validation and record its output; reconcile tracking page and data record, listing every divergence.
7. Report only relevant change — new finding inside the ceiling, listing gone, relevant price change — and, with no change, say in one line that the page is updated.

## Inputs and outputs

Inputs: The owner's configuration from the adaptation interview: rent, purchase or both; total-cost ceiling; region in proximity order; purchase categories and ceiling; portals; frequency; what deserves an alert.; Listings actually found on the configured portals — or, without connectors, the links, exports or list the owner supplies for the agent to calculate and classify.; The previous round's dated record, so new, gone and price-changed are comparisons against a source, not memory.

Outputs: A dated record of findings by category, each with neighborhood, rooms, area, price, condo fee, tax, publication date and link — total cost calculated line by line for rentals.; A tracking page by category with price and proximity filters where the platform allows.; A short change-only report: new inside the ceiling, relevant price drops, listings gone, items to confirm.; A validation record (counts, prices, links) and an explicit list of divergences and unverifiable items.

## Failure behaviour

- Bait-price listing with a high condo fee: total cost decides, and above-ceiling listings may be kept only as clearly marked market reference, with no finding alert.
- Expired listing kept as active: re-verify every round; gone listings are marked and reported once.
- Expired login, 2FA, rate limit or source block: stop that item, report the exact state and continue only with what is independent — no retry loop, and coverage is only the portals actually searched.
- Source offline or contradictory data (same address, conflicting prices on two portals): record both values with date and source and mark the total unverified, without picking the convenient number.

A failure in one source or item does not silently cancel the rest, and a successful neighbouring item does not convert the blocked item into success.
