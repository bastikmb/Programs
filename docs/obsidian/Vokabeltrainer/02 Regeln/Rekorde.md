---
tags: [projekt/vokabeltrainer, typ/referenz, rekorde]
aliases: [Rekorde, Bestleistungen]
aktualisiert: 2026-12-05
---
# Rekorde

← [[Vokabeltrainer – Überblick]]

Persönliche Bestwerte je Profil in `prof.stats.records`. Code: `updateRecords()`. Neue Rekorde feiert die Auswertung.

| Rekord | Feld | Bedingung |
|---|---|---|
| Schnellste Runde | `fastestRoundSec` (+ Wortzahl) | Runde mit mindestens 8 Wörtern |
| Beste Trefferquote | `bestFirstTryPct` | mindestens 8 Wörter in der Quote |
| Höchste Combo | `highestCombo` | – |
| Meiste Punkte pro Runde | `mostPointsInRound` | – |
| Meiste Wörter pro Runde | `mostWordsInRound` | für die Familie „Laufwunder“ (60–100 Wörter) |

`MIN_WORDS_FOR_RECORD = 8`: So zählt eine Mini-Runde mit 2 Wörtern nicht als 100 %-Rekord.

`bestFirstTryPct` dient außerdem als Rückfallwert für die Genauigkeit in der [[Saison-Tabelle]] (90 % davon), solange es noch keine Runden in der Liste gibt.
