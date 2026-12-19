# Fictional run — AI Rental & Home Search Monitor — monitor listings by real total cost, not bait price

Neighborhoods, values and links here are invented to show the method; they are not real listings. A fictional person sets: rent with a total-cost ceiling of R$ 900 per month; a region of three fictional neighborhoods in proximity order — Jardim Alto, Vila Serena and Parque Novo; purchase of land only, no ceiling defined; weekly updates. One round finds three rentals that show the rule working. Apartment in Jardim Alto: rent R$ 500 + condo fee R$ 350 + property tax R$ 80 = R$ 930 total cost, above the R$ 900 ceiling — the classic bait price, where the ad shouts "R$ 500" but the real cost overflows; it is recorded as above ceiling, market reference, with no finding alert. House in Vila Serena: rent R$ 620 + condo fee R$ 0 + tax R$ 60 = R$ 680, inside the ceiling; it enters as a new finding and generates an alert, with fictional link https://exemplo.invalid/imoveis/casa-vila-serena and the round date. Studio in Parque Novo: rent R$ 550 + tax R$ 50, condo fee not informed; known sum R$ 600 but total cost incomplete, so the recorded status is "to confirm (incomplete cost)" — classifying it as inside the ceiling without the fee would be deciding without data. On the purchase side, two fictional land listings enter their own tab with area and price, unmixed with rentals. A listing from the previous week that went offline is marked gone and reported once. The delivered result: an updated record with total cost calculated line by line, a tracking page by category and a short report with only what changed — 1 new finding inside the ceiling, 1 listing gone, 1 item to confirm.

## Ledger reconciliation

| Category | Count |
|---|---|
| Monthly total-cost ceiling (fictional) | R$ 900 |
| Bait apartment: 500 + 350 + 80 | R$ 930, above ceiling |
| House: 620 + 0 + 60 | R$ 680, inside ceiling |
| Studio known sum: 550 + 50, fee not informed | R$ 600 known, to confirm |
| Report: new inside / gone / to confirm | 1 / 1 / 1 |

The counts above are part of the invented example and must add up exactly as shown. They are not operating metrics.
