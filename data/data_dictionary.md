# Data Dictionary

Variables used in the analysis.

## Linguistic features (from `values.csv` and `codes.csv`)

| Feature | Name | Type | Categories |
|---|---|---|---|
| 81A | Order of Subject, Object and Verb | Categorical | SOV, SVO, VSO, VOS, OVS, OSV, No dominant order |
| 13A | Tone | Categorical | No tones, Simple tone system, Complex tone system |
| 85A | Order of Adposition and Noun Phrase | Categorical | Postpositions, Prepositions, Inpositions, No dominant order, No adpositions |
| 87A | Order of Adjective and Noun | Categorical | Adjective-Noun, Noun-Adjective, No dominant order, Only internally-headed relative clauses |

## Language metadata (from `languages.csv`)

| Column | Meaning | Use in analysis |
|---|---|---|
| `ID` | WALS language code (joins to `Language_ID` in `values.csv`) | Join key |
| `Name` | Language name | Display |
| `Family` | Language family | Family comparisons |
| `Genus` | Lower-level genealogical group | Context |
| `Macroarea` | Africa, Eurasia, Papunesia, Australia, North America, South America | Regional comparisons |
| `Samples_200` | Whether the language is in the WALS 200-language sample | Robustness check (4.12.3) |
| `Country_ID` | Country code(s) | Not used in modelling |

## Derived variables

| Variable | Definition |
|---|---|
| Transaction items (e.g. `Word_Order_SVO`) | One-hot encoded True/False column per feature value; one row per language |
| `primary_analysis` | 373 languages with both 81A and 13A recorded |
| `broader_analysis` | 305 languages with all four features recorded |