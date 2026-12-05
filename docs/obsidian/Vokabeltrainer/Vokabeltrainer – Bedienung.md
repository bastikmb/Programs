---
tags: [projekt/vokabeltrainer, typ/bedienung]
aliases: [Vokabeltrainer Bedienung]
aktualisiert: 2026-12-04
---

# Vokabeltrainer – Bedienung

← [[Vokabeltrainer – Überblick]] · Regeln: [[Vokabeltrainer – Lernmethode & Punkte]]

## Ablauf einer Lernrunde
```mermaid
flowchart LR
  A[Start / Anzeigetafel] -->|⚽ Anpfiff!| B[Sprache]
  B --> C[Buch & Seiten]
  C --> D[Aufstellung: Wörter abwählen]
  D --> E[Richtung]
  E --> F[Lernkarte]
  F --> G[Abpfiff! Ergebnis]
  A -->|▶️ wie zuletzt| F
  A -->|Training bereit| T[Trainings-Session-Fenster] --> F
```

## Startseite
- Begrüßung, Schalter 🌙 (hell/dunkel) und 🔊 (Ton), Profil-Button.
- **Anzeigetafel** mit Kacheln: Flammen-Serie, Tagesziel, Level, Liga-Platz, Team-Platz (Kacheln öffnen die jeweilige Übersicht).
- Liste: **„Training bereit“** (fällige Wiederholungen), nächstes Abzeichen, Fortschritt zur Bonuskarte.
- **⚽ Anpfiff!** startet eine neue Runde, **▶️ Anpfiff! (wie zuletzt)** wiederholt die letzte Auswahl.

## Buch, Seiten, Richtung
- Bücher gruppiert: 🎒 Schulbücher · ✏️ Eigene · 👨‍👩‍👧 Familie · 💼 Erwachsene.
- Mehrere Seiten/Kapitel wählbar; Fortschrittsbalken je Seite und Lernrichtung.
- **Aufstellung:** einzelne Wörter abwählen (mit Richtig/Falsch-Historie), alle an/aus.
- **Richtung:** Deutsch → Fremdsprache, Fremdsprache → Deutsch oder Gemischt.

## Lernkarte
| Element | Funktion |
|---|---|
| Emoji / Bild | Hilfsbild zum Wort (in Trainings-Sessions standardmäßig aus) |
| 🗣️ | Vorlesen |
| Buchstabenkästchen + Eingabe | Antwort tippen; Satzzeichen sind vorausgefüllt |
| **Tipp (−1)** | deckt zufällige Buchstaben auf (≈ Wortlänge ÷ 4), kostet 1 Punkt |
| **🔎 Lösung zeigen** | Wort aufdecken (keine Punkte, Fach bleibt) |
| **✓ Prüfen** | Antwort werten |
| Überspringen / Abbrechen | Karte auslassen / Runde beenden |
| Schalter | automatisch vorlesen, automatisch weiter |

Nach der Antwort erscheint ein Feedback-Fenster, ggf. mit Beispielsatz aus dem Buch; Tippen geht weiter. Toleranzen beim Werten: [[Vokabeltrainer – Lernmethode & Punkte#Antwortprüfung]].

## Abpfiff! (Ergebnis)
Punkte, Trefferquote, Serie, Bonusdetails, schwierige Wörter. Buttons **„Nochmal“** und **„Schwierige üben“**.

## Trainings-Session
Über „Training bereit“: höchstens 20 Wörter pro Session, 3 Sessions pro Tag (Tagalog: 5 Wörter). Vor dem Start fragt ein Fenster:
- **Lernrichtung:** „Wie gelernt“ (Standard), Deutsch → X, X → Deutsch, Gemischt
- **Emoji-Hilfe:** an/aus (Standard aus)
- **Bücher priorisieren** (nur wenn mehrere Bücher fällige Wörter haben)

## Statistik-Seiten
Statistik · Level · Abzeichen · **Formkurve** (Kalender, 9-Tage-Diagramm, Leitner-Fächer, Jokertag) · Bonuskarten · Tabelle · Team-Tabelle.

## Kader (Profile)
- Profile per Spitzname; Avatar (12 Emojis), Farbe (grün, blau, pink, orange, lila).
- Team-Wahl aus 36 Vereinen der 1. und 2. Bundesliga 2026/27 (Wechsel höchstens alle 30 Tage).
- Teilnahme an der Online-Tabelle (abschaltbar), Versionsanzeige (`APP_BUILD`).

## Eigene Bücher
- Neues Buch/neue Seite anlegen, Wörter hinzufügen (Deutsch, Fremdwort, optional Emoji/Icon) mit Duplikat-Warnung.
- **CSV-Import:** eine Zeile pro Wort `Deutsch;Fremdsprache;Icon` (Trenner `;` oder `,`).
- Eigene Bücher lassen sich archivieren.

## Sichern und Wiederherstellen
Im Kader: **⬇ Daten sichern** lädt `vokabeltrainer-sicherung-JJJJ-MM-TT.json` (Profile + eigene Bücher). **⬆ Daten wiederherstellen** liest die Datei ein; gleichnamige Profile werden überschrieben.

## Einstellungen
| Einstellung | Standard |
|---|---|
| Soundeffekte | an |
| Automatisch vorlesen | an |
| Automatisch weiter | aus (1,5 s, mit Beispielsatz 3 s) |
| Hell/Dunkel | nach Uhrzeit: hell 7–19 Uhr; manueller Wechsel gilt bis zum nächsten Umschaltzeitpunkt |
| Trainings-Lernrichtung | wie gelernt |
| Emoji-Hilfe im Training | aus |
| Online-Tabelle | teilnehmen (abwählbar) |
