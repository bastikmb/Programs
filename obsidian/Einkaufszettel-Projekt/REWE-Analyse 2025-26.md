---
tags: [projekt/einkaufszettel, analyse, rewe]
status: fertig
aktualisiert: 2026-12-04
---

# REWE-Analyse 2025-26

Zurück zu [[00 Einkaufszettel-Projekt]]. Die Ergebnisse stehen auch im [[Dashboard Einkaufsbilanz]].

## Datenbasis

- 95 REWE-eBons als PDF, Zeitraum 30.04.2025 bis 30.09.2026 (519 Tage)
- Märkte: Hillesheim (87 Bons), Daun (4), Stadtkyll (2), Prüm (1), Kleinostheim (1)
- Summenprüfung: Bei allen 95 Bons ergeben die gelesenen Positionen minus Rabatte genau die Bon-Summe.
- Nicht gezählt: Pfand und Leergut sowie Gutscheinkarten (55 €)

## Kennzahlen

| Kennzahl | Wert |
| --- | --- |
| Ausgaben gesamt | 3.231,13 € |
| Ø pro Monat | ca. 190 € |
| Einkäufe (Bons im Abstand von 30 Minuten zusammengelegt) | 79, Ø 40,90 € |
| Ersparnis durch Bonus, Sofortrabatte und Angebotspreise | ca. 154 € (4,5 % des regulären Warenwerts) |
| Bonus-Guthaben gesammelt / eingelöst / offen | 48,58 € / 17,75 € / 30,95 € |
| Pfand bezahlt / Leergut zurück | 229,54 € / 217,84 € |

## Einkaufsmuster

- Etwa einmal pro Woche einkaufen. Samstag ist der Haupttag (26 Einkäufe, 1.101 €), sonntags kein Einkauf.
- Zwei Drittel der Einkäufe starten zwischen 19 und 22 Uhr.
- Größte Kategorien: Fleisch, Wurst & Fisch (571 €), Milchprodukte, Käse & Eier (502 €), Obst & Gemüse (470 €).
- Getränke zusammen 713 € (22 %). Der größte Einzelposten ist Dreiser Sprudel mit 224 €.
- 16 Einkäufe sind auf zwei Bons verteilt, meist Leergut oder Getränke separat.

## Rabatte und Coupons

- Ersparnis nach Quelle: Angebotspreise ca. 94 € (geschätzt), Bonus „% auf einen Einkauf“ 23,79 €, Produkt-Coupons 22,19 €, Sofortrabatte 11,08 €, Bonus-Aktionen 2,60 €.
- Der Coupon „% auf einen Einkauf“ war nur auf 15 von 95 Bons aktiv.
- 51 Bons mit Bonus-Karte, aber ohne einen aktivierten Coupon (1.343 € Umsatz).
- Guthaben wurde nur zweimal eingelöst.
- Angebote ändern die Kaufmenge kaum: im Schnitt 1,30 Stück im Angebot gegen 1,28 Stück zum Normalpreis. Angebote werden mitgenommen, aber kein Vorrat angelegt.

## Preisentwicklung Stammartikel

Normalpreis bis Oktober 2025 im Vergleich zum zuletzt bezahlten Normalpreis:

| Artikel | Entwicklung |
| --- | --- |
| Dreiser Sprudel (Kiste) | 4,99 € → 5,79 € (+16 %), im Angebot einmal 4,44 € |
| Bunte Eier 10er | 3,19 € → 3,69 € (+16 %) |
| Skyr Natur | 1,49 € → 1,99 € (+34 %) |
| Gervais Hüttenkäse | 1,79 € → 1,99 € (+11 %), Angebot 1,29 € |
| Knusper-Joghurt 3,8 % | 0,89 € unverändert, Angebot 0,33–0,39 € |
| Schinken m. Pfeffer | 2,59 € (+4 %), Angebot 1,49 € |

## Sparpotenzial (Schätzung, hochgerechnet auf 12 Monate)

| Hebel | Betrag | Aufwand |
| --- | --- | --- |
| Offenes Bonus-Guthaben einlösen | 30,95 € einmalig | sofort |
| „% auf einen Einkauf“ vor jedem Wocheneinkauf aktivieren | ca. 40 € | sofort |
| Sprudelkisten nur im Angebot und auf Vorrat kaufen | ca. 40 € | mit Planung |
| Stammartikel im Angebot bevorraten | ca. 34 € | mit Planung |
| Eigenmarke (ja!) statt Marke testen | ca. 82 € | mit Planung |
| Eigene Tasche mitnehmen | ca. 5 € | sofort |
| **Summe ohne Verzicht** | **ca. 201 € / Jahr** | |
| Softdrinks, Energy und Snacks halbieren | ca. 194 € | Gewohnheit |
| Leitungswasser mit Sprudler statt Kisten | ca. 157 € | Gewohnheit, Alternative zum Sprudel-Hebel |

## Methode und Grenzen

- Die PDFs wurden mit `pdftotext` gelesen und mit Python ausgewertet.
- Kategorien sind per Stichwort aus den Artikelnamen zugeordnet.
- Ein Kauf zählt als Angebot, wenn er mindestens 10 % unter dem häufigsten Preis des Artikels liegt. Unterschiedliche Packungsgrößen mit gleichem Namen können einzelne Werte verzerren.
- Das Coupon-Potenzial hängt davon ab, welche Coupons REWE in der App anbietet.

> [!warning] Analyse-Skripte nicht gesichert
> Die Auswertungsskripte (`parse.py`, `analyze.py`, `build.py`) lagen nur im temporären Arbeitsordner der Claude-Sitzung und existieren nicht mehr. Für eine neue Auswertung, z. B. mit Lidl-Daten, werden sie neu gebaut und diesmal im Repo abgelegt.
