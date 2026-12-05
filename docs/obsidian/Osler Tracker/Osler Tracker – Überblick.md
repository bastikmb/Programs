---
tags: [projekt/osler, typ/ueberblick]
aliases: [Osler Tracker, Nasenbluten-Tagebuch]
aktualisiert: 2026-12-04
---

# Osler Tracker – Überblick

← [[Start – Programs]]

**Zweck:** Nasenbluten-Episoden bei Morbus Osler (HHT) in wenigen Sekunden erfassen, den Verlauf auswerten und für Arzttermine einen PDF-Bericht erzeugen.

- **Adresse:** https://bastikmb.github.io/Programs/osler/
- **Alte Adresse:** `…/Programs/nasenbluten/` leitet automatisch weiter (siehe [[Hosting & Deployment]])
- **Früherer Name:** Nasenbluten-Tagebuch (umbenannt am 22.10.2026)
- **Code:** `osler/index.html` (eine Datei), Details in [[Osler Tracker – Technik]]

## Installation auf dem iPhone
1. Adresse in **Safari** öffnen.
2. Teilen → **Zum Home-Bildschirm**.
3. App über das Icon starten (läuft dann ohne Browserleiste, auch offline).

> [!warning] Getrennter Speicher
> Die Home-Bildschirm-App und Safari haben auf iOS meist **getrennte Daten**. Immer über dasselbe Icon erfassen und regelmäßig ein Backup sichern ([[Osler Tracker – Bedienung#Daten sichern, exportieren, importieren|Backup]]).

## Funktionen auf einen Blick
- **Erfassen** in zwei Tipps: Dauer + Stärke, optional Details (Seite, Auslöser, Wie gestoppt, Notiz) → [[Osler Tracker – Bedienung]]
- **Verlauf** mit Kennzahlen der letzten 30 Tage, Balkendiagramm (3/6/12 Monate, Gesamt), Kalender, Auslöser, Seite links/rechts, Tageszeit → [[Osler Tracker – Auswertungen]]
- **Liste** aller Episoden nach Monaten, Bearbeiten/Löschen mit Rückgängig
- **ESS** (Epistaxis Severity Score) mit Verlauf und Einstufung leicht/mittel/schwer
- **Daten:** Backup (JSON), CSV für den Arzt, Import, **PDF-Bericht für den Arzt**
- **Design:** hell und freundlich (Petrol-Akzent), Farbschema nach Uhrzeit: hell 7–20 Uhr, sonst dunkel
- **Offline-fähig** durch Service Worker

## Bildschirme (Tab-Leiste unten)

| Tab | Inhalt |
|---|---|
| Erfassen | Wann, Dauer, Stärke, Details, Speichern; darunter „Diese Woche“ und „Letzte Episode“ |
| Verlauf | Kennzahlen, Diagramm, Kalender, Auslöser, Seite, Tageszeit |
| Liste | Episoden nach Monat, Daten-Karte (Backup, PDF, CSV, Import) |
| ESS | Score-Verlauf, neuer ESS-Fragebogen |

Siehe auch: [[Osler Tracker – Kategorien]] · [[Osler Tracker – Änderungshistorie]]

> [!note] Medizinischer Hinweis
> Die App sammelt selbst erfasste Daten zur Unterstützung des Arztgesprächs. Sie ersetzt keine ärztliche Beurteilung.
