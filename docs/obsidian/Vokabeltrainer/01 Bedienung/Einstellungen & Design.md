---
tags: [projekt/vokabeltrainer, typ/bedienung, design]
aliases: [Design, Einstellungen]
aktualisiert: 2026-12-05
---
# Einstellungen & Design

← [[Vokabeltrainer – Überblick]]

## Stadion-Design
Grüner Rasen, Kreidelinien, Anzeigetafel-Optik. Die Schrift ist **Baloo 2** (OFL-Lizenz, siehe `LICENSE-Baloo2-OFL.txt`).

## Tag / Flutlicht
- Automatisch nach Uhrzeit: von 7 bis 19 Uhr hell („Rasen“), sonst dunkel („Flutlicht“). Die Konstanten heißen `DAY_START_HOUR` und `NIGHT_START_HOUR`.
- 🌙/☀️ schaltet von Hand um. Das gilt nur **bis zum nächsten Umschaltzeitpunkt**, danach übernimmt wieder die Uhr. Gespeichert in `vocabDarkModeOverride` (`{dark, until}`).

![[10-start-flutlicht.png|250]]

## Schalter
| Einstellung | Standard | Speicher |
|---|---|---|
| Soundeffekte | an | `vocabSoundMuted` |
| Automatisch vorlesen | an | `vocabAutoSpeak` |
| Automatisch weiter nach richtiger Antwort | aus (1,5 s, mit Beispielsatz 3 s) | `vocabAutoAdvance` |
| Trainings-Lernrichtung | wie gelernt | Profilfeld `trainingDirection` |
| Emoji-Hilfe im Training | aus | Profilfeld `trainingEmojiHelp` |
| Online-Tabelle | teilnehmen (abwählbar) | Profilfeld `leaderboardOptOut` |

## Als App installieren
- iPhone: Safari → Teilen → „Zum Home-Bildschirm“.
- Android/Chrome: „App installieren“.

Icons und Manifest: [[Offline, PWA & Icons]]
