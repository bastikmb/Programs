---
tags: [vokabeltrainer, bedienung, design]
aliases: [Design, Einstellungen]
updated: 2026-12-04
---
# Einstellungen & Design

## Stadion-Design
Grüner Rasen, Kreidelinien, Anzeigetafel-Optik. Die Schrift ist **Baloo 2** (OFL-Lizenz, siehe `LICENSE-Baloo2-OFL.txt`).

## Tag / Flutlicht
- Automatisch nach Uhrzeit: von 7 bis 19 Uhr hell („Rasen“), sonst dunkel („Flutlicht“). Die Konstanten heißen `DAY_START_HOUR` und `NIGHT_START_HOUR`.
- 🌙/☀️ schaltet von Hand um. Das gilt nur **bis zum nächsten Umschaltzeitpunkt**, danach übernimmt wieder die Uhr. Gespeichert in `vocabDarkModeOverride` (`{dark, until}`).

![[10-start-flutlicht.png|250]]

## Schalter
| Einstellung | Speicher |
|---|---|
| Ton aus | `vocabSoundMuted` |
| Automatisch vorlesen | `vocabAutoSpeak` |
| Automatisch weiter nach richtiger Antwort | `vocabAutoAdvance` |
| Emoji-Hilfe im Training | Profilfeld `trainingEmojiHelp` |

## Als App installieren
- iPhone: Safari → Teilen → „Zum Home-Bildschirm“.
- Android/Chrome: „App installieren“.

Icons und Manifest: [[Offline, PWA & Icons]]
