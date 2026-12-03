# Wind on Sal and ENSO

[Deutsch](README_DE.md)

Matthias Baier · Amílcar Cabral Airport (GVAC), Cabo Verde

This project examines how wind speed and direction at Sal Airport differ
between El Niño and neutral conditions. It uses archived airport weather
reports and the NOAA Relative Oceanic Niño Index (RONI). Supplementary
analyses include La Niña, complete-winter permutation tests and a
regression on continuous RONI.

## Study and data

- [Study in English](https://sal.mbaier.com/enso/en.html)
- [Studie auf Deutsch](https://sal.mbaier.com/enso/de.html)
- [Study downloads and data dictionary](https://sal.mbaier.com/enso/)
- [Wind statistics for sailors, kitesurfers and windsurfers](https://sal.mbaier.com/enso/harrys-point-wind.html)

## Reproduction

- [Public reproduction package, November 2026, version 1](https://sal.mbaier.com/enso/downloads/gvac_enso_reproduction_2026-11_public_v1.tar.gz)
- [DJF supplementary analyses, reproduction v2 · 3 December 2026](https://sal.mbaier.com/enso/downloads/gvac-djf-reproduction-v2.tar.gz)
- [SHA-256 checksum for v2](https://sal.mbaier.com/enso/downloads/gvac-djf-reproduction-v2.tar.gz.sha256)
- [Earlier DJF release v1](https://github.com/Windsack/enso-salwind/releases/tag/djf-reproduction-v1)

The public package reproduces the calendar-month and three-month
comparisons and Figures 1 and S1 from the supplied monthly data.

The self-contained DJF supplement v2 includes the monthly input, three
scripts, bilingual instructions, reference outputs and file checksums.
It reproduces the three-phase analysis, pooled-reference comparison,
earlier winter and regression calculations, and omission of entire
episode or winter blocks.

The earlier permutation calculation does not preserve shared ENSO
episodes. The conventional OLS interval also does not account for episode
dependence. These calculations are retained for transparency and do not
provide inference accounting for episode dependence. The block-omission
range is a descriptive sensitivity measure, not an uncertainty interval.

The study's English and German web versions were updated accordingly.
Earlier releases and the published winter 2026/27 plan remain unchanged.

### Exploratory DJF extension · 3 December 2026

The study now includes exploratory winter comparisons of all three ENSO
phases, absolute and relative daily wind range, and a 2010–2020 temporal
sensitivity check.

- [Self-contained reproduction package](https://sal.mbaier.com/enso/downloads/gvac-djf-extension-v1.tar.gz)
- [SHA-256 checksum](https://sal.mbaier.com/enso/downloads/gvac-djf-extension-v1.tar.gz.sha256)

The package contains selected hourly inputs, the ENSO monthly file,
analysis scripts, bilingual instructions and reference results.
`python3 RUN_REPRODUCTION.py` reruns all three analyses and verifies
twelve numerical CSV outputs byte for byte.

Absolute daily wind range was similar in the strict El Niño and pooled
non-El Niño samples; relative range was higher during El Niño.
Relative range includes daily mean wind speed in its denominator.
Temporal composition differs between phase groups, and gust-report
comparisons were sensitive to the period selected. All extensions
remain exploratory.

## Winter 2026/27

The analysis plan specifies how December 2026 through February 2027 will
be compared with the historical neutral reference. The accompanying note
explains how to interpret the result for a single winter.

The analysis plan and interpretation note were published in German on 17 November 2026 in release winter-plan-2026-27-v1. English translations were added on 18 November 2026.

| Document | English translation | German original |
|---|---|---|
| Analysis plan | [English](gvac_analysis_plan_winter_2026-27_EN.md) | [Deutsch](gvac_auswertungsplan_winter_2026-27.md) |
| Interpretation note | [English](winter_2026-27_interpretation_EN.md) | [Deutsch](winter_2026-27_einordnung.md) |

[SHA-256 checksums of the German originals](SHA256SUMS)

## Author and AI assistance

Matthias Baier is responsible for the analyses, interpretation and
published study. The study discloses the roles of ChatGPT and Claude
in its preparation and review.
