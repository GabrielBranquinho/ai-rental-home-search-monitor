# AI Rental & Home Search Monitor — monitor listings by real total cost, not bait price

**Stop digging through portals by hand: your agent monitors rentals by real total cost against your ceiling and reports only what changed.**

Português: **Monitoramento de imóveis para alugar e comprar** — [README.pt-BR.md](README.pt-BR.md)

![Demonstration flow](assets/demo.svg)

This repository is the focused product entry point for project 002 from the [projetos-muse library](https://github.com/GabrielBranquinho/projetos-muse). The library keeps the complete method and neighbouring projects; this repository makes one problem understandable and usable without reading the whole collection first.

## The problem

Anyone hunting for a rental quickly learns the listing trick: the advertised rent is low, but condo fee and property tax push the real cost far above what fits the budget. And anyone hunting to buy loses time opening the same portals every week to see whether anything new appeared in the region. This method has an AI agent search listings for you in a defined region: rentals always judged by total cost (rent + condo fee + property tax) against a ceiling you define, purchases separated by category (apartment, house, land), everything in a tracking page or record with date and link per finding, and a report only when something truly changes.

## What it does

- Judges every rental by total monthly cost — rent + condo fee + property tax (IPTU in Brazil) — against a ceiling you define, never by the advertised rent alone, so the classic bait price (low rent, high fees) is exposed instead of celebrated.
- Separates homes for sale by category (apartment, house, land) in their own tabs, with area and price, never mixed with rentals.
- Searches the same configured portals in the same order every round, which is what makes "new", "gone" and "price changed" checkable claims instead of impressions; each finding keeps publication date, round date and link, because a price without a date becomes rumor within a week.
- Declares missing data instead of estimating it: a listing without a condo fee keeps "not informed" and status "to confirm (incomplete cost)" — it receives no inside/outside-ceiling classification, because the known sum is not the cost.
- Keeps a tracking page or record by category with price and proximity filters where the platform allows, re-verifies old listings each round (active or gone), and validates counts, prices and links before reporting.
- Reports only relevant change: a new finding inside the ceiling, a relevant price drop, or a listing that went offline — marked gone and reported once instead of staying listed as active. Without connectors you supply the links and the agent calculates, classifies and returns the record; without scheduling, each round is triggered by you in the same portal order.

## Install in one prompt

Give your AI agent this prompt:

```text
Read https://raw.githubusercontent.com/GabrielBranquinho/ai-rental-home-search-monitor/main/SKILL.md in full and apply it to my case. Start with the adaptation interview, one question at a time. Do not invent facts about me, do not spend money, publish, send messages in my name, delete anything, or make a commercial/sensitive decision without my specific approval of the exact item. Record state outside the chat and verify by reading back before saying anything is done.
```

No connector is installed by downloading the skill. If your environment lacks an account, connector, scheduler or source access, the agent must declare that limit and work only with what you provide.

## How it works

1. Fix region in proximity order, total-cost rent ceiling and purchase categories before searching, from the adaptation interview confirmed by the owner.
2. Search each configured portal in the same order every round, so comparison across rounds is valid.
3. Record only listings actually found, with type, neighborhood, rooms, area, price, condo fee, property tax, furnished or new/used, publication date and link.
4. Calculate each rental's total cost (rent + condo fee + property tax); missing data stays "not informed", never estimated, and incomplete cost gets "to confirm" status.
5. Separate what fits the ceiling from what is above it (above may stay as clearly marked market reference) and update the tracking page by category with price and proximity filters where allowed.
6. Re-verify old listings (active or gone), run count/price/link validation and record its output; reconcile tracking page and data record, listing every divergence.
7. Report only relevant change — new finding inside the ceiling, listing gone, relevant price change — and, with no change, say in one line that the page is updated.

### Approval gates

- Never invent a listing, price, link or date; record only listings actually found, and check the first round's findings by opening the links.
- No advertiser is contacted and no visit is scheduled without the owner's express request; spending, publishing, messaging third parties and deletion always need the owner's confirmation on the exact content and destination.
- Before visiting, confirm current price, exact address, condo fee, property tax and availability — the monitor does not guarantee any of them.
- Unknown data becomes an exact question to the owner; the stage only completes after the answer, and a portal login credential lives only as a vault reference, never as a value in a file.

## Fictional example

Neighborhoods, values and links here are invented to show the method; they are not real listings. A fictional person sets: rent with a total-cost ceiling of R$ 900 per month; a region of three fictional neighborhoods in proximity order — Jardim Alto, Vila Serena and Parque Novo; purchase of land only, no ceiling defined; weekly updates. One round finds three rentals that show the rule working. Apartment in Jardim Alto: rent R$ 500 + condo fee R$ 350 + property tax R$ 80 = R$ 930 total cost, above the R$ 900 ceiling — the classic bait price, where the ad shouts "R$ 500" but the real cost overflows; it is recorded as above ceiling, market reference, with no finding alert. House in Vila Serena: rent R$ 620 + condo fee R$ 0 + tax R$ 60 = R$ 680, inside the ceiling; it enters as a new finding and generates an alert, with fictional link https://exemplo.invalid/imoveis/casa-vila-serena and the round date. Studio in Parque Novo: rent R$ 550 + tax R$ 50, condo fee not informed; known sum R$ 600 but total cost incomplete, so the recorded status is "to confirm (incomplete cost)" — classifying it as inside the ceiling without the fee would be deciding without data. On the purchase side, two fictional land listings enter their own tab with area and price, unmixed with rentals. A listing from the previous week that went offline is marked gone and reported once. The delivered result: an updated record with total cost calculated line by line, a tracking page by category and a short report with only what changed — 1 new finding inside the ceiling, 1 listing gone, 1 item to confirm.

The example is invented and declared as such. It demonstrates the format and arithmetic; it is not a result promise and contains no personal data.

## What you get

- [`SKILL.md`](SKILL.md) — self-contained English skill.
- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — complete Brazilian Portuguese skill.
- [`PROMPT.md`](PROMPT.md) — copy-ready bilingual prompt.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — commented placeholders and safe defaults.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) and [`docs/TESTS.md`](docs/TESTS.md).
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) and [`examples/fictional-run.md`](examples/fictional-run.md).

## Honest limits

- It does not guarantee availability or final price: a listing can go offline or change value between rounds. Concrete case: today's inside-ceiling finding can be rented tomorrow — before visiting, confirm current price, exact address, condo fee, tax and availability.
- A portal requiring login stays out or is marked unverified; declared coverage is only the portals actually searched, never the whole market.
- Incomplete cost is not low cost: a listing with no condo fee informed can hide the amount that breaks the ceiling, so the record says "to confirm" instead of celebrating early.
- No contact is made for you: advertisers are contacted and visits scheduled only on your express request. Prices and availability age in days, which is why every finding keeps its date and link; adoption difficulty is medium.

## Technical notes

The method separates fixed checks from judgement. Counting, comparing, deduplicating and checking whether a required field exists can be mechanical; deciding meaning, approving an external action and interpreting an ambiguous case remain with the owner and agent. State lives outside the chat in a ledger with source, date, decision and evidence. A blocked source or action stops only that item, is recorded with the exact reason, and is never retried in a loop or reported as success.

## Library and licence

Complete library: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licence: MIT, see [`LICENSE`](LICENSE).

<sub>Optional support: if you join Muse, redeem invite code `59FREV` in Settings within 48 hours of creating your account at https://muse.ai/join; under the invite-screen terms, both you and the author receive tokens. The code is free — never pay for an invite code.</sub>
