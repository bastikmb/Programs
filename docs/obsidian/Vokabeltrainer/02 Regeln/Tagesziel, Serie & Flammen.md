---
tags: [projekt/vokabeltrainer, typ/referenz, serie]
aliases: [Tagesziel, Serie, Flammen, Streak, Jokertag]
aktualisiert: 2026-12-05
---
# Tagesziel, Serie & Flammen

← [[Vokabeltrainer – Überblick]]

## Tagesziel
**25 richtige Antworten** pro Tag (`DAILY_GOAL_TARGET`). Der Zähler startet jeden Tag neu.

## Flamme (Serien-Tag)
Ein Tag bekommt eine 🔥, wenn **beides** erfüllt ist:
1. Tagesziel erreicht (25 richtige), **und**
2. an diesem Tag mindestens **eine fehlerfreie Runde** (alle Wörter am Ende gelöst, gespeichert als `lastFlawlessRoundDate`).

Code: `evaluateDailyGoalAndStreak()`, `updateStreak()`.

## Serie
- Flamme gestern und heute → Serie +1.
- **Jokertag:** Wurde genau ein Tag verpasst, bleibt die Serie erhalten, höchstens **einmal in 7 Tagen** (`STREAK_FREEZE_COOLDOWN_DAYS`). Der überbrückte Tag erscheint im Kalender als Joker.
- Mehr als ein Tag verpasst (oder Joker verbraucht) → Serie beginnt bei 1.
- `streak.longest` ist die längste Serie aller Zeiten. Sie bestimmt die [[Bonuskarten]].

## Wo es zählt
- Abzeichen-Familie „Serientäter“ und weitere, siehe [[Abzeichen-Übersicht]]
- **Konstanz** in der [[Saison-Tabelle]]: Flammen-Tage der Saison (volle Punkte ab 20)
- Kalender auf dem Lernfortschritt-Bildschirm (`prof.stats.dailyLog`, bleibt 730 Tage gespeichert)
