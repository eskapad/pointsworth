# December 2026 refresh: open questions

Automated monthly refresh, run 2026-12-01/02. The items below were **not**
changed because the evidence was incomplete or a judgement call is needed.

## Held back

- **Alinma akthr (formerly "Mazaya")**: flynas's partner page publishes
  24 akthr = 1 nasmile (checked in a live browser). But nasmiles has no
  published SAR value any more, so akthr would rest on an estimate. It is not
  added. Add it as `provisional` or `medium` once nasmiles has an anchor.
  Draft values: 0.0222¢ per point, i.e. 0.533¢ ÷ 24. Other references: the
  akthr T&C PDF dated 31 May 2026, and Accor ALL at 22,000 akthr = 1,000 ALL
  points (ALL is not in the dataset).
- **flynas-nasmiles**: back to `provisional`. The T&C now call the currency
  "Reward Miles", priced per flight from the base fare (section 9.6), with no
  SAR rate. To value it, price one live fare in both cash and miles. If there
  is still no anchor next cycle, exclude it and name it in the footer.
- **qnb-life-rewards high**: QNB publishes 2 pts = 1 Avios (enqmiles.html).
  The 1.85¢ high was kept; it equals Avios at ~3.7¢. At the QSuite off-peak
  4.5¢ used for Mashreq and ENBD, the high would be 2.25¢. Decide whether to
  raise it.
- **QIB Absher / Dukhan DAwards**: still no published ratio or cash rate. QIB's
  Avios ratio is only visible in the app. Dukhan appears in Qatar Airways
  points-exchange campaigns, which state no base ratio.

## Carried over from the workflow watch list

- **saudia-alfursan**: two scenario mileages don't match the published one-way
  chart (75k vs 44k Business; the domestic 9k is the Reward+ price). Fixing them
  needs re-sourced cash fares. A plain mileage swap breaks the range and flows
  through to Mokafaa, Albilad, SNB LAK and Amex KSA.
- **amex-mr-ksa**: drop to `medium` if no current official 2:1 page turns up.
- **amex-mr-uae**: confirm 2:1 on an Amex UAE page, not only Emirates' pages.
- **snb-lak**: alahli.com hit TLS errors again; re-read in a browser.
- **qatar-privilege-club**: the 42,500 QSuite anchor still rests on aggregators.
  ENBD Plus (new 0.63 high), Mashreq and QNB all derive their highs from it.
- **cbq-rewards**: low and high still modelled. **gulfair-falconflyer**: verify
  the USD 25 per 1,000 top-up price. **kuwait-oasis-club**: recheck cash fares.
- **riyadh-air-sfeer**: still no published redemption value; stays provisional.
- **App.jsx methodology copy**: still says "Emirates has announced Classic
  Reward price rises from May 2026". That change has happened, so update the
  wording.
