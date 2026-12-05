---
tags: [projekt/osler, typ/bedienung]
aliases: [Osler Bedienung]
aktualisiert: 2026-12-04
---

# Osler Tracker – Bedienung

← [[Osler Tracker – Überblick]]

## Episode erfassen (Tab „Erfassen“)
1. **Wann:** Datum und Uhrzeit sind mit „jetzt“ vorbelegt; „Jetzt“ setzt beides neu.
2. **Dauer bis zum Stillstand:** eine der Stufen antippen (< 1, 1–5, 6–15, 16–30, > 30 min) oder mit −/+ fein einstellen.
3. **Stärke:** Schmierblutung, Tropfen, Rinnsal oder Strom (Bedeutung: [[Osler Tracker – Kategorien#Stärke]]).
4. **Speichern.** Ein Hinweis mit „Rückgängig“ erscheint.

Der Speichern-Button ist erst aktiv, wenn **Dauer und Stärke** gewählt sind.

### Details (optional, aufklappbar)
| Feld | Auswahl | Mehrfach? |
|---|---|---|
| Seite | links, rechts, beide | nein |
| Auslöser | siehe [[Osler Tracker – Kategorien#Auslöser]] | ja |
| Wie gestoppt | siehe [[Osler Tracker – Kategorien#Wie gestoppt]] | ja |
| Notiz | Freitext | – |

Die **Tageszeit** wird nicht gewählt, sondern immer aus der Uhrzeit berechnet ([[Osler Tracker – Kategorien#Tageszeit]]).

Unter dem Formular: Kachel **„Diese Woche“** (Anzahl und Minuten seit Montag) und **„Letzte Episode“**.

## Verlauf
Siehe [[Osler Tracker – Auswertungen]]. Zeitraum oben wählen: 3 Monate · 6 Monate · 12 Monate · Gesamt. Balken und Kalendertage lassen sich antippen und zeigen die Werte darunter.

## Liste
- Episoden nach Monat gruppiert (Monatskopf mit Anzahl und Minuten), farbiger Streifen = Stärke.
- Antippen öffnet die Details → **Bearbeiten** oder **Löschen** (mit „Rückgängig“).
- Beim Bearbeiten springt die App in „Erfassen“; ändert man die Uhrzeit, ändert sich die Tageszeit automatisch mit.

## Daten sichern, exportieren, importieren
Karte **„Daten“** unten im Tab Liste:

| Button | Ergebnis |
|---|---|
| **Backup sichern** | JSON-Datei `nasenbluten-backup-JJJJ-MM-TT.json` mit Episoden, ESS-Werten und Patientendaten; über Teilen-Dialog in „Dateien“/iCloud ablegen |
| **PDF für den Arzt** | Fenster mit Name, Geburtsdatum, Zeitraum (3/6/12 Monate, Gesamt; Standard 6) → PDF über Teilen-Dialog |
| **CSV für den Arzt** | Tabelle (Semikolon, UTF-8) mit Datum, Uhrzeit, Dauer, Stärke, Tageszeit, Seite, Auslöser, Gestoppt, Notiz |
| **Importieren** | JSON-Backup oder CSV einlesen; Duplikate (gleiches Datum, Uhrzeit, Dauer, Stärke) werden übersprungen |

Darunter steht, wie viele Episoden/ESS-Werte gespeichert sind und wann das letzte Backup war.

> [!tip] PDF offline
> Die PDF-Funktion lädt beim ersten Öffnen einmalig ca. 450 KB Zusatzdateien. Danach funktioniert sie offline. Erscheint „PDF ist fertig – Teilen“, einfach auf **Teilen** tippen (iOS erlaubt Teilen nur direkt nach einem Tipp).

Inhalt des PDFs: [[Osler Tracker – Auswertungen#PDF-Bericht für den Arzt]].

## ESS (Schweregrad-Score)
- Fragebogen mit 6 Fragen, bezogen auf die **letzten 3 Monate**, etwa alle 3 Monate ausfüllen.
- Ergebnis 0–10 Punkte mit Einstufung, gespeicherte Werte im Verlauf, einzelne Werte löschbar (mit Rückgängig).
- Details: [[Osler Tracker – Auswertungen#ESS]].

## Farbschema
Hell von 7:00 bis 19:59 Uhr, sonst dunkel – unabhängig von der iPhone-Einstellung. Wechselt automatisch, auch bei offener App.
