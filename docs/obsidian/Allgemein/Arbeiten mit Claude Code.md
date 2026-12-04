---
tags: [projekt/programs, typ/anleitung]
aliases: [Workflow, Änderungen machen]
aktualisiert: 2026-12-04
---

# Arbeiten mit Claude Code

← [[Start – Programs]]

So wurden die Apps bisher weiterentwickelt (Claude Code in der Cloud mit Zugriff auf das Repo).

## Ablauf einer Änderung
1. **Wunsch formulieren**, z. B. „Bei Auslöser ‚Lachen‘ ergänzen“. Bei größeren Änderungen erst einen Plan erstellen lassen und Fragen beantworten.
2. Claude ändert die Datei(en) direkt auf `main`.
3. **Testen** im Container: lokaler Server + Playwright (Chromium), Screenshots, bei PDFs `pdftoppm`/`pdftotext`.
4. **Commit & Push** auf `main` → GitHub Pages veröffentlicht automatisch ([[Hosting & Deployment]]).

## Checkliste Osler Tracker
- [ ] Cache-Version in `osler/sw.js` erhöhen (`osler-vNN`)
- [ ] Stärke-Wert 0 beachten (falsy): `?? / != null / in INT` statt `||`
- [ ] Neue Auswertung über die gemeinsamen Funktionen (`period`, `chartBuckets`, `count…`), damit Verlauf und PDF gleich rechnen
- [ ] Neue Felder in Backup, Import, CSV und PDF berücksichtigen
- [ ] Hell **und** dunkel ansehen (Uhrzeit im Test fixieren)
- [ ] Doku hier aktualisieren ([[Osler Tracker – Änderungshistorie]])

## Checkliste Vokabeltrainer
- [ ] `APP_BUILD` anpassen
- [ ] Neue Bücher in `BOOKS`, Kapiteltitel in `PAGE_TITLES`
- [ ] Profilschema rückwärtskompatibel halten (Felder werden bei Bedarf ergänzt)
- [ ] Doku aktualisieren ([[Vokabeltrainer – Änderungshistorie]])

## Commit-Nachrichten
Deutsch, kurz, mit App-Präfix, z. B. `Osler Tracker: Auslöser "Lachen" ergänzen`.
