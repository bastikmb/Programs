---
tags: [projekt/vokabeltrainer, typ/referenz, level]
aliases: [Level, Stufen]
aktualisiert: 2026-12-05
---
# Level

← [[Vokabeltrainer – Überblick]]

Das Level hängt **nur** an den Gesamtpunkten (`prof.stats.totalPoints`). Code: `pointsForLevel()`, `getLevelInfo()`.

**Formel:** Bis Level 10 braucht man `(Level − 1)² × 160` Punkte. Danach kommen pro Level gleich viele Punkte dazu (+2720, der Abstand von Level 9 zu 10).

| Level | Titel | ab Punkten |
|---|---|---|
| 1 | Wort-Neuling | 0 |
| 2 | Vokabel-Lehrling | 160 |
| 3 | Wortsammler | 640 |
| 4 | Sprachentdecker | 1.440 |
| 5 | Vokabel-Profi | 2.560 |
| 6 | Sprachcrack | 4.000 |
| 7 | Wortmeister | 5.760 |
| 8 | Sprachgenie | 7.840 |
| 9 | Vokabel-Champion | 10.240 |
| 10 | Sprachlegende | 12.960 |
| 11 | Sprachlegende | 15.680 |
| n > 10 | Sprachlegende | 12.960 + (n − 10) × 2.720 |

![[08-level.png|300]]

Siehe auch: [[Punkte pro Runde]], Familie „Level“ in der [[Abzeichen-Übersicht]].
