---
tags: [projekt/vokabeltrainer, typ/technik, deployment]
aliases: [Veröffentlichen, Vokabeltrainer Deployment]
aktualisiert: 2026-12-05
---
# Deployment

← [[Vokabeltrainer – Überblick]]

Die App läuft über **GitHub Pages** direkt aus dem `main`-Branch des Repos `bastikmb/Programs`:
https://bastikmb.github.io/Programs/lando_vocab_trainer_2.html

## Ablauf bei Änderungen
1. Neuen Branch von `origin/main` anlegen.
2. Änderung machen und `APP_BUILD` hochzählen (Format `JJJJ-MM-TT.n`). Die Version steht unten in der App („App-Version …“). So sieht man, ob ein Gerät schon die neue Version hat.
3. [[Tests]] laufen lassen.
4. Committen und den Branch pushen.
5. Nach Freigabe **fast-forward** auf `main`:
   ```bash
   git fetch -q origin main && git merge-base --is-ancestor origin/main <branch> && git push origin <branch>:main
   ```
   Der Check verhindert, dass fremde Commits auf `main` überschrieben werden.
6. GitHub Pages baut nach etwa 1 Minute neu. Auf dem Handy die App einmal schließen und neu öffnen.

## Mitlieferte Dateien
`lando_vocab_trainer_2.html`, `lando_vocab_trainer_2.webmanifest`, `vokabeltrainer-icons/`. Mehr ist nicht nötig, siehe [[Architektur]]. Allgemeines zu GitHub Pages im Repo: [[Hosting & Deployment]].

## Firebase
Regeln ändern sich selten. Wenn doch, den Regeltext aus dem Code-Kommentar in die Firebase-Konsole kopieren, siehe [[Firebase & Leaderboard]].
