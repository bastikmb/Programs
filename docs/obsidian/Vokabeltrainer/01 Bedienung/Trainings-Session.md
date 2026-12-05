---
tags: [projekt/vokabeltrainer, typ/bedienung, training]
aliases: [Training, Wiederholung, fällige Wörter]
aktualisiert: 2026-12-05
---
# Trainings-Session

← [[Vokabeltrainer – Überblick]]

Die Trainings-Session fragt **fällige Wörter** aus der [[Lernkartei (Leitner)]] ab, über alle Bücher hinweg.

![[06-training-fenster.png|300]]

## Auswahl-Fenster
Vor dem Start öffnet sich ein Fenster:
- **Lernrichtung:** „Wie gelernt“ (Standard: jedes Wort in der Richtung, in der es geübt wurde), Deutsch → X, X → Deutsch oder Gemischt.
- **Emoji-Hilfe:** an/aus, Standard **aus**. Wird im Profil gemerkt (`trainingEmojiHelp`). Ist sie aus, zeigt die Lernkarte kein Hilfsbild.
- **Bücher priorisieren** (nur wenn mehrere Bücher fällige Wörter haben): Man wählt, aus welchen Büchern zuerst fällige Wörter kommen.
- **Los** startet die Einheit.

Auf kleinen Bildschirmen scrollt der Inhalt. Die Knöpfe bleiben unten immer sichtbar.

## Einheiten
- Reihenfolge: die dringendsten zuerst (niedrigstes Fach, am längsten überfällig).
- Eine Einheit hat bis zu **20 Wörter** (`REVIEW_UNIT_SIZE`). Bei Tagalog sind es höchstens 5 (`REVIEW_UNIT_LANG_CAP`).
- Pro Tag werden **3 Einheiten** angeboten (`REVIEW_UNITS_PER_DAY`). Was darüber hinaus fällig ist, bleibt fällig und kommt an den Folgetagen dran, die dringendsten zuerst. So sieht ein Kind nie eine dreistellige Zahl. Danach kann man freiwillig weiter trainieren.
- Wer eine Einheit komplett und richtig löst, bekommt **+50 %** der Rundenpunkte (`REVIEW_BONUS_RATIO`). Bei aufgedeckten oder übersprungenen Wörtern gibt es keinen Bonus.
- Jede vollständig gespielte Einheit zählt für die Abzeichen-Familie „Doublesieger“.

## Training senkt die Tabelle nie
Eine Trainings-Runde fließt nur in die Tabellen-Genauigkeit ein, wenn ihre Quote den aktuellen Schnitt **nicht senkt**. Siehe [[Saison-Tabelle]] und [[Grundsätze]].
