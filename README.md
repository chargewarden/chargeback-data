# Chargeback data

[ChargeWarden](https://chargewarden.com) is chargeback prevention and dispute software for online stores, in early access. It is a web app at chargewarden.com, not a plugin you install.

This repository holds our open datasets on US card disputes. Each file or its study page names the sources. Free to reuse under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| File | What it holds | Rows | Read on | Study |
|---|---|---|---|---|
| `data/dispute-fees.csv` | Dispute fees at US payment providers on standard pricing: amount, whether it comes back on a win, response window, recent and scheduled changes | 17 | 2026-11-28, Stripe rows 2026-12-15 | [State of US dispute fees, 2026](https://chargewarden.com/research/dispute-fees-2026) |
| `data/reason-codes.csv` | Visa, Mastercard, American Express and Discover dispute reason codes with family, status, time limit and source | 104 | 2026-11-28 | [Reason code crosswalk](https://chargewarden.com/tools/reason-code-crosswalk) |
| `data/card-dispute-complaints-2026.csv` | CFPB consumer complaints about disputed card purchases, 2017 to Nov 27, 2026: by year, month, sub-issue, company response, state and issuer | 204 | 2026-11-27 | [Card dispute complaints, 2026](https://chargewarden.com/research/card-dispute-complaints-2026) |
| `data/visa-threshold-accuracy-2026.csv` | Aggregate counts of the Visa dispute threshold stated by top-ranking chargeback guides, and how many are out of date | 43 | 2026-11-28 | [Visa threshold accuracy, 2026](https://chargewarden.com/research/visa-threshold-accuracy-2026) |
| `data/online-store-policies-2026.csv` | What 924 English-language online stores leave out of their public pages: refund timing, cancelling, mailing address, delivery time, return deadline, policy link and contact details, with margins of error | 7 | 2026-12-16 | [Online store policy statistics, 2026](https://chargewarden.com/research/online-store-policies-2026) |

Each CSV has a JSON twin with the same data.

## Notes

- **Dispute fees** are standard US pricing from each provider's own published terms. Negotiated or custom pricing can differ. Check `source_url` before relying on a figure.
- **Complaints** come from the CFPB Consumer Complaint Database. The CFPB does not verify every complaint's facts, and complaint counts are not a measure of how often disputes happen. See the study page for the full caveats.
- **Visa threshold accuracy** is aggregate only. Individual pages are not named.
- **Online store policies** is aggregate only. Individual stores are not named. The JSON file adds the sample, limits and sources.

## How to cite

> ChargeWarden, "[study name]", chargewarden.com, read [date]. CC BY 4.0.

Please link to the study page. Corrections are welcome as issues, or by email to support@chargewarden.com.

## Updates

The same files are served live at `https://chargewarden.com/data/<file>`. This repository is updated when the studies are.
