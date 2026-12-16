---
tags: [projekt/vokabeltrainer, typ/bedienung]
aliases: [Profile, Kader]
aktualisiert: 2026-12-05
---
# Profile & Kader

← [[Vokabeltrainer – Überblick]]

Auf einem Gerät können mehrere Spieler eigene **Profile** anlegen. Jedes Profil hat eigene Punkte, Lernkartei, Abzeichen und Statistik.

- **Anlegen:** Name (Spitzname, höchstens 24 Zeichen für die Tabelle), Lieblingsteam aus 36 Bundesliga-Teams (1. und 2. Liga 2026/27).
- **Anpassen:** Avatar (12 Emojis) und Farbe (Grün, Blau, Pink, Orange, Lila).
- **⬇ Daten sichern** lädt `vokabeltrainer-sicherung-JJJJ-MM-TT.json` herunter (Profile und eigene Bücher). **⬆ Daten wiederherstellen** liest die Datei ein; gleichnamige Profile werden dabei überschrieben. So kommen die Daten auch auf ein neues Gerät.
- Unten im Kader steht die App-Version (`APP_BUILD`).
- **Wechseln:** über „Profile“. Das aktive Profil steht in `vocabCurrentProfile`.
- **Tabelle:** Jedes Profil kann an der Online-Tabelle teilnehmen oder nicht. Steigt ein Profil aus oder wird gelöscht, entfernt die App auch den Online-Eintrag. Ist man offline, merkt sie sich das Löschen (`vocabPendingCloudDeletes`) und holt es nach.
- **Team wechseln:** höchstens alle 30 Tage (`TEAM_CHANGE_COOLDOWN_DAYS`), siehe [[Team-Wertung]].

Alle Daten liegen lokal im Browser, siehe [[Datenmodell (Profil)]]. Löscht man die Browserdaten, sind die Profile weg.
