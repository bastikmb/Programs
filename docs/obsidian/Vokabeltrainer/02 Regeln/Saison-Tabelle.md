---
tags: [projekt/vokabeltrainer, typ/referenz, tabelle, saison]
aliases: [Saison, Saisonpunkte, Tabellenformel]
aktualisiert: 2026-12-31
---
# Saison-Tabelle

← [[Vokabeltrainer – Überblick]]

Seit 2027 ist eine **Saison ein Kalenderjahr** (1. Januar bis 31. Dezember). Am 1. Januar stehen alle bei 0 Punkten, danach sammeln sich die Punkte bis Silvester an, wie in einer Bundesliga-Saison. Höchstwert: **1000 Punkte**. Code: `seasonWindow()`, `buildSeasonPayload()` (Gerät) und `computeSeasonFromRow()` (Anzeige).

> [!info] Bis 31.12.2026: rollierend 28 Tage
> Bis einschließlich 31.12.2026 galt eine rollierende Wertung der letzten 28 Tage (`SEASON_DAYS`, `SEASON_FULL`). Die Umstellung greift erst ab `YEAR_SEASONS_FROM = "2027-01-01"` und hat bestehende Punktestände nicht rückwirkend verändert ([[Grundsätze]]). Der Wechsel richtet sich nach der Uhr des Geräts, das die Tabelle anzeigt.

## Fünf Teile
| Teil | Max | Formel | volle Punkte bei (Jahr, `SEASON_FULL_YEAR`) | früher (28 Tage) |
|---|---|---|---|---|
| **Fleiß** | 300 | 300 · min(1, √(richtige / 9000)) | 9.000 richtige Antworten (etwa 25 pro Tag) | 700 |
| **Genauigkeit** | 250 | 250 · Genauigkeit / 100 | 100 % (nur wer in der Saison gespielt hat) | gleich |
| **Konstanz** | 200 | 200 · min(1, Flammen-Tage / 250) | 250 [[Tagesziel, Serie & Flammen|Flammen]]-Tage | 20 |
| **Gelernt** | 150 | 150 · min(1, gemeistert / 500) | 500 Wörter neu in Fach 6 | 40 |
| **Abzeichen** | 100 | min(60, neue · 2) + 40 · √(alle / 129) | 30 neue in der Saison; Sammlung mit festem Nenner 129 | 6 neue |

## Neustart zum Jahreswechsel
- Fleiß, Konstanz, Gelernt, neue Abzeichen und das Team-Wochenziel zählen nur Tage **ab dem 1. Januar**.
- Der **Sammlungs-Anteil der Abzeichen** (bis 40 Punkte) wird **mitgenommen**. Abzeichen gehen nie verloren.
- Die **Genauigkeit** beginnt neu: Es zählen nur Runden der neuen Saison (`recentFirstTrySeason`). Vor der ersten Runde ist sie 0.

Fleiß nutzt die Wurzel. Die ersten Antworten bringen viel, später wird es flacher. So kann reine Masse die anderen Teile nicht überholen.

## Genauigkeit im Detail
- Basis: Durchschnitt der Quote im ersten Versuch über die **letzten 10 Runden der Saison** (`SEASON_RECENT_ROUNDS`, nur Runden ab 5 Karten).
- **Tageshöchststand:** Am selben Tag sinkt die Genauigkeit nicht. Der beste Wert des Tages wird gehalten (`seasonAccHold`), auch bei mehr als 10 Runden am Tag. Eine schwächere Runde wirkt sich erst ab dem nächsten Tag aus.
- **Training senkt nie:** Eine [[Trainings-Session]] wird nur gezählt, wenn ihre Quote den aktuellen Schnitt nicht senkt.
- Funktionen: `recordRecentFirstTry()`, `seasonRealAccuracy()`, `seasonAccuracy()`.

## Weitere Regeln
- „Aktiv“ heißt: in den letzten 14 Tagen gespielt (`SEASON_ACTIVE_DAYS`).
- Der Abzeichen-Nenner 129 ist fest (`SEASON_BADGE_TOTAL`). Neue Abzeichen in der App nehmen niemandem Punkte weg.
- Jedes Gerät lädt die Tageswerte der laufenden Saison hoch (`sDays`, bis zu 366 Tage). Geräte mit einer App-Version vor `2026-12-31.1` laden nur 28 Tage hoch, bis die App einmal neu geöffnet wird.
- `SEASON_VERSION = 1` steht in jedem Eintrag, damit die Formel später sauber geändert werden kann.

Siehe auch: [[Team-Wertung]], [[Firebase & Leaderboard]], [[Grundsätze]].
