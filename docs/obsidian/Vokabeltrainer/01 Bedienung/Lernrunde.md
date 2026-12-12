---
tags: [projekt/vokabeltrainer, typ/bedienung]
aliases: [Runde, Lernkarte]
aktualisiert: 2026-12-12
---
# Lernrunde

← [[Vokabeltrainer – Überblick]]

![[03-lernkarte.png|300]] ![[04-tipp.png|300]]

**Eine Karte** zeigt das Wort, oft mit Emoji-Hilfsbild und Beispielsatz. Man tippt die Übersetzung ein.

## Eingabe
- **Satz- und Sonderzeichen sind vorausgefüllt** (Apostroph, Bindestrich, Komma, „…“). Man tippt nur die Buchstaben. Siehe [[Antwortprüfung]].
- Mehrere richtige Lösungen sind möglich (Schrägstrich, Komma, Klammern), siehe [[Datenregeln für Vokabeln]].
- Ein Tippfehler durch eine Nachbartaste zählt nicht als Fehler.
- Synonyme aus der gleichen Liste werden erkannt und freundlich korrigiert.

## Knöpfe
| Knopf | Wirkung |
|---|---|
| Prüfen | Antwort bewerten |
| 💡 Tipp | deckt Buchstaben an zufälligen Stellen auf (etwa Wortlänge ÷ 4), −1 Punkt auf der Karte; **ab dem 2. Tipp kommt das Wort in der Runde noch einmal und steht bei „Schwierige Wörter“; sein Fach bleibt**, siehe [[Lernkartei (Leitner)]] |
| Lösung zeigen | Karte zählt 0 Punkte, Kombo endet; das Fach in der Lernkartei bleibt unverändert |
| Überspringen | Karte zählt 0 Punkte, Kombo endet; Fach bleibt unverändert |
| 🔊 Vorlesen | Text-to-Speech, auf Wunsch automatisch (`vocabAutoSpeak`) |
| Abbrechen | Runde beenden; zählt nicht als abgeschlossene Runde |

**Wiederholungskarte:** Ein Wort kommt in derselben Runde 3–6 Karten später **noch einmal**, wenn es mindestens einmal falsch beantwortet wurde **oder** wenn man 2 oder mehr Tipps gebraucht hat (seit 2026-12-05). Das passiert höchstens einmal je Wort und Runde. Überspringen oder Lösung zeigen allein lösen keine Wiederholung aus.

## Am Ende
![[05-auswertung.png|300]]

Die Auswertung („Abpfiff!“) zeigt Punkte, Quote im ersten Versuch, Kombo, Boni, neue [[Rekorde]], neue Abzeichen und den Level-Fortschritt. Die Liste **„Schwierige Wörter“** enthält jedes Wort mit mindestens einem Fehler, Überspringen oder Lösung zeigen und seit 2026-12-12 auch jedes Wort mit 2 oder mehr Tipps. Darunter: **🔄 Nochmal** (gleiche Runde) und **Schwierige üben** (nächste Runde nur mit diesen Wörtern). Die Berechnung steht in [[Punkte pro Runde]].
