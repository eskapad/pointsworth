# PointsWorth

Instant valuation of airline miles and bank reward points across the Gulf and
Türkiye (UAE · KSA · Qatar · Bahrain · Kuwait · Türkiye). Pick a programme,
enter a points balance, get an estimated value range in AED, SAR, QAR, BHD,
KWD or USD — with the redemption scenarios that produced the range shown
underneath.

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # static build in dist/
```

No backend, no database — the whole site is static and deploys anywhere
(Vercel / Netlify / Cloudflare Pages).

## Where the numbers live

Everything editorial is in **`src/data/programs.js`**. Each programme has:

- `usd: { low, median, high }` — value of one point in USD. This is the
  number the whole site runs on.
- `bands` — one-line explanation of what kind of redemption each end of the
  range represents.
- `scenarios` — the modelled redemptions (route, points + fees vs cash fare,
  resulting cents-per-point) that justify the range. Shown in the UI.
- `confidence` — `high` (bank-published rates / well-documented awards),
  `medium` (derived from transfer ratios), `provisional` (modelled, flagged
  "est." in the UI).
- `sources` — public links backing the numbers.

Currency conversion uses the fixed USD pegs (AED 3.6725, SAR 3.75, QAR 3.64,
BHD 0.376) in `src/data/currencies.js`. KWD is pegged to a currency basket,
so an indicative rate (0.3066/USD) is used; Turkish Miles&Smiles is valued in
USD because the lira floats. A real FX API only becomes necessary if floating
display currencies (EGP, TRY…) are added.

## Updating valuations

1. Re-price each programme's scenarios (award cost + fees vs cash fare on the
   same flight) roughly monthly, or when a programme announces changes —
   e.g. Emirates' Classic Reward price rises from 20 May 2026.
2. Adjust `usd.low/median/high` and the scenario `cpp` values.
3. Bump `AS_OF` in `programs.js`.

## Valuation methodology (short version)

No airline or bank publishes "what a point is worth". The ranges here come
from two anchors:

- **Published redemption rates** — bank cashback tables (e.g. FAB 1 pt =
  AED 0.007, QNB 20 pts = QAR 1, SAB 1,000 pts = SAR 70–100) and transfer
  ratios (Mashreq 32 pts → 1 Skywards mile, Mokafaa 24 pts → 1 AlFursan
  mile, Amex UAE 2 MR → 1 Skywards mile).
- **Modelled award scenarios** — pricing a real route in points + fees
  against the cash fare for the same seat, e.g. DOH→LHR QSuite off-peak at
  42,500 Avios ≈ 4.5¢/Avios.

Low/high are real redemptions someone could make, not statistical bounds.

## Coverage notes

Several banks run **multiple parallel systems** — these are tracked as separate
programmes: Emirates NBD (Plus Points + Upoints), Emirates Islamic (SmartMiles;
its Cashback and Amazon points are separate schemes), FAB (FAB Rewards; the
Al Futtaim and Islamic variants redeem at similar rates).

**Co-brand cards** (Emirates NBD/EI Skywards cards, ADCB/ADIB Etihad cards,
QNB/CBQ/Doha Bank Qatar Airways cards) earn airline miles directly — value
those with the airline's entry, not a bank entry.

**Deliberately not listed** (no published redemption rate anywhere, no reliable
anchor to model from): QIB Absher, Dukhan Bank DAwards, Alinma akthr (formerly
Mazaya; its only anchor is a transfer into flynas nasmiles, which has no
published value). Riyadh Air Sfeer and flynas nasmiles are included but flagged
`provisional` because their values are modelled, not published.
(EI SmartMiles, Gulf Air Falconflyer and Doha Miles graduated from provisional
in the August 2026 refresh and RAKrewards in December 2026, when published
anchors appeared. flynas nasmiles graduated in November 2026 but went back to
provisional in December when flynas withdrew its published SAR rate.)

**August 2026 refresh highlights:** Emirates Skywards' May 2026 devaluation
(premium Classic/Upgrade Rewards +15%) trimmed the high end of Skywards and
every programme whose value derives from it (Amex UAE, Citi, CBD); FAB Rewards
was heavily devalued (old AED 0.007 cashback rate withdrawn); Mashreq Vantage
gained Qatar Avios (17:1) and Etihad (22:1) transfer partners, flipping its
best-use guidance from cashback to Avios.

**November 2026 refresh highlights:** Riyad Bank Hassad corrected ~10× down
(live rate is 10,000 pts = SAR 100, not 1,000) and dropped to `medium`;
flynas nasmiles left provisional on its published 100 pts = SAR 2 rate;
Standard Chartered 360° lost airline/hotel transfers (ended 1 Apr 2026);
Citi UAE re-anchored on its own published rates (no Skywards ratio is
published, so transfers are no longer valued) and upgraded to `high`;
ADCB TouchPoints low/high re-anchored on ADCB's published schedule.

**December 2026 refresh highlights:** Bank Albilad Mukafaat added (Saudia
publishes 30,000 pts → 1,000 AlFursan miles); RAKrewards left provisional on
RAKBANK's published 180,000 pts = AED 1,440 example; flynas nasmiles went back
to provisional (its new Reward Miles terms drop the SAR rate); Emirates NBD
Plus Points gained a valued Avios route (1:14); Al Rajhi Mokafaa re-based on the
bank-published 24:1 (the 18:1 figure had no source); QNB's low end re-anchored
on its 50 pts = QAR 1 bill rate, and its high end on the published 2:1 Avios ratio.

## Docker

```bash
docker compose up -d --build   # build + serve at http://localhost:8080
```

Or without compose:

```bash
docker build -t pointsworth .
docker run -d -p 8080:80 --name pointsworth pointsworth
```

Multi-stage build: `node:20-alpine` compiles the Vite bundle, `nginx:1.27-alpine`
serves the static output (~50 MB final image). Updating valuations =
edit `src/data/programs.js`, rebuild the image.
