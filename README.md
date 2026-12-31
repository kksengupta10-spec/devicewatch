# Device Watch

[Open the interactive dashboard](https://kksengupta10-spec.github.io/devicewatch/)

Explore a rolling year of medical device reports from [FDA MAUDE via openFDA](https://open.fda.gov/apis/device/event/). Choose a device and select a month to compare event types, search the ten most frequently reported device problems, or export the underlying aggregates as CSV.

## Device categories

- [Insulin pumps](https://kksengupta10-spec.github.io/devicewatch/?device=LZG)
- [Infusion pumps](https://kksengupta10-spec.github.io/devicewatch/?device=FRN)
- [Hospital ventilators](https://kksengupta10-spec.github.io/devicewatch/?device=CBK)
- [Knee implants](https://kksengupta10-spec.github.io/devicewatch/?device=JWH)
- [Hip implants](https://kksengupta10-spec.github.io/devicewatch/?device=LPH)

Each view covers one FDA product code. See the dashboard heading for the specific device design.

## Reading the chart

Reports are grouped by the month the FDA received them. Totals include reports with recorded event types matching the selected product code. One report can involve several devices, so totals can overlap. Problem labels may overlap. A missing label may be outside the top ten.

Reports can be delayed, duplicated or incomplete. They cannot establish causation, incidence or comparative device safety. This independent project is for research and is not affiliated with the FDA.

## Using the dashboard

Open index.html directly in a modern browser. Use Left and Right to move between months, or Home and End to jump to either end of the chart. Data are embedded in the page and require no API key or login.
