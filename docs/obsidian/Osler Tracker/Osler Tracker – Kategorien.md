---
tags: [projekt/osler, typ/referenz]
aliases: [Osler Kategorien, Stärke-Stufen]
aktualisiert: 2026-12-04
---

# Osler Tracker – Kategorien

← [[Osler Tracker – Überblick]]

## Stärke
Selbsteinschätzung pro Episode (keine offizielle medizinische Skala). Gespeichert als Zahl `intensity`.

| Wert | Stufe | Beschreibung | Farbe (hell) |
|---|---|---|---|
| 0 | Schmierblutung | 1 Taschentuch | blasses Gelb `#efe2a8` |
| 1 | Tropfen | 2–5 Taschentücher | Goldgelb `#f6bf3a` |
| 2 | Rinnsal | 6–10 Taschentücher, läuft stetig | Orange `#ee8133` |
| 3 | Strom | über 10 Taschentücher, Schwall | Rot `#d63a55` |

Die Kachel „Davon Strom“ im Verlauf zählt nur Stufe 3.

## Dauer bis zum Stillstand
| Knopf | gespeicherter Wert (min) |
|---|---|
| < 1 | 0,5 |
| 1–5 | 3 |
| 6–15 | 10 |
| 16–30 | 20 |
| > 30 | 40 |

Mit −/+ lässt sich die Dauer minutengenau einstellen.

## Tageszeit
Wird **immer aus der Uhrzeit berechnet** (`daytimeFor` in `osler/index.html`), nicht gespeichert. Episoden ohne Uhrzeit haben keine Tageszeit.

| Tageszeit | Uhrzeit |
|---|---|
| morgens | 6:00–11:59 |
| mittags | 12:00–17:59 |
| abends | 18:00–22:59 |
| nachts | 23:00–5:59 |

## Seite
links · rechts · beide (eine Auswahl). In der Auswertung zählt „beide“ je zur Hälfte für links und rechts.

## Auslöser
Mehrfachauswahl:
spontan · Schnäuzen · Niesen · Lachen · beim Spülen · trockene Luft · Temperaturwechsel kalt/warm · Sport · Bücken (Kopf runter) · Pressen · im Schlaf · Alkohol · Erkältung · Schlag/äußerer Einfluss

> [!note] Altwerte
> Ältere Einträge können noch „Schnäuzen/Niesen“ oder „Bücken/Pressen“ enthalten (vor der Aufteilung). Sie bleiben so gespeichert und erscheinen so in Liste und Auswertung.

## Wie gestoppt
Mehrfachauswahl, gespeichert als kommagetrennter Text:
von selbst · Abdrücken · Abtupfen · Ausstopfen / Tamponade · ärztlich (Anzeige: „ärztlich / Notaufnahme“)

Alte Werte „Tamponade selbst“ und „Ausstopfen“ werden beim Laden und Import automatisch zu „Ausstopfen / Tamponade“ zusammengeführt.

## ESS-Einstufung
| Punkte | Einstufung |
|---|---|
| unter 4 | leicht |
| 4 bis unter 7 | mittel |
| ab 7 | schwer |

Änderung ab **0,71 Punkten** gilt als spürbar. Quelle: Hoag et al., Laryngoscope 2010.
