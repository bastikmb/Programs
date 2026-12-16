---
tags: [projekt/osler, typ/bedienung, typ/auswertung]
aliases: [Osler Verlauf, Osler Auswertungen]
aktualisiert: 2026-12-04
---

# Osler Tracker – Auswertungen

← [[Osler Tracker – Überblick]] · Kategorien: [[Osler Tracker – Kategorien]]

## Kennzahlen (oben im Verlauf)
Immer die **letzten 30 Tage**, Pfeil = Veränderung gegenüber den 30 Tagen davor (▲ rot = mehr, ▼ grün = weniger).

| Kachel | Bedeutung |
|---|---|
| Episoden | Anzahl |
| Minuten gesamt | Summe der Dauer |
| Ø Dauer | Minuten pro Episode |
| Davon Strom | Episoden der stärksten Stufe |

## Zeitraum-Auswahl
Gilt für Diagramm, Kalender, Auslöser, Seite und Tageszeit.

| Ansicht | Balken | x-Achse |
|---|---|---|
| 3 Monate | pro Woche (13) | jede Kalenderwoche als Zahl, „KW“ links |
| 6 Monate | pro Woche (26) | Monatsnamen am Monatsanfang |
| 12 Monate | pro Monat (12) | jeder Monat |
| Gesamt | pro Monat, ab erster Episode (mind. 12 Monate) | Jahreszahlen |

- Balken sind nach [[Osler Tracker – Kategorien#Stärke|Stärke]] gestapelt und gefärbt.
- Umschalter **Anzahl / Minuten** wählt, was die Balkenhöhe zeigt.
- Antippen zeigt z. B. „KW 45 (02.11.–08.11.): 2 Episoden, 5 min“ oder „Oktober 2026: 9 Episoden, 45 min“.
- Kalenderwochen nach ISO 8601 (Woche beginnt Montag; 2026 hat 53 KW).

## Kalender
Ein Kästchen pro Tag, Farbe nach Minuten am Tag: 0 · bis 5 · bis 15 · bis 30 · über 30. Antippen zeigt Episoden und Minuten des Tages.

## Auslöser
Balken je Auslöser, absteigend; Episoden ohne Auslöser als „ohne Angabe“. Mehrfachauswahl zählt jeden Auslöser einzeln.

## Seite
Zeile „Links x % · Rechts y % · aus n Episoden mit Seitenangabe“ plus Balken für links, rechts, beide (und „ohne Angabe“, falls vorhanden). „Beide“ zählt in der Prozentzeile je zur Hälfte.

## Tageszeit
Vier Balken mit den Grenzen 6/12/18/23 Uhr ([[Osler Tracker – Kategorien#Tageszeit]]), berechnet aus der Uhrzeit.

## ESS
- Score 0–10 aus 6 gewichteten Fragen (Gewichte 0,14 · 0,25 · 0,25 · 0,30 · 0,20 · 0,31); „weiß nicht“ bei der Blutarmut-Frage wird herausgerechnet.
- Diagramm mit farbigen Bändern leicht/mittel/schwer, Liste der Werte mit Veränderung.
- Einstufung und Schwelle 0,71: [[Osler Tracker – Kategorien#ESS-Einstufung]].

## PDF-Bericht für den Arzt
Erzeugt im Tab Liste → „PDF für den Arzt“. A4 hoch, Farben wie in der App, Vektorgrafik.

1. **Kopf:** Name, Geburtsdatum, Zeitraum von–bis, Erstelldatum
2. **Kennzahlen:** Episoden, Ø pro Woche, Minuten gesamt, Ø Dauer, längste Episode, ESS-Werte im Zeitraum
3. **Stärke-Verteilung** als 100-%-Balken mit Anzahl, Prozent und Taschentuch-Beschreibung
4. **Diagramm** pro Woche/Monat mit gleicher Achsenbeschriftung wie in der App
5. **Verteilungen:** Auslöser, Wie gestoppt, Seite (mit %), Tageszeit
6. **ESS:** letzter Wert, Tabelle mit Änderung zum vorherigen Wert („spürbar“ ab 0,71), Erläuterung
7. **Episodenliste** (neueste zuerst) mit allen Feldern, Stärke als Farbstreifen
8. **Fußzeile:** „Selbst erfasste Daten …“, Seitenzahl x/y

Dateiname: `osler-bericht-JJJJ-MM-TT.pdf`. Bildschirm und PDF nutzen **dieselben Rechenfunktionen** (siehe [[Osler Tracker – Technik#Gemeinsame Auswertungsfunktionen]]).
