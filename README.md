# Airbnb Market Intelligence: Pricing, Location & Listing Analysis

Python + Power BI analysis of **48,870 New York City Airbnb listings (2019)**. The project looks at how nightly prices vary by borough, neighbourhood and room type, and where hosts may have pricing opportunities.

## Business question
Which locations and room types command premium prices, and where could hosts improve listing performance?

## Dashboard
**Overview page**
![Overview](dashboard_overview.png)

**Map page** (bubble size = number of listings, colour = borough)
![Map](dashboard_map.png)

## Data
- Source: Kaggle "New York City Airbnb Open Data" (`AB_NYC_2019.csv`), a 2019 snapshot of NYC listings.
- 48,895 raw rows, 16 columns. 48,870 rows after cleaning.

## Approach
1. **Cleaning:** removed duplicate listing IDs (0 found); converted price to numeric; removed prices of 0 (11 listings); removed invalid `minimum_nights` (below 1 or above 365); checked `availability_365` was 0-365; filled missing review metrics with 0 (no reviews).
2. **Outliers:** 626 listings (1.3%) were flagged using an IQR rule on log-price. Prices were capped at the 1st and 99th percentiles for averages, and medians are reported alongside.
3. **EDA:** price by room type, borough and neighbourhood (minimum 30 listings per neighbourhood); availability profile; Spearman correlation of price vs reviews.
4. **Visualisation:** five charts in Python, plus a two-page Power BI dashboard.
5. **Opportunity screen:** neighbourhoods priced below the city median with above-median review activity.

## Key findings
- **Typical price:** the median nightly price is **$106**. The mean is $152.76, pulled up by a few very expensive listings (maximum $10,000), so the median is the better measure.
- **Room types:** entire homes/apartments are **52.0%** of listings (median $160) and private rooms are **45.7%** (median $70). Shared rooms are only 2.4% (median $45). An entire home costs about 2.3 times a private room.
- **Boroughs:** Manhattan has the highest median price at **$150** and 44% of listings. Brooklyn follows at $90 (41%), then Queens and Staten Island at $75, and the Bronx at $65. Manhattan's median is about 2.3 times the Bronx's.
- **Premium neighbourhoods** (average price, capped at P99): Tribeca ($355), Flatiron District ($299), NoHo ($283), Midtown ($271) and SoHo ($263). All are in central Manhattan. The cheapest large neighbourhoods are Corona ($60), Borough Park ($63) and Woodhaven ($67).
- **Availability:** 35.9% of listings are open 0 days a year and only 2.6% are open all 365 days. Average availability is about 113 days.
- **Price vs reviews:** Spearman correlation is **-0.06**, a very weak link. Cheaper listings get slightly more reviews, but price alone does not predict popularity.

## Recommendations
1. **Price against the neighbourhood, not the city.** The borough and neighbourhood gap is large (Manhattan $150 vs Bronx $65), so a city-wide average is misleading for hosts.
2. **Test modest price increases in Queens.** East Elmhurst, Springfield Gardens, South Ozone Park, Queens Village and Jamaica are priced below the city median ($60-$80) but show above-median review activity.
3. **Investigate before acting on high availability.** Corona, Woodhaven and St. Albans combine high availability with low prices. This could mean weak demand or simply blocked calendars, so check booking data first.
4. **Position room types separately.** Entire homes and private rooms make up about 98% of the market and sit in very different price bands.

## Limitations
- **No bookings or occupancy data.** High availability does not mean low demand, and low availability does not mean high demand. Availability reflects host calendar settings.
- Prices are listed asking prices, not prices actually paid.
- The data is a single 2019 snapshot, so it shows no seasonality and prices will be lower than today's.
- Findings are descriptive, not causal.

## Files
| File | Description |
|---|---|
| `airbnb_eda.ipynb` | Full Python analysis notebook |
| `listings_cleaned.csv` | Cleaned dataset |
| `listings_powerbi.csv` | Cleaned dataset without free-text columns, for Power BI |
| `pbi_neighbourhood_summary.csv`, `pbi_room_type_summary.csv` | Aggregates used in the dashboard |
| `airbnb_dashboard.pbix` | Power BI dashboard |
| `viz1` to `viz5` (.png) | Python charts |
| `dashboard_overview.png`, `dashboard_map.png` | Dashboard screenshots |

## Run it
```
pip install pandas numpy matplotlib seaborn scipy
jupyter notebook airbnb_eda.ipynb
```
Place `AB_NYC_2019.csv` in the same folder as the notebook.

## Tools
Python (pandas, NumPy, seaborn, matplotlib, SciPy), Power BI Desktop, Google Colab.
