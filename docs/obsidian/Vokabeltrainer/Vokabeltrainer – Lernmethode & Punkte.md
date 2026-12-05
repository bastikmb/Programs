---
tags: [projekt/vokabeltrainer, typ/referenz]
aliases: [Leitner, Punkte, Abzeichen]
aktualisiert: 2026-12-04
---

# Vokabeltrainer – Lernmethode & Punkte

← [[Vokabeltrainer – Überblick]] · Bedienung: [[Vokabeltrainer – Bedienung]]

## Punkte pro Karte
- Jede Karte startet mit **10 Punkten**.
- **Falsch:** −1 Punkt, Combo bricht. Das Wort kommt 3–6 Karten später **einmal erneut** (dann 5 Punkte wert).
- **Tipp:** −1 Punkt je Tipp.
- **Combo-Bonus:** `min(Combo − 1, 5)` Zusatzpunkte.
- **Perfekte Runde** (ab 8 Wörtern, fehlerfrei): +5.
- **Neues Seiten-Set fehlerfrei abgeschlossen:** +50 %.
- **Trainings-Session komplett gelöst:** +50 %.

## Antwortprüfung
- Groß-/Kleinschreibung und Satzzeichen tolerant, Satzzeichen vorausgefüllt.
- Inhalt in **Klammern** ist optional, `/` trennt Alternativen, kommagetrennte Synonyme zählen einzeln.
- Synonyme aus anderen Einträgen zählen („Auch richtig!“), Artikel optional, Abkürzungen wie *sth/sb/jdm.* gleichwertig.
- **Nachbartasten-Tippfehler** (QWERTZ/QWERTY): nur Hinweis, eigener Korrekturversuch, keine Strafe.
- Levenshtein-Abstand entscheidet über „knapp daneben“ / „weit daneben“.
- Latein: Makronen tippbar, typische Stolperfallen berücksichtigt.

## Leitner-Fächer
Sechs Fächer mit Wiederholungsabständen (`LEITNER_BOX_INTERVALS_DAYS`):

| Fach | 1 | 2 | 3 | 4 | 5 | 6 🎓 |
|---|---|---|---|---|---|---|
| nächste Abfrage nach | 1 Tag | 2 Tagen | 4 Tagen | 7 Tagen | 14 Tagen | 30 Tagen |

- **Richtig im ersten Versuch:** ein Fach höher; ein **neues** Wort, sofort richtig, startet in Fach 2.
- **Falsch:** zurück in Fach 1.
- **Übersprungen / Lösung gezeigt:** Fach bleibt.
- **Tipp-Regel:** ab dem **2. Tipp** bleibt das Wort in seinem Fach (ein Tipp zählt noch als gelernt; ein neues Wort kommt dann in Fach 1).
- Fach 6 = „sicher gelernt“ (+5 Punkte). Das Fach gilt pro Wort für beide Richtungen; die ursprüngliche Lernrichtung wird gemerkt.

### Trainings-Sessions
Fällige Wörter, dringendste zuerst (niedrigstes Fach, am längsten überfällig). **20 Wörter pro Session, 3 Sessions pro Tag** (Tagalog 5 Wörter).

## Kennenlern-Schutz
Wörter, die ein Profil noch nie gesehen hat: Fehler kosten nichts und brechen die Combo nicht; beim ersten Lösen **+3** (`NEW_WORD_BONUS`).

## Tagesziel, Flammen, Jokertag
- **Tagesziel:** 25 richtige Antworten (`DAILY_GOAL_TARGET`).
- **Flamme** (Serie): ein Tag zählt nur, wenn das Tagesziel erreicht **und** mindestens eine Runde fehlerfrei war.
- **Jokertag:** einer pro 7 Tage rettet die Serie.

## Bonuskarten
Alle **3 Flammen** eine Karte „1 Stunde zusätzliche Handyzeit“; Eltern markieren sie als eingelöst.

## Level
10 Titel von „Wort-Neuling“ bis „Sprachlegende“. Benötigte Punkte für Level L: `(L − 1)² · 160`; ab Level 10 linear weiter.

## Abzeichen
129 Abzeichen in 27 Familien mit Fußball-Namen (z. B. Serientäter, Hattrick, Neuzugang, Weltreise, Doublesieger, Frühaufsteher). Gesperrte Abzeichen zeigen ihren Fortschritt.

## Online-Tabelle und Team-Tabelle
- **Saison:** 28 Tage, bis zu 1000 Punkte:

| Teilwert | max. Punkte |
|---|---|
| Fleiß | 300 |
| Genauigkeit | 250 |
| Konstanz | 200 |
| Gelernt | 150 |
| Abzeichen | 100 |

- **Genauigkeit** = Mittel der letzten 10 Runden; sinkt am selben Tag nie unter den Tageshöchststand (schwächere Runde wirkt erst ab dem nächsten Tag); Trainings-Sessions zählen nur, wenn sie die Genauigkeit erhöhen.
- **Team-Tabelle:** Vereine der 1./2. Bundesliga, Teamwert = Median der Mitglieder, Wochenziel.
- Teilnahme freiwillig (Austragen und Löschen des eigenen Eintrags möglich). Übertragen werden nur Spitzname, Punkte und Team – **kein Lernfortschritt**.
