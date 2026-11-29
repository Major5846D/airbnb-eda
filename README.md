# Bangkok Airbnb Market Analysis
🔗 [Open in Google Colab](https://colab.research.google.com/drive/1XrQXZ17gkP0paXdjSU6mUgvfhU0pBMaI?usp=sharing)

Exploratory data analysis of Bangkok's Airbnb market, investigating what actually drives listing prices — using real, messy data pulled directly from Inside Airbnb (not a pre-cleaned Kaggle dataset).

**Key finding:** Room type (specifically Shared vs. non-shared spaces) is a stronger price signal than location, property size, or review history. Superhost status offers a modest ~10% price premium. Guest review activity follows a strong seasonal pattern matching Thailand's tourism calendar.

## Problem

Hosts pricing a new Airbnb listing in Bangkok have no clear guidance on what actually drives price in this market — is it location? Size? Reputation? This project investigates real listing data to answer that question with evidence, not assumption.

**Current baseline:** Without any analysis, a host might simply charge the median price for similar listings nearby. Across 157 neighbourhood + room-type combinations, that median is ฿1,259/night — but with huge variation (฿299 to ฿11,412, a 38x range), showing a naive guess is often very wrong.

## Data

Source: [Inside Airbnb](https://insideairbnb.com/) — Bangkok detailed listings snapshot (June 2026), ~31,000 listings, 90 columns, plus 693K individual reviews (2012–present).

This is real, unprocessed data — not a cleaned-up Kaggle version — so genuine data quality issues had to be handled:
- 14 columns were entirely empty (not collected for this city) — dropped
- Several columns had small scraping gaps on otherwise legitimate, active listings — imputed using median (data was heavily right-skewed, so mean was unreliable)
- 2,082 rows (6.7%) were missing price entirely — investigated and found to correlate with a likely scraping/API failure, not inactive listings — dropped since price is the core variable
- 7 listings were priced above ฿900,000/night — investigated and found to be intentionally "unbookable" placeholder listings (used by property managers for internal calendar management, not real bookings) — removed as non-market data

## Approach

Followed a hypothesis-driven process rather than plotting randomly:

1. **Established a baseline** — median price by neighbourhood + room type
2. **Tested 5 hypotheses** about what drives price, each with evidence:

| Hypothesis | Result |
|---|---|
| Listing size (bedrooms/bathrooms) drives price | ❌ Rejected — correlation ~0.08 (negligible) |
| Room type matters more than location | ✅ Supported — room type price spread (std 674) exceeds neighbourhood spread (std 414) |
| Having reviews affects price | ❌ Rejected — median prices nearly identical (฿1580 vs ฿1601) |
| Superhost status affects price | ✅ Supported — ~10% price premium (฿1686 vs ฿1532) |
| Multi-listing/professional hosts price differently | ❌ Rejected — nearly identical medians |

3. **Analyzed seasonality** using 693K individual reviews — found a clear tourism-driven pattern (see below)

## Results

**Room type is the clearest price driver.** A boxplot comparison (log scale, to handle outliers) shows Shared rooms are a distinctly cheaper category (~฿400-500 median) while Entire home/apt, Hotel room, and Private room overlap heavily (~฿1500-2000 median) — location, even among Bangkok's 10 priciest neighbourhoods, shows far more overlap than expected.

**Seasonality is strong and real.** Review volume (a proxy for guest activity) peaks in January (79K reviews) and bottoms out in September (43K) — matching Thailand's known cool/dry season (Nov-Mar) vs. rainy season (Jun-Sep) tourism pattern almost exactly.

## How to Run

1. Clone this repo
2. Open `bangkok_airbnb_eda.ipynb` in Google Colab or Jupyter
3. Download the Bangkok dataset from [Inside Airbnb's data page](https://insideairbnb.com/get-the-data/) (`listings.csv.gz`, `reviews.csv.gz`)
4. Update the file paths in the first cell to point to your downloaded files
5. Run all cells

## Future Work

- Build a price prediction model using the cleaned dataset (room_type and superhost status as leading features) — potential Sem 4 project
- Geographic visualization using neighbourhood boundary data
- Deeper text analysis of listing descriptions (NLP)

## Tools Used
Python, Pandas, Matplotlib, Google Colab
