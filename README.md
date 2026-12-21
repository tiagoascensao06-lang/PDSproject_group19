# PDSproject_group19

Group project for Programming for Data Science (NOVA IMS, 2026/27).

What makes a music artist successful on streaming platforms?

We use a dataset of the 500 most streamed artists of all time and enrich it with each artist's birthplace or origin, scraped from Wikipedia, to build two interactive world maps.

## Group 19

| Name | Student number |
|---|---|
| Iris Tadeia | 20251400 |
| Miguel Santos | 20251371 |
| Tiago Ascensão | 20251411 |
| Vanessa Devji | 20251547 |

## What the notebook does

The notebook `Group19_PDS_2627.ipynb` has three parts.

**1. Data wrangling and analysis (Sections 1 to 5)**
- Cleaning: 10 duplicated rows and one empty row removed, 25 artists with missing streams rebuilt from `Total = Solo + Collaborative` and `Total = Lead + Feature`, missing Sex of 22 groups set to "Group (n/a)", one genre typo and one country fixed.
- Answers to Q2 to Q4: unique artists, most common genre, country and languages, update dates, career length vs. streams, and the artists that depend most on collaborations.
- Three extra insights: genre totals vs. the typical artist per genre, share of collaborative streams per genre, and solo vs. group and women vs. men among solo artists.

**2. Web scraping and maps (Sections 6 to 9)**
- The scraper starts at the English Wikipedia Main Page, finds each artist's page, reads the Born or Origin field of the infobox and takes the coordinates from the place's page.
- The notebook keeps every version of the scraper: the first version (Section 6), the problems we found in its results (Section 7), the improvements (Section 8) and the final checks (Section 9).
- The final version also searches place names written as plain text and uses the Portuguese and Spanish Wikipedias when the English page has no usable place.
- Results are checked in two ways: whether each point falls inside the artist's country (Natural Earth shapefile, with Puerto Rico added and a 0.5 degree buffer), and whether the artist's name appears on the page found.
- Coordinates: 463 artists with the first version and 493 with the final version (out of 500).
- Map 1 shows one marker per artist, sized by total streams. The hover shows the name, birthplace or origin, total streams and % solo / % collaborative streams. Map 2 is a density map of streams by birthplace or origin.

**3. Data Science in Action (Section 10)**
- Radar chart comparing Taylor Swift and Kanye West, and the 5 artists with the closest streaming profile to each one (Euclidean distance on scaled variables).
- Most streamed genres in Portugal, using the Spotify Weekly Top 200 for Portugal (week of 10 December 2026).
- Streams per inhabitant by country, using World Bank population data for 2025.

## Files

```
Group19_PDS_2627.ipynb               notebook
wikipedia_locations.csv              first version of the scraper (Step 6.6.3)
wikipedia_audit_first.csv            audit of the first pages (Step 7.3.2)
wikipedia_scraping_results.csv       final version of the scraper (Step 8.5.3)
wikipedia_audit.csv                  audit of the final pages (Step 9.1)
dataset/
    artist_streams.csv               original dataset
    naturalearth_lowres.*            world countries shapefile (5 files)
    puerto-rico-boundary.geojson     Puerto Rico boundary
    regional-pt-weekly-2026-12-10.csv  Spotify Weekly Top 200, Portugal
    world_bank_population.csv        World Bank population, total
```

The notebook reads the four `wikipedia_*.csv` files from the same folder as the notebook, so keep them there.

## How to run

1. Install the packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `requests`, `beautifulsoup4`, `geopandas` and `shapely`. The notebook prints the versions we used (Python 3.13.15, pandas 3.0.5, NumPy 2.5.2, matplotlib 3.11.2, seaborn 0.13.2, requests 2.34.2, beautifulsoup4 4.15.0, geopandas 1.2.1, shapely 2.2.0 and plotly 7.1.0).
2. Open the notebook and run all cells.

The scraping takes almost an hour, so cell **Step "Running the scraping again or loading the saved results"** has two switches:

```python
RUN_FIRST_VERSION = False   # True: run the first version again (about 20 min)
RUN_SCRAPING = False        # True: run the audits and the final version again (about 35 min)
```

With both set to `False` the notebook loads the saved CSV files and runs in a few minutes. Setting one to `True` overwrites its CSV files, and the results can change because Wikipedia pages change. The test cells (Taylor Swift, Drake, Lisbon, etc.) always access Wikipedia, so the notebook needs an internet connection.

## Limitations

- The dataset only has the top 500 artists, so the conclusions are about artists who are already at the top.
- Ten artists were last updated in July 2025, so their totals are lower than they would be today.
- Some points are approximate: La Arrolladora is placed in the state of Sinaloa, and the Bee Gees in Brisbane, where they formed.
- A few artists have no coordinates because they have no birthplace (audio dramas, a studio, a video game) or because no correct page was found.
- The checks do not catch every wrong page: two wrong pages of the first version (Dave and Kumaar) were only found by comparing it with the final version.

## Sources

All external sources (Wikipedia and Wikimedia policies, documentation of the libraries, Natural Earth, Spotify Charts and the World Bank) are listed in the References section at the end of the notebook.
