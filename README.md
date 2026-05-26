# kaz_cat_dataset

`df20` from `classification.ipynb`.

This repository contains the cleaned dataset stage before reducing the problem to 14 categories.

## Files

- `data/df20.csv` — cleaned dataset
- `data/df20_metadata.json` — counts and category distribution
- `classification.ipynb` — source notebook

## df20 summary

- rows: 81,005
- categories: 20
- columns: `abstract`, `category`, `length`

## Processing

The dataset was produced from `news_kk_filtered_removed.json` using the same notebook steps:

1. keep the selected 20 categories
2. keep `abstract` and `category`
3. drop nulls
4. drop duplicate `abstract`
5. trim whitespace
6. clean special characters
7. keep texts longer than 30 characters
8. keep rows with at least 5 words
