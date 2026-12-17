# Survey Data Quality Audit / Control de calidad de encuestas

**Live tool:** https://javierechube14.github.io/survey-data-quality-audit/

A bilingual (Spanish/English) browser tool for auditing the quality of survey responses before analysis. It runs **100% locally in the browser**: uploaded data never leaves the device, which makes it suitable for sensitive or client survey data.

## What it detects

- Exact and probable duplicate responses (keeping the first occurrence)
- Straight-lining in Likert batteries (longstring, intra-individual response variability, even-odd consistency)
- Speeders, against both an absolute threshold and the sample distribution (median, 25th percentile, MAD)
- Missingness per respondent and per question, and incomplete responses
- Attention-check failures (configurable)
- Numeric outliers (IQR and Mahalanobis distance, with explicit "not applicable" when assumptions fail)
- Weak open-text answers (empty, very short, repeated, keyboard-mashing patterns)

Each flag shows the observed value, the threshold and a plain-language explanation. A transparent 0–100 quality index supports a **Keep / Review / Suggested exclusion** recommendation; exclusion requires a serious combination of flags, never a single weak signal, and the final decision is always editable by the analyst.

## Reliability and reproducibility

- Cronbach's alpha before and after suggested exclusions, with 95% confidence interval (Bonett), N and k, zero-variance items and items suspected of being reverse-worded
- Exports: audit CSV, cleaned dataset CSV, executive report (ES/EN), reproducibility JSON (configuration only, no response data), and R and Python code that replicates the cleaning outside the tool
- Built-in simulated demo dataset (120 responses) with planted cases and a validation panel comparing detected vs planted counts

## Methodological notes

A quality flag is not proof of fraud or of a bot. Straight-lining can be genuine, speed depends on the questionnaire, and duplicates can come from shared households. Thresholds are adjustable and documented in the tool's Methodology tab, following good practice in careless-responding research (Krosnick, 1991; Meade & Craig, 2012; Curran, 2016) and AAPOR/ESOMAR guidance on documenting exclusions.

## Author

Javier Echube Bestue, Sociology undergraduate at the Universitat de València. Built as part of a mixed-methods research portfolio in preparation for a master's in Social Data Science.

## Citation

Echube Bestue, J. (2026). *Survey Data Quality Audit* (Version 1.0.0) [Web tool]. https://javierechube14.github.io/survey-data-quality-audit/

## Licence

MIT. See [LICENSE](LICENSE).
