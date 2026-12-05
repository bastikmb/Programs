---
tags: [projekt/vokabeltrainer, typ/technik, prüfung]
aliases: [Antwortprüfung, checkAnswer]
aktualisiert: 2026-12-05
---
# Antwortprüfung

← [[Vokabeltrainer – Überblick]]

Ablauf in `checkAnswer()`:

1. **Vorausgefüllte Zeichen** (`isPrefillChar`): Alles außer Buchstaben, Ziffern und Leerzeichen steht schon in den Antwortkästchen. `fillAnswerTemplate()` setzt die getippten Buchstaben in die Lösung ein. So zählt „dont“ als „don't“.
2. **Alternativen** (`getAlternatives`, `matchAlternatives`): Die Lösung wird an `/` geteilt und, wenn es kein ganzer Satz ist, auch an `,` und `;`. Klammern sind optional. Artikel `der/die/das` dürfen fehlen. Regeln: [[Datenregeln für Vokabeln]].
3. **Normalisieren** (`normalizeAnswer`, `normalizeForMatch`):
   - Groß-/Kleinschreibung und doppelte Leerzeichen egal
   - Latein-Makrons egal (ā = a)
   - `ae/oe/ue/ss` = `ä/ö/ü/ß`, aber „schon“ ≠ „schön“
   - Apostroph-Varianten vereinheitlicht, Kurzformen (`don't` = `do not`) und Abkürzungen aufgelöst
   - Fehlende oder zusätzliche Satzzeichen zählen nicht
4. **Synonym** (`findSynonymMatch`): Passt die Eingabe zu einem *anderen* Eintrag derselben Sprache, der alle Bedeutungen der Frage abdeckt, zählt sie als richtig. Die App zeigt dann „Auch richtig! ✅ – Im Buch steht hier: …“.
5. **Nachbartaste** (`isLikelyAdjacentKeyTypo`): Ist genau ein Buchstabe eine Nachbartaste auf der Tastatur, gibt es nur einen Hinweis. Kein Punktabzug, die Kombo bleibt, man tippt selbst richtig nach. Zählt für das Abzeichen „Grätsche“ (5 selbst korrigierte Vertipper).
6. **Falsch:** −1 Punkt (nicht bei neuen Wörtern), Kombo auf 0, `attemptedWrong`. Die Rückmeldung unterscheidet „knapp daneben“ (Levenshtein-Abstand) und „weit weg“.

Nach einer richtigen Antwort erscheint ein Fenster mit dem Beispielsatz. Es schließt sich auf Wunsch automatisch (`vocabAutoAdvance`).

Siehe [[Lernrunde]], [[Punkte pro Runde]].
