# Wind auf Sal und ENSO

[English](README.md)

Matthias Baier · Flughafen Amílcar Cabral (GVAC), Cabo Verde

Das Projekt untersucht Unterschiede in Windgeschwindigkeit und Windrichtung am
Flughafen Sal zwischen El Niño und neutralen Bedingungen. Grundlage sind
archivierte Flugplatzwettermeldungen und der Relative Oceanic Niño Index
(RONI) der NOAA. Ergänzende Auswertungen umfassen La Niña,
Permutationstests mit vollständigen Wintern und eine Regression auf den
kontinuierlichen RONI.

## Archivierte Studie · DOI

**Fassung: 3. Dezember 2026 · Preprint · Noch nicht wissenschaftlich begutachtet.**

- [Zenodo-Eintrag und alle neun archivierten Dateien](https://doi.org/10.5281/zenodo.24794957)
- [Deutsche Fassung (PDF)](https://zenodo.org/records/24794957/files/sal_enso_de_2026-12-03.pdf?download=1)
- [Englische Fassung (PDF)](https://zenodo.org/records/24794957/files/sal_enso_en_2026-12-03.pdf?download=1)
- [ORCID des Autors: 0009-0001-4354-8768](https://orcid.org/0009-0001-4354-8768)

Der Eintrag enthält beide Manuskripte, drei unveränderte Reproduktionsarchive,
Lizenzhinweise und eine SHA-256-Prüfsummenliste. Das Stationsarchiv endet
am 15. November 2026; Beobachtungen aus Winter 2026/27 sind nicht enthalten.
Der gesondert veröffentlichte Winter-Auswertungsplan bleibt unverändert.

**Zitierweise:** Baier, M. (2026). *Wind Speed and Direction on Sal during
El Niño* (Version 2026-12-03). Preprint. Zenodo.
https://doi.org/10.5281/zenodo.24794957

Studientext und eigene Abbildungen: **CC BY 4.0**.
Eigener Analyse- und Reproduktionscode: **MIT-Lizenz**.
Für Fremdmaterial gelten dessen jeweilige Bedingungen.
Siehe die [Lizenzabgrenzung](https://zenodo.org/records/24794957/files/LICENSING.md?download=1).

## Studie und Daten

- [Studie auf Deutsch](https://sal.mbaier.com/enso/de.html)
- [Study in English](https://sal.mbaier.com/enso/en.html)
- [Downloads und Datenwörterbuch](https://sal.mbaier.com/enso/)
- [Windstatistik für Segler, Kitesurfer und Windsurfer auf Englisch](https://sal.mbaier.com/enso/harrys-point-wind.html)

## Reproduktion

- [Öffentliches Reproduktionspaket, November 2026, Version 1](https://sal.mbaier.com/enso/downloads/gvac_enso_reproduction_2026-11_public_v1.tar.gz)
- [DJF-Reproduktionsnachtrag v2 · 3. Dezember 2026](https://sal.mbaier.com/enso/downloads/gvac-djf-reproduction-v2.tar.gz)
- [SHA-256-Prüfsumme für v2](https://sal.mbaier.com/enso/downloads/gvac-djf-reproduction-v2.tar.gz.sha256)
- [Früheres DJF-Release v1](https://github.com/Windsack/enso-salwind/releases/tag/djf-reproduction-v1)

Das öffentliche Paket reproduziert die Kalendermonats- und
Dreimonatsvergleiche sowie Abbildungen 1 und S1 aus den enthaltenen
Monatsdaten.

Der eigenständig ausführbare DJF-Nachtrag v2 enthält die Monatsdatei,
drei Skripte, eine zweisprachige Anleitung, Referenzausgaben und
Dateiprüfsummen. Er reproduziert die Drei-Phasen-Auswertung, den Vergleich
mit gepoolter Referenz, die bisherigen Winter- und Regressionsrechnungen
sowie die Auslassung ganzer Episoden- oder Winterblöcke.

Die bisherige Permutationsrechnung erhält gemeinsame ENSO-Episoden
nicht. Auch das konventionelle OLS-Intervall berücksichtigt
Episodenabhängigkeit nicht. Diese Rechnungen bleiben zur Nachvollziehbarkeit
enthalten und sind keine episodenbereinigte statistische Absicherung.
Die Blockauslassungsspanne ist eine deskriptive Empfindlichkeitskennzahl,
kein Unsicherheitsintervall.

Die deutsche und englische Webfassung der Studie wurden entsprechend
überarbeitet. Frühere Releases und der veröffentlichte Winterplan
2026/27 bleiben unverändert.

### Explorative DJF-Erweiterung · 3. Dezember 2026

Die Studie enthält nun explorative Wintervergleiche aller drei
ENSO-Phasen, die absolute und relative tägliche Windspanne sowie
eine Zeitprüfung für 2010–2020.

- [Eigenständig ausführbares Reproduktionspaket](https://sal.mbaier.com/enso/downloads/gvac-djf-extension-v1.tar.gz)
- [SHA-256-Prüfsumme](https://sal.mbaier.com/enso/downloads/gvac-djf-extension-v1.tar.gz.sha256)

Das Paket enthält ausgewählte Stundenmeldungen, die ENSO-Monatsdatei,
Analyseskripte, eine zweisprachige Anleitung und Referenzergebnisse.
`python3 RUN_REPRODUCTION.py` berechnet alle drei Analysen neu und
prüft zwölf numerische Ergebnis-CSVs bytegenau.

Die absolute Tageswindspanne war in der strengen El-Niño-Auswahl und
der gepoolten Nicht-El-Niño-Referenz ähnlich groß; die relative Spanne
lag bei El Niño höher. Sie enthält das Tagesmittel im Nenner.
Die Phasengruppen unterscheiden sich zeitlich, und die Böenvergleiche
waren empfindlich gegenüber dem gewählten Zeitraum.
Alle Erweiterungen bleiben explorativ.

## Winter 2026/27

Der Auswertungsplan legt fest, wie Dezember 2026 bis Februar 2027 mit
der historischen neutralen Referenz verglichen werden. Eine ergänzende
Notiz erläutert die Einordnung des Ergebnisses einer einzelnen Saison.

Der Auswertungsplan und die Einordnungsnotiz wurden am 17. November 2026 im
[Release winter-plan-2026-27-v1](https://github.com/Windsack/enso-salwind/releases/tag/winter-plan-2026-27-v1)
veröffentlicht. Die englischen Übersetzungen wurden am 18. November 2026
erstellt.

| Dokument | Deutsche Fassung | Englische Übersetzung |
|---|---|---|
| Auswertungsplan | [Deutsch](gvac_auswertungsplan_winter_2026-27.md) | [English](gvac_analysis_plan_winter_2026-27_EN.md) |
| Einordnungsnotiz | [Deutsch](winter_2026-27_einordnung.md) | [English](winter_2026-27_interpretation_EN.md) |

[SHA-256-Prüfsummen der am 17. November 2026 veröffentlichten Dokumente](SHA256SUMS)

## Autor und KI-Unterstützung

Matthias Baier verantwortet die Auswertungen, ihre Interpretation und
die veröffentlichte Studie. Die Studie legt die Beiträge von ChatGPT
und Claude bei Erstellung und Gegenlektüre offen.
