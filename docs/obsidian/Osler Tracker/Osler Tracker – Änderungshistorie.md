---
tags: [projekt/osler, typ/historie]
aliases: [Osler Changelog]
aktualisiert: 2026-12-04
---

# Osler Tracker – Änderungshistorie

← [[Osler Tracker – Überblick]] · Technik: [[Osler Tracker – Technik]]

26 Commits vom 2026-10-22 bis 2026-12-03.

## Wichtige Entscheidungen
| Datum | Entscheidung | Begründung |
|---|---|---|
| 2026-10-22 | Start als „Nasenbluten-Tagebuch“: Schnelleingabe, Verlauf, Liste, ESS, Backup | schnelle Erfassung am iPhone, ohne Server |
| 2026-10-22 | Umbenennung in **Osler Tracker** | neuer App-Name |
| 2026-10-22 | Umzug `/nasenbluten/` → `/osler/` mit Weiterleitung | passende URL; Daten bleiben über `nasenbluten_v1` erhalten → [[Hosting & Deployment#Weiterleitung nasenbluten → osler]] |
| 2026-10-22/25 | Farbgebung zweimal überarbeitet: erst heller, dann **Weiß mit Petrol-Akzent** statt Rot | Rot wirkte „dunkel und bedrohlich“ |
| 2026-10-22 | „Wie gestoppt“: Abtupfen, Ausstopfen/Tamponade zusammengefasst, **Mehrfachauswahl** | oft mehrere Maßnahmen kombiniert |
| 2026-10-25 → 2026-12-03 | Tageszeit: erst Auswahl, dann aus Uhrzeit vorausgewählt, schließlich **nur noch aus der Uhrzeit** (6/12/18/23 Uhr) | manuelle Auswahl passte nicht immer zur Uhrzeit |
| 2026-10-28 | Stärke „Schmierblutung“ als Stufe 0, deutlichere Farben; ab 2026-11-09 Beschreibung über **Anzahl Taschentücher** | objektivere Einstufung |
| 2026-10-28 | Farbschema fest an die Uhrzeit gekoppelt (hell 7–20 Uhr) | kein manuelles Umschalten nötig |
| 2026-10-30 → 2026-11-10 | Verlauf: Kalenderwochen, Achsen je Zeitraum, Monatsbalken, Gesamtansicht | Lesbarkeit über längere Zeiträume |
| 2026-11-17 | Seiten-Auswertung links/rechts, **PDF-Arztbericht** (jsPDF lokal in `osler/vendor/`) | Vorbereitung Arzttermin, offline nutzbar |

Details zu den Kategorien: [[Osler Tracker – Kategorien]] · Auswertungen: [[Osler Tracker – Auswertungen]]

## Alle Commits
### 2026-10-22
- `4fa6520` Nasenbluten-Tagebuch als iPhone-Web-App (Schnelleingabe, Verlauf, Liste, ESS, Backup)
- `1e974c4` Nasenbluten-App in Osler Tracker umbenennen
- `1836a1f` Osler Tracker nach /osler/ verschieben, Weiterleitung von /nasenbluten/
- `22aecf4` Osler Tracker: hellere, frischere Farbgebung
- `153d09e` Osler Tracker: App-Icons an helle Farbgebung anpassen
- `a100b5b` Osler Tracker: Abtupfen und Ausstopfen bei "Wie gestoppt"
- `aea8292` Osler Tracker: Ausstopfen/Tamponade zusammenfassen, Mehrfachauswahl bei "Wie gestoppt"

### 2026-10-23
- `c036051` Osler Tracker: Auslöser "beim Spülen" ergänzen

### 2026-10-25
- `96de924` Osler Tracker: Details-Kategorie "Wann" (morgens/mittags/abends/nachts)
- `b7b9637` Osler Tracker: Tageszeit umbenennen und aus Uhrzeit vorauswählen
- `53cf738` Osler Tracker: Auslöser Schnäuzen und Niesen trennen
- `e81a476` Osler Tracker: helles, freundliches Design mit Petrol-Akzent statt Rot
- `0071359` Osler Tracker: Tageszeit-Auswertung an Kategorien aus Details angleichen

### 2026-10-28
- `4dc5d2e` Osler Tracker: Stärke "Schmierblutung" als leichteste Stufe
- `77bf8fa` Osler Tracker: deutlichere Farbabstufung bei Stärke
- `48e4d1a` Osler Tracker: Farbschema an Uhrzeit koppeln (hell 7–20 Uhr, sonst dunkel)

### 2026-10-30
- `b16ef0d` Osler Tracker: Wochendiagramm mit Kalenderwochen beschriften

### 2026-11-02
- `363be28` Osler Tracker: Auslöser "Temperaturwechsel kalt/warm" ergänzen

### 2026-11-03
- `47ef8e9` Osler Tracker: Auslöser "Bücken (Kopf runter)" und "Pressen" trennen

### 2026-11-06
- `cd64be1` Osler Tracker: Auslöser "Lachen" ergänzen

### 2026-11-09
- `2e26d08` Osler Tracker: Stärke-Stufen über Anzahl Taschentücher beschreiben

### 2026-11-10
- `0b2395e` Osler Tracker: Achsenbeschriftung je Zeitraum, neue Gesamtansicht pro Monat
- `ba0d940` Osler Tracker: 12-Monats-Ansicht mit einem Balken pro Monat

### 2026-11-17
- `fea9221` Osler Tracker: Auswertung der Seite (links/rechts) im Verlauf
- `4a30acf` Osler Tracker: PDF-Bericht für den Arzt mit allen Auswertungen

### 2026-12-03
- `d22d795` Osler Tracker: Tageszeit nur noch aus der Uhrzeit ableiten (6/12/18/23 Uhr)
