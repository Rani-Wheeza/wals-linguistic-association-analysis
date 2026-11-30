# Associations Between Word Order and Tone Across the World's Languages

Apriori association rule mining on the World Atlas of Language Structures (WALS), following CRISP-DM.
Data Analytics CA2 (DBMS71008), Munster Technological University. Author: Rani Wheeza.

## Research question

What associations exist between grammatical word-order patterns and tonal features across the world's
languages, and how do these associations vary across language families and geographical regions?

## Key findings

- Word order and tone are not independent in WALS (χ² = 38.41, permutation p = 0.0001), but the
  association is modest (Cramér's V = 0.23).
- **SVO → Complex tone** is the strongest rule (lift 1.82), but all 36 languages behind it are in Africa
  or Eurasia. The pattern is regional, consistent with Dryer (2009).
- **No dominant order → No tones** (lift 1.29) is weaker but spread across 32 families and all six macroareas.
- **SOV → No tones**, the most frequent combination, disappears in the genealogically balanced sample.

## Repository structure

| Folder | Contents |
|---|---|
| `notebooks/` | Main CRISP-DM notebook |
| `data/raw/` | Original WALS CSV files (unchanged) |
| `data/` | Data source, licence and data dictionary |
| `figures/` | Figures used in the paper |
| `paper/` | Conference-style paper (PDF) |

## How to run

1. Open `notebooks/T0XXXXXX_Wheeza_CA2_Notebook.ipynb` in Google Colab (use the badge at the top of the notebook).
2. Upload the four CSV files from `data/raw/` using the Files panel.
3. Select **Runtime → Run all**. The notebook runs in under a minute.

Requirements are listed in `requirements.txt` (pre-installed in Google Colab).

## Data

WALS Online (Dryer and Haspelmath, 2013), version v2020.6, CC BY 4.0. See `data/README.md`.