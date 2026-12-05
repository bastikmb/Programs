---
tags: [projekt/vokabeltrainer, typ/referenz, tabelle, saison]
aliases: [Saison, Saisonpunkte, Tabellenformel]
aktualisiert: 2026-12-05
---
# Saison-Tabelle

← [[Vokabeltrainer – Überblick]]

Die Online-Tabelle bewertet eine **Saison von 28 Tagen** (`SEASON_DAYS`). Höchstwert: **1000 Punkte**. Code: `buildSeasonPayload()` (Gerät) und `computeSeasonFromRow()` (Anzeige).

## Fünf Teile
| Teil | Max | Formel | volle Punkte bei |
|---|---|---|---|
| **Fleiß** | 300 | 300 · min(1, √(richtige / 700)) | 700 richtige Antworten in der Saison |
| **Genauigkeit** | 250 | 250 · Genauigkeit / 100 | 100 % (nur wer in der Saison gespielt hat) |
| **Konstanz** | 200 | 200 · min(1, Flammen-Tage / 20) | 20 [[Tagesziel, Serie & Flammen|Flammen]]-Tage |
| **Gelernt** | 150 | 150 · min(1, gemeistert / 40) | 40 Wörter neu in Fach 6 |
| **Abzeichen** | 100 | min(60, neue · 10) + 40 · √(alle / 129) | 6 neue in der Saison; Sammlung mit festem Nenner 129 |

Fleiß nutzt die Wurzel. Die ersten Antworten bringen viel, später wird es flacher. So kann reine Masse die anderen Teile nicht überholen.

## Genauigkeit im Detail
- Basis: Durchschnitt der Quote im ersten Versuch über die **letzten 10 Runden** (`SEASON_RECENT_ROUNDS`, nur Runden ab 5 Karten).
- **Tageshöchststand:** Am selben Tag sinkt die Genauigkeit nicht. Der beste Wert des Tages wird gehalten (`seasonAccHold`), auch bei mehr als 10 Runden am Tag. Eine schwächere Runde wirkt sich erst ab dem nächsten Tag aus.
- **Training senkt nie:** Eine [[Trainings-Session]] wird nur gezählt, wenn ihre Quote den aktuellen Schnitt nicht senkt.
- Funktionen: `recordRecentFirstTry()`, `seasonRealAccuracy()`, `seasonAccuracy()`.

## Weitere Regeln
- „Aktiv“ heißt: in den letzten 14 Tagen gespielt (`SEASON_ACTIVE_DAYS`).
- Der Abzeichen-Nenner 129 ist fest (`SEASON_BADGE_TOTAL`). Neue Abzeichen in der App nehmen niemandem Punkte weg.
- `SEASON_VERSION = 1` steht in jedem Eintrag, damit die Formel später sauber geändert werden kann.

Siehe auch: [[Team-Wertung]], [[Firebase & Leaderboard]], [[Grundsätze]].
