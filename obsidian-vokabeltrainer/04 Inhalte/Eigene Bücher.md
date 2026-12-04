---
tags: [vokabeltrainer, inhalte, eigene]
aliases: [Eigene Wörter, Custom Books]
updated: 2026-12-04
---
# Eigene Bücher

Nutzer können eigene Bücher, Seiten und Vokabeln anlegen, z. B. für den aktuellen Schultest.

- **Speicher:** `localStorage["vocabCustomBooks"]`, getrennt von den eingebauten `BOOKS`. Eingebaute Listen werden so nie überschrieben.
- **Aufbau:** `{ bookKey: { lang, name, pages: { pageId: [ {de, foreign, icon} ] }, archived } }`
- **Anlegen:** In der Buchauswahl ein neues Buch erstellen, dann eine Seite, dann Wörter (Bildschirm „➕ Neue Wörter“).
  - Felder: Deutsch, Fremdsprache, Icon (Emoji, optional)
  - **CSV-Import:** eine Zeile pro Wort, `Deutsch;Fremdsprache;Icon`
  - **Doppelte Wörter:** Die App warnt, wenn es das Wort im selben Buch schon gibt. Ein zweiter Klick fügt es trotzdem hinzu.
- **Archivieren** blendet ein Buch aus, ohne es zu löschen. Seiten lassen sich löschen.
- Eigene Bücher sind **gerätelokal**. Auf andere Geräte kommen sie über „Daten sichern / wiederherstellen“ ([[Profile & Kader]]).

Für die Eingabe gelten dieselben Regeln wie für eingebaute Bücher: [[Datenregeln für Vokabeln]].
