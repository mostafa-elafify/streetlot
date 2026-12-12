# StreetLot

**One household's recyclables aren't worth a collector's trip. A street's are.**

Built for **Arbiter Hacks V1** — Theme Track: *Rethinking Waste*.

Live demo: https://mostafa-elafify.github.io/streetlot/

## The problem

In dense Egyptian neighbourhoods a household throws out a kilo or two of paper, PET and metal a week. A collector's round costs time and fuel, so a single bag is not worth collecting — it goes into the general waste and ends up buried or burned. The material is recyclable; the *trip* is not economic.

## What StreetLot does

StreetLot turns a street into one buyer.

1. A household picks what it is throwing out (material + weight) and adds it to the street lot.
2. 2. The lot is priced from a per-material price table and shown against a pickup threshold — the point where a trip pays.
   3. 3. When the lot crosses the threshold, the street can offer it. The app ranks the collectors who can take it and builds the route.
      4. 4. The collector view shows the ordered stops, the dis# StreetLot

**One household's recyclables aren't worth a collector's trip. A street's are.**

Built for **Arbiter Hacks V1** — Theme Track: *Rethinking Waste*.

Live demo: https://mostafa-elafify.github.io/streetlot/

## The problem

In dense Egyptian neighbourhoods a household throws out a kilo or two of paper, PET and metal a week. A collector's round costs time and fuel, so a single bag is not worth collecting — it goes into the general waste and ends up buried or burned. The material is recyclable; the *trip* is not economic.

## What StreetLot does

StreetLot turns a street into one buyer.

1. A household picks what it is throwing out (material + weight) and adds it to the street lot.
2. The lot is priced from a per-material price table and shown against a pickup threshold — the point where a trip pays.
3. When the lot crosses the threshold, the street can offer it. The app ranks the collectors who can take it and builds the route.
4. The collector view shows the ordered stops, the distance, the total weight and the payout.
5. The impact panel tracks kilograms diverted, money returned to homes and separate trips avoided.

## How it is built

- One static page: HTML, CSS, vanilla JavaScript. No framework, no build step, no backend.
- State lives in `localStorage`; there are no accounts and no server.
- Routing: nearest-neighbour construction followed by 2-opt improvement, computed in the browser.
- Pricing, buildings and collectors are a **synthetic demo dataset written by hand for the demo**. They are not market rates, not real addresses, and not an offer to buy or sell anything.
- No external APIs, no API keys, no analytics, no network requests at runtime.

## What is next

- Real price feeds per city and per material grade, contributed by the collectors themselves.
- Weighing at pickup so the payout is settled on measured weight rather than a household estimate.
- A collector app with saved rounds and a shared history of what a street actually delivers.
- Municipal drop-off points as a fallback when a lot never reaches the threshold.

## AI disclosure

AI tools were used while building this project: drafting and debugging the code, and writing this text. Every claim here was checked by running the deployed page, including the routing numbers shown in the demo.

## Licence

MIT.
