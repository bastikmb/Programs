---
tags: [vokabeltrainer, bedienung]
aliases: [Profile, Kader]
updated: 2026-12-04
---
# Profile & Kader

Auf einem Gerät können mehrere Spieler eigene **Profile** anlegen. Jedes Profil hat eigene Punkte, Lernkartei, Abzeichen und Statistik.

- **Anlegen:** Name (Spitzname, höchstens 24 Zeichen für die Tabelle), Lieblingsteam aus 36 Bundesliga-Teams (1. und 2. Liga 2026/27).
- **Anpassen:** Avatar und Farbe.
- **Daten sichern / wiederherstellen:** Export und Import aller Profile als Datei. So kommen die Daten auf ein neues Gerät.
- **Wechseln:** über „Profile“. Das aktive Profil steht in `vocabCurrentProfile`.
- **Tabelle:** Jedes Profil kann an der Online-Tabelle teilnehmen oder nicht. Steigt ein Profil aus oder wird gelöscht, entfernt die App auch den Online-Eintrag. Ist man offline, merkt sie sich das Löschen (`vocabPendingCloudDeletes`) und holt es nach.
- **Team wechseln:** höchstens alle 30 Tage (`TEAM_CHANGE_COOLDOWN_DAYS`), siehe [[Team-Wertung]].

Alle Daten liegen lokal im Browser, siehe [[Datenmodell (Profil)]]. Löscht man die Browserdaten, sind die Profile weg.
