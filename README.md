---
license: cc-by-4.0
language:
  - en
pretty_name: Personalized Book Shipping Data (price and time by country)
size_categories:
  - n<1K
tags:
  - shipping
  - delivery
  - e-commerce
  - tabular
  - print-on-demand
  - books
  - personalized-books
  - cost-of-shipping
configs:
  - config_name: default
    data_files:
      - split: train
        path: data/shipping.csv
---

# Personalized Book Shipping Data

How much and how long it takes to ship a printed personalized children's book from [SkazkaAI](https://skazka.ai) to **174 countries**. Prices in US dollars, time in business days, one row per country, data date **2026-12-16**.

The book is a hardcover, 48 pages, 8.5×8.5 in (21.6×21.6 cm), one copy. Each country has the **cheapest** and the **fastest** shipping method with its starting price and time range.

## Files

| Path | Content |
|---|---|
| `data/shipping.csv` | the table, one row per country |
| `data/shipping.json` | the same data with dataset metadata |
| [`COUNTRIES.md`](COUNTRIES.md) | the same data as one readable table |
| `LICENSE` | CC BY 4.0 |

## Columns

| Column | Meaning |
|---|---|
| `iso` | country, ISO 3166-1 alpha-2 |
| `country` | name in English |
| `cheapest_method` | cheapest method: `Standard mail`, `Expedited` or `Express` |
| `cheapest_usd` | starting price of the cheapest method, USD, shipping only |
| `cheapest_days_min`, `cheapest_days_max` | time range, business days, **printing and delivery together**, from the moment the book is sent to print |
| `fastest_method`, `fastest_usd`, `fastest_days_min`, `fastest_days_max` | the same for the fastest method (identical to the cheapest one in 7 countries where a single method is quoted: BH, IQ, JO, KW, LB, QA Express; YT Standard mail) |
| `customs_fee_possible` | `true` if our site warns that a customs or import fee on arrival is possible (the recipient pays it); `false` if the book is printed in the same region and the site shows no warning |
| `data_date` | date the quotes were collected |
| `source` | where the number comes from |
| `site_page` | page on skazka.ai for this country, or the anchor in the all-countries table |

## Method

- Quotes were collected on **2026-12-16** for every country selectable at checkout of the international store (179), asking the print partner's shipping-quote service for the options for one hardcover copy (48 pages, 8.5×8.5 in), in USD, without tax. 174 countries returned a usable answer and are in this dataset.
- For each country we keep the cheapest and the fastest option returned. Prices are the starting price of the method ("from").
- The same figures are shown on our delivery page https://skazka.ai/us/delivery, which is the reference for the live numbers.
- Softcover: the same book is also sold in softcover. We compared softcover quotes in four countries: in Japan, Brazil and South Africa price and time matched; in the United States the price matched, and softcover can arrive up to three business days sooner (standard mail 11–17 business days against 14–17, express 5–11 against 8–11). This dataset lists hardcover only.

## Limitations

- These are **estimates**, not a promise. The exact price and time are calculated from the delivery address at checkout and shown before payment.
- The time is the print partner's estimate in business days; during the holiday season (November 1 to January 10) printing may take longer than usual. Per our site, printing takes 7–10 business days in that season and delivery 5–7 business days.
- Taxes are not included. No tax is added at checkout; customs or import fees charged by the destination country, where possible, are paid by the recipient and are not predictable.
- Quotes change with carrier rates. Data older than about three weeks should be treated as outdated; check https://skazka.ai/us/delivery.
- **Not in the dataset (5 of the 179 countries):** Tajikistan, Turkmenistan, Ukraine and Yemen (the print partner does not deliver printed books there) and Kosovo (the quote service returned no price on 2026-12-05 and 2026-12-16; the price is shown only at checkout). Russia and Belarus are not served by the international store; the Russian store is separate.
- One product, one copy. Multiple copies, other formats and other book sizes are not covered.

## Example

```
iso,country,cheapest_method,cheapest_usd,cheapest_days_min,cheapest_days_max,fastest_method,fastest_usd,fastest_days_min,fastest_days_max,customs_fee_possible,...
US,United States,Standard mail,5.69,14,17,Express,35.74,8,11,false,...
```

```python
import pandas as pd
df = pd.read_csv("data/shipping.csv")
print(df.sort_values("cheapest_usd").head())
```

## Citation

SkazkaAI. *Personalized Book Shipping Data: price and time by country*. Data date 2026-12-16. https://skazka.ai/us/delivery

## License

[CC BY 4.0](LICENSE). Attribution: "SkazkaAI, https://skazka.ai". Questions: support@skazka.ai.

## Next update

The dataset is refreshed when the quotes are re-collected; the `data_date` column always shows the age of each row.
