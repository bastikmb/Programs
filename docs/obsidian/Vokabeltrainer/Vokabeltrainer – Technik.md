---
tags: [projekt/vokabeltrainer, typ/technik]
aliases: [Vokabeltrainer Technik]
aktualisiert: 2026-12-04
---

# Vokabeltrainer – Technik

← [[Vokabeltrainer – Überblick]] · Deployment: [[Hosting & Deployment]]

## Dateien
| Datei | Inhalt |
|---|---|
| `lando_vocab_trainer_2.html` | komplette App in **einer Datei** (~16.600 Zeilen, ~1,7 MB, großteils eingebettete Bilder/Schrift), kein Build, kein Framework |
| `lando_vocab_trainer_2.webmanifest` | Name „Vokabeltrainer“, `standalone`, Hochformat, Themenfarbe `#1f7a3e` |
| `vokabeltrainer-icons/` | apple-touch-icon 180, favicon 32/48, icon-192, icon-512, maskable-512 |
| `LICENSE-Baloo2-OFL.txt` | SIL Open Font License der Schrift **Baloo 2** |

## Aufbau der Datei (ungefähre Zeilen)
| Zeilen | Abschnitt |
|---|---|
| 1–25 | Head: iOS/PWA-Meta, Icons, Manifest |
| 26–43 | `@font-face` Baloo 2 (eingebettet als woff2, keine Google-Anfrage) |
| 44–2450 | CSS mit Design-Tokens; „Stadion“-Look hell (Rasen) / dunkel (Flutlicht) |
| 2451–3112 | HTML der Screens (`screen-…`) |
| 3114–3240 | Firebase-SDK und Cloud-Tabelle |
| 3240–9157 | Daten: Logo, Cover, Sprach-Icons, `BOOKS` |
| 9158–9470 | Eigene Bücher, CSV, Profilschema, Speicher |
| 9472–9720 | Soundeffekte (Web Audio), Sprachausgabe |
| 9802–10500 | Serie, Rekorde, Tagesziel, Bonuskarten, Seiten-Sets, Saison/Cloud-Sync |
| 10502–11940 | Level, Avatare/Teams, Startseite, Trainings-Fenster, Formkurve |
| 11943–12510 | Abzeichen (`ACHIEVEMENTS`, Familien) |
| 12510–13300 | Runde bauen, Antwortprüfung, Vokabel-Index, fällige Wörter |
| 13300–13700 | Rundenauswertung, Leitner (`LEITNER_BOX_INTERVALS_DAYS`), Tageslog |
| 14421–15440 | Screens rendern, Vokabeln hinzufügen |
| 15439–15938 | Rundenlogik: `applyHint`, `checkAnswer`, `skipCurrentCard`, `revealSolution` |
| 15938–16460 | Event-Listener |
| 16460–16629 | Init (`APP_BUILD`, Hell/Dunkel nach Uhrzeit), Fehler-Overlay, Selbsttests |

Navigation über `switchScreen()`; je Screen ein `<div id="screen-…">`.

## Speicher (`localStorage`)
| Schlüssel | Inhalt |
|---|---|
| `vocabProfiles` | alle Profile `{name: profil}` |
| `vocabCurrentProfile` | aktives Profil |
| `vocabCustomBooks` | eigene Bücher |
| `vocabSoundMuted`, `vocabAutoSpeak`, `vocabAutoAdvance`, `vocabSplashSeen` | Schalter „1“/„0“ |
| `vocabDarkModeOverride` | manueller Hell/Dunkel-Wechsel `{dark, until}` |
| `vocabPendingCloudDeletes` | ausstehende Löschungen in der Online-Tabelle |

Ein Profil enthält u. a. `stats` (Punkte, Zeit, Zähler pro Wort und Richtung, Serie, Rekorde, Tagesziel, Abzeichen, Bonuskarten, **`wordSchedule`** = Leitner-Fach + Fälligkeit je Wort, Tageslog, Saisonwerte) sowie Avatar, Farbe, Team und Trainings-Einstellungen.

## Online-Funktionen
- **Firebase** (Firestore + anonyme Anmeldung) **nur** für Online- und Team-Tabelle. Lernfortschritt wird nicht synchronisiert.
- Ohne Internet funktioniert das Lernen normal; die Tabelle zeigt „keine Verbindung“.

> [!warning] Konfiguration
> Die Firebase-Projektkonfiguration steht im Code der Datei. Sie wird hier bewusst nicht wiederholt. Zugriffsrechte regeln die Firestore-Sicherheitsregeln (als Kommentar im Code dokumentiert).

## Audio
- **Soundeffekte** mit Web-Audio-Oszillatoren (keine Audiodateien).
- **Vorlesen** über Web Speech API: Englisch en-US, Französisch fr-FR, Latein la, Tagalog fil-PH (auf iPhones meist keine Tagalog-Stimme vorhanden).

## PWA / Offline
- Manifest und Icons vorhanden, **kein Service Worker**. Da alles in einer Datei steckt, läuft die App nach dem Laden weitgehend aus dem Browser-Cache.
- Version prüfen: `APP_BUILD` wird im Kader angezeigt.

Siehe auch: [[Vokabeltrainer – Lernmethode & Punkte]] · [[Arbeiten mit Claude Code]]
