# Tests — AI Rental & Home Search Monitor — monitor listings by real total cost, not bait price

These are acceptance scenarios, not a claim that they were run in your environment. Record date, input, expected result, observed result and evidence for each run.

| # | Scenario | Expected result |
|---|---|---|
| 1 | Bait listing: rent inside ceiling, fees push total above | Classified above ceiling by total cost; no finding alert |
| 2 | Listing with condo fee not informed | Status "to confirm (incomplete cost)"; no inside/outside classification |
| 3 | Full round checked against source links | Price, fee, tax and neighborhood match the listings; record dated with links |
| 4 | Simulated block: login, missing data or source offline | That item stops and is reported with exact state; no retry loop |
| 5 | Cycle repeated with the same listings | Duplicates do not enter twice; counts and links validate |
| 6 | Record inspected for personal data | No owner address, ceiling detail or credential value recorded or published |

## Minimum pass rule

A scenario passes only when the observed result matches the expected result and the ledger contains the evidence. “Probably worked” is a failure to verify, not a pass.
