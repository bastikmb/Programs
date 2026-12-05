---
tags: [projekt/programs, typ/technik]
aliases: [Deployment, GitHub Pages]
aktualisiert: 2026-12-04
---

# Hosting & Deployment

← [[Start – Programs]]

## GitHub Pages
- Repo: **bastikmb/programs**, Branch **`main`**.
- Jeder Push auf `main` wird automatisch veröffentlicht, meist nach 1–2 Minuten.
- `.nojekyll` sorgt dafür, dass alle Dateien unverändert ausgeliefert werden.

| Pfad | URL |
|---|---|
| Osler Tracker | https://bastikmb.github.io/Programs/osler/ |
| Vokabeltrainer | https://bastikmb.github.io/Programs/lando_vocab_trainer_2.html |
| alte Osler-Adresse | https://bastikmb.github.io/Programs/nasenbluten/ → Weiterleitung |

## Weiterleitung nasenbluten → osler
- `nasenbluten/index.html` leitet sofort auf `../osler/` weiter (inkl. Query und Hash).
- `nasenbluten/sw.js` ersetzt den alten Service Worker, löscht dessen Cache, meldet sich ab und lädt offene Fenster unter `/osler/` neu.
- Daten bleiben erhalten, weil `localStorage` an die Domain gebunden ist, nicht an den Pfad, und der Speicherschlüssel `nasenbluten_v1` unverändert blieb.

## Updates auf installierten Geräten
- **Osler Tracker:** Network-first Service Worker; neue Version beim nächsten Öffnen mit Internet. Bei jeder Änderung `CACHE` in `osler/sw.js` hochzählen ([[Osler Tracker – Technik#Service Worker (`osler/sw.js`)]]).
- **Vokabeltrainer:** kein Service Worker; Version per `APP_BUILD` im Kader prüfen.
- **App-Icon oder Name** ändern sich auf iOS erst nach Entfernen und erneutem Hinzufügen zum Home-Bildschirm (vorher Backup!).
