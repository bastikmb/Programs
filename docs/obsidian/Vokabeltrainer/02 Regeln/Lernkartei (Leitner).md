---
tags: [projekt/vokabeltrainer, typ/referenz, leitner]
aliases: [Lernkartei, Leitner, Fächer]
aktualisiert: 2026-12-12
---
# Lernkartei (Leitner)

← [[Vokabeltrainer – Überblick]]

Jedes gespielte Wort bekommt pro Profil einen Eintrag in `prof.stats.wordSchedule[key] = {box, dueDate, direction}`. Code: `updateWordSchedule()`.

## Fächer und Abstände
| Fach | wieder fällig nach |
|---|---|
| 1 | 1 Tag |
| 2 | 2 Tagen |
| 3 | 4 Tagen |
| 4 | 7 Tagen |
| 5 | 14 Tagen |
| 6 | 30 Tagen (= **gemeistert**) |

Konstanten: `LEITNER_BOX_INTERVALS_DAYS = [1,2,4,7,14,30]`, `LEITNER_MAX_BOX = 6`.

## Regeln nach einer Runde
| Ergebnis für das Wort | Neues Fach |
|---|---|
| Mindestens ein Fehlversuch | **Fach 1** |
| Richtig im ersten Versuch, 0 oder 1 Tipp | **ein Fach höher** (neues Wort: Fach 2) |
| Richtig, aber **2 oder mehr Tipps** | **Fach bleibt** (neues Wort: Fach 1); Wort kommt in der Runde noch einmal |
| Lösung zeigen / Überspringen | keine Änderung |

- Erreicht ein Wort Fach 6, gibt es +5 Punkte („Gemeistert“). Das zählt für die Familie „Meisterschaft“ und für „Gelernt“ in der [[Saison-Tabelle]].
- Das Fach gilt pro Wort für **beide** Richtungen. Die **ursprüngliche Lernrichtung** bleibt gespeichert. Das Training fragt in dieser Richtung ab, außer man wählt eine andere.
- Fällige Wörter (`dueDate` ≤ heute) erscheinen in der [[Trainings-Session]].

## Tipp-Regel (seit 2026-11-23)
Ein einzelner Tipp zählt weiter als „richtig gelernt“. Ab dem zweiten Tipp rückt das Wort nicht vor. Seit 2026-12-05 kommt es außerdem in derselben Runde noch einmal dran, wie nach einem Fehler; in Fach 1 fällt es dabei aber nicht zurück. Seit 2026-12-12 steht es außerdem bei „Schwierige Wörter“ und kommt so über „Schwierige üben“ in die nächste Runde, ebenfalls ohne Auswirkung auf das Fach. Begründung: Mit vielen Tipps ist das Wort noch nicht sicher. Siehe [[Änderungsprotokoll]].

Ansicht in der App: Lernfortschritt-Bildschirm (über die Serien-Kachel).

![[07-lernkartei.png|300]]
