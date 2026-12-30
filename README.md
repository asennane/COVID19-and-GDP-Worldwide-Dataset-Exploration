# COVID-19 in 2020: cases, deaths and economic growth

How unevenly did COVID-19 hit countries in 2020 once population is taken into account, and did the countries with the most deaths also see the largest economic slowdown?

Imad Asennane and TAGA. University project, December 2025, corrected in December 2026.

## Results (164 countries)

- Half of the countries stayed below 85 deaths per million inhabitants; 14 exceeded 1,000. Peru (2,834), San Marino (1,697) and Belgium (1,692) have the highest values.
- Only 5 of the 15 countries with the most cases are also among the 15 with the most deaths per inhabitant.
- Growth was lower in 2020 than in 2019 in 157 of 164 countries, by 6.7 percentage points in the median country.
- The link between deaths per million and the slowdown is weak (Spearman −0.24). It is an association, not a cause.

**Limits.** Confirmed cases depend on testing, and deaths on how each country counted them. Some countries are missing, including Turkey and Czechia.

## Correction

The first version of this notebook added up daily running totals, which gave 1.73 billion US cases in 2020 instead of 20,219,878. All totals, rates, charts and conclusions were recomputed. The notebook opens with the full list of corrections.

## Files

| File | Content |
|---|---|
| `COVID-19 Worldwide Dataset Exploration(2020) ….ipynb` | The analysis |
| `covid19_*_global.csv` | Johns Hopkins CSSE time series |
| `country_indicators.csv` | World Bank population and change in GDP growth |
| `world_lat_long.csv` | Country coordinates |
| `covid_2020_by_country.csv` | Result table, one row per country |

## Run it

```
pip install pandas numpy matplotlib seaborn scipy folium jupyter
```

Then open the notebook from this folder.
