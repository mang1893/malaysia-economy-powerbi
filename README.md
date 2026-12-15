# Malaysia Economy and Banking Dashboard (Power BI)

An interactive 3-page Power BI dashboard that answers one question: **how do Malaysian interest rates, prices and the ringgit move together?**

It is built only from free public data and refreshes from live links. This is an independent learning project. It is not affiliated with, or endorsed by, Bank Negara Malaysia (BNM) or the Department of Statistics Malaysia (DOSM).

## Screenshots

| Overview | Bank rates | Prices and ringgit |
|---|---|---|
| ![Overview](screenshots/01_overview.png) | ![Bank rates](screenshots/02_bank_rates.png) | ![Prices and ringgit](screenshots/03_prices_ringgit.png) |

Full dashboard as a PDF: [MY_Economy_Dashboard.pdf](MY_Economy_Dashboard.pdf)

## Questions the dashboard answers

1. **Overview:** Does BNM's Overnight Policy Rate (OPR) follow inflation?
2. **Bank rates:** When the OPR changes, how fast do bank lending and deposit rates follow, and how wide is the bank margin?
3. **Prices and ringgit:** Which spending groups have the highest inflation right now, and is the ringgit stronger or weaker than a year ago?

## What I found (data to late 2026)

- Inflation was 1.9% year on year in Oct 2026, below the OPR of 2.75%. The OPR was cut by 25 basis points from 3.00% in Jul 2025 and has been held since.
- In 2020 inflation turned negative while BNM cut the OPR to 1.75%. In 2022 inflation spiked above 4% and the OPR followed it up with a delay.
- The bank margin (average lending rate minus 12-month fixed deposit rate) widened from about 2.14 percentage points in 2018 to a peak of about 2.86 in 2024, then eased to about 2.73 in 2026 (part year).
- Transport (4.2%) and Alcoholic Beverages and Tobacco (2.9%) have the highest inflation. Clothing and Footwear (0.3%) has the lowest.
- The ringgit is about 1.5% stronger against the US dollar than a year ago (USD/MYR 4.09).

## Data sources

All sources are open data under CC BY 4.0 unless noted.

| Data | Source | Used for |
|---|---|---|
| CPI inflation by spending group | DOSM, `https://storage.dosm.gov.my/cpi/cpi_2d_inflation.csv` | Inflation cards and charts |
| Spending group names | DOSM, `https://storage.dosm.gov.my/dictionaries/mcoicop.csv` | Group lookup table |
| Monthly exchange rates (MYR per USD and others) | data.gov.my, `https://storage.data.gov.my/finsector/exr/monthly.csv` | Ringgit charts |
| Bank interest rates | data.gov.my, `https://storage.data.gov.my/finsector/interest_rates.csv` | Lending, deposit and bank margin charts |
| OPR decisions | Typed by hand from the BNM OPR decisions page | OPR line and card |

The OPR has no download file, so I entered the decision dates and rates in a small table (Power Query "Enter Data"). Please check this table against the BNM page before relying on it.

## How it is built

- **Power Query:** loads the CSV links, filters rows and unpivots the exchange-rate file into one currency column. A conditional column gives readable names to the bank rate codes.
- **Data model:** star schema. A `Date` table (marked as a date table) links one-to-many to CPI, FX and Rates, and a `Group` table links to CPI. The OPR table is left unconnected on purpose and is looked up by a measure.
- **DAX measures** (in a `_Measures` table): `Inflation YoY %`, `OPR %`, `Real policy rate pp`, `Avg lending rate %`, `FD 12m rate %`, `Bank spread pp`, `USD/MYR latest`, `Ringgit vs a year ago` and a dynamic `Data as of` footnote.
- **Design:** synced year slicer on every page, one colour per concept (dark red = OPR, dark blue = banks and the ringgit, grey = everything else), one headline per chart, and a source line on every page.

Example measure, the OPR on the last decision date up to each month:

```dax
OPR % =
VAR MonthEnd = MAX ( 'Date'[Date] )
VAR LastDecision = CALCULATE ( MAX ( OPR[Decision date] ), OPR[Decision date] <= MonthEnd )
RETURN CALCULATE ( MAX ( OPR[OPR] ), OPR[Decision date] = LastDecision )
```

## Limits

- 2026 is a part year (CPI to Oct, exchange rates to Nov, bank rates to Jun).
- Bank lending and deposit rates are monthly averages from public data, not individual bank offers.
- Loan growth is not included because I did not find a refreshable file for it.
- The OPR table is manual and must be updated after each BNM Monetary Policy Committee decision.

## How to open and refresh

1. Download `Bank negara dashboard.pbix` to open the finished report in Power BI Desktop (Windows), or `Bank negara dashboard.pbit` to start from the template and load fresh data from the live links.
2. Choose **Home → Refresh** to pull the latest CSV data.
3. Add any new OPR decision to the OPR table in **Transform data**.

## Tools

Power BI Desktop, Power Query (M), DAX.
