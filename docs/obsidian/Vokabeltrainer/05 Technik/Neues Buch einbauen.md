---
tags: [projekt/vokabeltrainer, typ/technik, anleitung]
aliases: [Buch hinzufügen, Neues Buch]
aktualisiert: 2026-12-05
---
# Neues Buch einbauen

← [[Vokabeltrainer – Überblick]]

Schritt für Schritt, so wie zuletzt bei Orange Line 1 und „Erneuerbare Energien“.

## 1. Vokabeln sammeln
- Schulbuch: Fotos des **Vokabelanhangs**. Die Seiten-IDs nach den Buchseiten benennen, z. B. `OrangeLine-233`.
- Erwachsenen-Buch: 12 Kapitel à 25 Einträge, Seiten-IDs `Name-01` … `Name-12`.
- Format und Regeln: [[Datenregeln für Vokabeln]]

## 2. Eintrag in `BOOKS`
```js
  en_xyz: {
    lang: "en",
    name: "Name des Buchs (Schulart)",
    cover: BOOK_COVERS.en_xyz,
    extra: true,      // nur für Nicht-Schulbücher
    // family: true,  // Gruppe „Für die ganze Familie“
    // lessons: true, // Kapitel in 5er-Lektionen teilen
    pages: {
      "Xyz-01": [
        {de:"…", foreign:"…", icon:"🔧", example:"…"},
      ],
    }
  },
```
Die Reihenfolge in `BOOKS` ist die Reihenfolge in der Buchauswahl. Schulbücher kommen vor die Erwachsenen-Bücher, `pontes` steht am Ende.

## 3. Cover
`BOOK_COVERS.en_xyz = "data:image/jpeg;base64,…"`. Das Bild hat etwa 300 × 410 Pixel und ist als JPEG komprimiert, damit die Datei klein bleibt.

## 4. Kapitelnamen (optional)
In `PAGE_TITLES` eintragen: `"Xyz-01": "1 · Grundlagen"`. Ohne Eintrag zeigt die App „Seite N“ (`formatPageLabel`).

## 5. Prüfen
- Keine doppelten deutschen Begriffe mit verschiedener Lösung, auch nicht über Bücher derselben Sprache.
- Keine leeren Felder, Klammern geschlossen.
- App starten, eine Runde im neuen Buch spielen, keine Fehler in der Konsole. Siehe [[Tests]].

## 6. Veröffentlichen
`APP_BUILD` hochzählen, dann committen und pushen, siehe [[Deployment]].

> [!tip] Schulbuch oder nicht?
> Ohne `extra` zählt das Buch als Schulbuch. Damit wird es Pflicht für das Abzeichen „Weltreisender“. Bereits vergebene Abzeichen bleiben trotzdem erhalten.
