# Where can I afford to live in Dublin?

This project uses official Irish rent data to show which Dublin areas fit a person's budget.

## What it does

- Cleans 674,352 rows of official rent data with Python
- Answers questions with SQL (SQLite)
- Shows the cheapest areas and rent trends in a Power BI dashboard
- Estimates 2026 rent and tests the method on past data
- Lets people search by budget, home size and number of people sharing on a website

## Main findings

- The average Dublin two-bed home cost €2,249 a month in the second half of 2025. In early 2011 it cost €1,007.
- Balbriggan had the cheapest two-bed average (€1,695) among areas with enough data.
- Comparing all home sizes together can mislead. Rathmines looks third cheapest when sizes are mixed, but is 32nd of 82 locations for two-beds.

## Prediction test

Each method predicted the next half-year using only earlier data, from 2016 to 2025 (Dublin two-bed homes).

| Method | Average error per month |
| --- | --- |
| Average change over two years | €17 |
| Straight line | €29 |
| No change (baseline) | €47 |

## Files

| File | What it is |
| --- | --- |
| `Dublin_Rent_Week_1.ipynb` | Download, cleaning, SQL and first chart |
| `Dublin_Rent_Prediction.ipynb` | Prediction and testing |
| `index.html` | The website |
| `clean_rent.csv` | Cleaned data |

## How to run it

1. **Website:** download `index.html` and open it in a browser.
2. **Notebooks:** open them in Google Colab and choose Runtime > Run all. Upload `clean_rent.csv` if the prediction notebook asks for it.

## Limits

- Rents are averages for whole homes, not single rooms.
- Areas with too few tenancies are missing.
- Travel time is not included yet.

## Credits

Built by Vignesh Mahesh with help from an AI assistant, which wrote much of the code and the website.

Data: RTB Average Monthly Rent Report, Central Statistics Office, table RIH02, CC BY 4.0. The data was cleaned and filtered for this project.
