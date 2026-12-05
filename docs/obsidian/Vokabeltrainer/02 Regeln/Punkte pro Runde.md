---
tags: [projekt/vokabeltrainer, typ/referenz, punkte]
aliases: [Punkte, Punktevergabe, Kombo, Boni]
aktualisiert: 2026-12-05
---
# Punkte pro Runde

← [[Vokabeltrainer – Überblick]]

Code: `finalizeRoundAndUpdateProfile()`, `comboBonusForStreak()`, `applyPageSetBonus()`. Siehe [[Architektur]].

## Punkte je Karte
| Fall | Punkte |
|---|---|
| Jede Karte startet mit | **10** |
| Jeder Fehlversuch | −1 (nicht unter 0) |
| Jeder 💡 Tipp | −1 |
| Lösung zeigen / Überspringen | Karte = **0** |
| Wiederholungskarte (nach Fehler oder ab dem 2. Tipp, später in der Runde) | startet mit **5** |

## Kombo
Ab der **2. richtigen Antwort in Folge** gibt es Extrapunkte: `min(Kombo − 1, 5)`, also +1, +2 … höchstens **+5** pro Karte. Ein Fehler, Überspringen oder Lösung zeigen setzt die Kombo auf 0.

## Kennenlern-Schutz (neue Wörter)
Ein Wort, das das Profil **noch nie** abgefragt hat:
- Fehler kosten keine Punkte und unterbrechen die Kombo nicht.
- Die Wiederholungskarte ist voll wert (10).
- Wird es am Ende gelöst: **+3** (`NEW_WORD_BONUS`). Zählt für die Familie „Neuzugang“.
- Zählt nicht gegen die Quote und nicht als Problemwort.

Gilt nur für die erste Runde mit dem Wort. Eingeführt am 2026-11-07, nur für neue Runden, siehe [[Grundsätze]].

## Boni am Rundenende
| Bonus | Bedingung | Höhe |
|---|---|---|
| Perfekte Runde | mindestens 8 Wörter, alle am Ende richtig gelöst (ohne Aufdecken/Überspringen) | **+5** |
| Seiten-Set | eine Seitenauswahl erstmals komplett fehlerfrei | **+50 %** der Rundenpunkte, einmalig je Set |
| Gemeistert | Wort erreicht Fach 6 der [[Lernkartei (Leitner)]] | **+5** je Wort |
| Training | [[Trainings-Session]]-Einheit komplett richtig | **+50 %** der Rundenpunkte |
| Neues Wort | siehe oben | **+3** je Wort |

Wer bei einer Seitenauswahl Fehler hatte, kann die offenen Wörter später in „Schwierige Wörter“ oder im Training nachholen („Nachholspiel“). Den Seiten-Bonus gibt es dann aber nicht.

## Wohin die Punkte gehen
- `prof.stats.totalPoints` → [[Level]]
- richtige Antworten → [[Tagesziel, Serie & Flammen]]
- Quote im ersten Versuch → [[Rekorde]] und Genauigkeit in der [[Saison-Tabelle]]

> [!important] Grundsatz
> Ändert sich die Punktevergabe, gilt das **nur für die Zukunft**. Bestehende Punktestände werden nie umgerechnet. Siehe [[Grundsätze]].
