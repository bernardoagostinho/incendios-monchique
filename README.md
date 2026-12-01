# Wildfire exposure in Monchique (Portugal)

> Work in progress. This README is a draft: fill in each section as you finish the steps in GUIA.md.

![Final map](outputs/map_final.png)

**Question:** Which parishes and census blocks in Monchique have the most people and buildings close to forest and shrubland, in areas that burned more than once?

**Answer:** _(one sentence with the key number, written at the end)_

## Data

| Dataset | Source | Year |
| --- | --- | --- |
| Administrative boundaries (CAOP) | DGT | _(year used)_ |
| Burned areas | ICNF | _(years used)_ |
| Census blocks, population and buildings (BGRI 2021) | INE | 2021 |
| Land use and land cover (COS2023) | DGT / SNIG | 2023 |

## Method

1. _(step 1)_
2. _(step 2)_
3. _(step 3)_

## Results

_(map, table and 2–3 sentences of interpretation)_

## Limitations

_(what this analysis does not say)_

## How to run

```bash
conda env create -f environment.yml
conda activate incendios-monchique
jupyter lab
```

Download the data listed above into `data/raw/` (see GUIA.md, "Dados"), then run the notebooks in `notebooks/` in order.

## Tools

Python (GeoPandas, Matplotlib, Folium), QGIS
