# Natural Language Processing Internship - Elevvo Pathways

This project is a part of my **Natural Language Processing Internship** at **Elevvo Pathways**, Egypt.

## Internship Details

- **Company:** Elevvo Pathways, Egypt
- **Internship Period:** July - August 2025

## Named Entity Recognition (NER) from News Articles

### Objective
- Identify named entities (people, locations, organizations, misc) from news articles using the CoNLL-2003 dataset.
- Implement both rule-based and model-based NER.
- Highlight and categorize extracted entities; analyze with pandas.
- Bonus (attempted): displaCy visualization and comparison of two spaCy models.

- Dataset Source - [Kaggle](https://www.kaggle.com/datasets/alaakhaled/conll003-englishversion)

## Methodology / Approach
- Data
  - Parsed CoNLL-2003 formatted files in `datasets/` (`train.txt`, `valid.txt`, `test.txt`).
  - Utilities to convert IOB tags into entity spans per sentence.
- Exploratory Analysis
  - Dataset statistics: sentence counts, token counts, average sentence length.
  - Entity distribution by label and frequency plots (matplotlib/seaborn).
- Rule-based NER
  - Regex patterns for people, organizations, locations, plus small whitelist lookups.
  - Heuristics for capitalized tokens as fallback (labeled as MISC).
- Model-based NER (statistical)
  - Scikit-learn Logistic Regression on token-level features (word shape, affixes, capitalization, POS, simple context windows).
  - Evaluation with `classification_report` on a validation slice; additional entity-level comparison utilities.
- Visualization
  - Color-coded inline highlighting in console output for entities in sample sentences.
  - Frequency bar charts for top entities by type.
- Comparison
  - Quantitative comparison between rule-based and statistical approaches (precision/recall/F1 and plots).

### spaCy-related Notes (Issues and Adaptation)
- Issue
  - Installing spaCy in the current environment conflicted with NumPy binary compatibility. This caused import/runtime errors when attempting to load spaCy models.
- What was done instead
  - For the bonus visualization, I used color-coded text highlighting instead of `displacy`.
  - For model comparison, I compared rule-based vs. the statistical model instead of two spaCy pipelines.

## Key Results / Observations
- Data scale (as parsed in notebook)
  - Training sentences: 14,041; Validation: 3,250; Test: 3,453
  - Total entities across all splits: ≈35k; label mix roughly LOC ≈ 30%, PER ≈ 29%, ORG ≈ 27%, MISC ≈ 14%
- Rule-based vs Statistical
  - Rule-based (entity-level, small test slice): lower precision with moderate recall (example: P≈0.21, R≈0.50, F1≈0.30), reflecting simple patterns and ambiguity.
  - Statistical (token-level report on a subset): strong overall token accuracy and weighted F1 (report in notebook shows high 0.9x on O with useful performance on entity tags). Entity-level illustrative comparison shows notably better F1 than rule-based.
- Qualitative
  - Rule-based patterns are brittle for multi-word entities and domain variety.
  - Statistical model benefits from contextual and shape features but still lags behind modern sequence models.
  - Frequency analysis highlights common news entities (e.g., countries, orgs).

## How to Run
1. Open `ner_analysis.ipynb` in Jupyter.
2. Ensure packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`.
3. Run cells top-to-bottom. The spaCy-related section can be skipped safely.
4. Optional: After resolving spaCy/NumPy compatibility, run spaCy cells to enable displaCy and model comparisons.

## Files
- `ner_analysis.ipynb`: Full analysis notebook (data loading, EDA, rule-based NER, statistical NER, visualization, evaluation, conclusions).
- `datasets/`: CoNLL-2003 files (`train.txt`, `valid.txt`, `test.txt`).

## Tools & Libraries Used
- Python, pandas, numpy, matplotlib, seaborn, scikit-learn
- spaCy (planned; currently disabled due to environment conflicts)