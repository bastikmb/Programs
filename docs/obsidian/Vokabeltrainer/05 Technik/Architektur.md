---
tags: [projekt/vokabeltrainer, typ/technik, code]
aliases: [Code-Aufbau, Architektur]
aktualisiert: 2026-12-05
---
# Architektur

← [[Vokabeltrainer – Überblick]]

Die ganze App ist **eine Datei**: `lando_vocab_trainer_2.html` mit rund 16.600 Zeilen. Es gibt kein Framework, keinen Build-Schritt und keine npm-Abhängigkeiten.

Daneben liegen im Repo:
- `lando_vocab_trainer_2.webmanifest` – Manifest für „App installieren“
- `vokabeltrainer-icons/` – App-Icons und Favicons
- `LICENSE-Baloo2-OFL.txt` – Lizenz der Schrift

## Aufbau der Datei
| Zeilen (ca.) | Inhalt |
|---|---|
| 1–43 | Kopf, Meta-Tags, Icons; Schrift **Baloo 2** als Base64-woff2 eingebettet |
| 44–2450 | CSS, darunter ab ~2166 das **Stadion-Design** (Rasen/Flutlicht) |
| 2452–3113 | HTML: alle Bildschirme als `<div id="screen-…" class="screen">` |
| 3114–3116 | Firebase-SDK 10.14.1 (compat) von gstatic |
| 3120 | **Cloud-Leaderboard-Konfiguration** und Firestore-Regeln als Kommentar |
| 3241 | **DATA SECTION**: `BOOK_COVERS` (Base64-JPEGs), `BOOKS` (alle Vokabeln) |
| 9159 | Eigene Bücher (`customBooks`) |
| 9332 / 9383 | `state` (Laufzeitzustand) und Speichern/Laden |
| 9473 / 9543 | Soundeffekte (Web Audio, synthetisch) und Vorlesen (Web Speech) |
| 9803 | Serie / Streak |
| 9931 / 9951 | Bonuskarten und Seiten-Set-Bonus |
| 10114 | **Saison-Wertung** (Tabelle und Teams) |
| 10503 | XP / Level |
| 10828 | Avatar und Farbthema |
| 11038 | Combo-Bonus |
| 11524 | Lernfortschritt-Bildschirm (Kalender), `PAGE_TITLES` bei ~11718 |
| 11944 | **ACHIEVEMENTS** und Familien |
| 13608 | Tagesprotokoll (`dailyLog`) |
| 14422 | Bildschirme rendern |
| 15072 | Wörter hinzufügen |
| 15440 | **Rundenlogik**: Prüfen, Tipp, Weiter |
| 15939 | Event-Handler |
| 16461 | Init, Hell/Dunkel nach Uhrzeit, `APP_BUILD` |
| 16568 | Globaler Fehler-Handler (Fehler-Overlay) |
| 16615 | `initApp()` und einfache `console.assert`-Tests |

Die Zeilennummern verschieben sich mit jedem neuen Buch. Am besten nach den Abschnittsüberschriften suchen (`/* ====`).

## Wichtige Funktionen
| Funktion | Aufgabe | Doku |
|---|---|---|
| `finalizeRoundAndUpdateProfile()` | Rundenende: Punkte, Boni, Kartei, Serie, Rekorde, Abzeichen | [[Punkte pro Runde]] |
| `checkAnswer()` / `answerMatches()` / `getAlternatives()` | Antwort prüfen | [[Antwortprüfung]] |
| `applyHint()` | Tipp, zählt `hintCount` | [[Lernrunde]] |
| `updateWordSchedule()` | Leitner-Fächer | [[Lernkartei (Leitner)]] |
| `evaluateDailyGoalAndStreak()` / `updateStreak()` | Tagesziel, Flammen, Joker | [[Tagesziel, Serie & Flammen]] |
| `getLevelInfo()` / `pointsForLevel()` | Level | [[Level]] |
| `buildSeasonPayload()` / `computeSeasonFromRow()` | Saisonpunkte | [[Saison-Tabelle]] |
| `recordRecentFirstTry()` / `seasonAccuracy()` | Genauigkeit mit Tageshöchststand | [[Saison-Tabelle]] |
| `doSyncProfileToLeaderboard()` | Upload in die Tabelle | [[Firebase & Leaderboard]] |
| `showTrainingPicker()` / `startDueReviewRound()` | Training | [[Trainings-Session]] |
| `checkAchievements()` | Abzeichen freischalten | [[Abzeichen-Übersicht]] |
| `schoolBookKeys()` / `formatPageLabel()` | Bücher und Seitennamen | [[Bücher-Übersicht]] |

## Prinzipien im Code
- Kommentare erklären das **Warum**, oft auf Deutsch.
- Neue Profilfelder werden beim Laden ergänzt (`ensure…`-Funktionen). Alte Profile laufen so ohne Migration weiter.
- Jede Änderung, die Punkte betrifft, gilt nur für die Zukunft, siehe [[Grundsätze]].
