---
tags: [projekt/vokabeltrainer, typ/moc, moc]
aliases: [Vokabeltrainer, Lando Vokabeltrainer, Vokabeltrainer – Start]
aktualisiert: 2026-12-05
---
# ⚽ Vokabeltrainer – Überblick

← [[Start – Programs]]

Vokabeln lernen durch **Eintippen**, kindgerecht im **Fußball-Look** („Anpfiff!“, „Abpfiff!“, Kader, Bundesliga-Tabelle). Der Splash-Text lautet: *„Jeden Tag ein paar Wörter mehr – Damit die Kinder im Urlaub morgens auch mal Brötchen kaufen gehen können …“*. „Lando System“ ist das Logo der App.

Die ganze App ist **eine einzige HTML-Datei**. Sie läuft im Browser und lässt sich als App auf den Homescreen legen. Die Antwortsprache ist immer Deutsch. Fremdsprachen sind Englisch, Latein und Tagalog; Französisch ist angekündigt, aber noch deaktiviert.

- Online: https://bastikmb.github.io/Programs/lando_vocab_trainer_2.html
- Code: `lando_vocab_trainer_2.html` im Repo `bastikmb/Programs`
- Stand dieser Doku: Build `2026-12-05.1`

![[01-start.png|300]]

## Ablauf einer Lernrunde
```mermaid
flowchart LR
  A[Start / Anzeigetafel] -->|⚽ Anpfiff!| B[Sprache]
  B --> C[Buch & Seiten]
  C --> D[Aufstellung: Wörter abwählen]
  D --> E[Richtung]
  E --> F[Lernkarte]
  F --> G[Abpfiff! Ergebnis]
  A -->|▶️ wie zuletzt| F
  A -->|Training bereit| T[Trainings-Session-Fenster] --> F
```

## Zielgruppen
| Gruppe | Inhalte |
|---|---|
| Schule (Gymnasium) | Camden Town 5., 6. und 8. Klasse |
| Schule (Realschule) | Orange Line 1, 6. Klasse |
| Latein | Pontes (Gesamtband), Salve bis Lektion 7 |
| Familie | Tagalog „Familienbesuch“ |
| Erwachsene | 8 Berufs- und Themenbücher |
| Eigene | selbst angelegte Bücher und Seiten |

## Installation auf dem iPhone
1. Adresse in **Safari** öffnen → Teilen → **Zum Home-Bildschirm**.
2. Über das Icon (Rasen-Mittelkreis) starten.

> [!warning] Daten pro Gerät
> Der Fortschritt liegt im Browser-Speicher des Geräts. Home-Bildschirm-App und Safari haben **getrennte** Daten. Regelmäßig mit „⬇ Daten sichern“ eine Sicherung machen, siehe [[Profile & Kader]].

## Bedienung – was man in der App sieht
- [[Startbildschirm & Kacheln]]
- [[Bücher & Seiten wählen]]
- [[Lernrunde]] – Karte, Eingabe, Tipp, Lösung
- [[Trainings-Session]] – fällige Wörter wiederholen
- [[Profile & Kader]]
- [[Tabelle & Teams]]
- [[Abzeichen-Seite]]
- [[Einstellungen & Design]]

## Regeln – wie gerechnet wird
- [[Punkte pro Runde]]
- [[Lernkartei (Leitner)]]
- [[Tagesziel, Serie & Flammen]]
- [[Level]]
- [[Saison-Tabelle]]
- [[Team-Wertung]]
- [[Bonuskarten]]
- [[Rekorde]]

## Abzeichen
- [[Abzeichen-Übersicht]] – alle 134 Abzeichen mit Bedingungen

## Inhalte
- [[Bücher-Übersicht]] – alle 14 Bücher mit Zahlen
- [[Schulbücher]] · [[Erwachsenen-Bücher]] · [[Familie & Tagalog]] · [[Eigene Bücher]]
- [[Datenregeln für Vokabeln]]

## Technik
- [[Architektur]] · [[Datenmodell (Profil)]] · [[Antwortprüfung]]
- [[Firebase & Leaderboard]] · [[Offline, PWA & Icons]]
- [[Neues Buch einbauen]] · [[Tests]] · [[Deployment]]

## Entscheidungen
- [[Grundsätze]] – Regeln, die bei jeder Änderung gelten
- [[Änderungsprotokoll]] – alle Commits seit September 2026

Allgemein: [[Hosting & Deployment]] · [[Arbeiten mit Claude Code]]

> [!note] Hinweis zu den Vokabeln
> Die Vokabellisten wurden sorgfältig erstellt, aber **nicht von Muttersprachlern geprüft**. Fehler bitte melden und korrigieren, siehe [[Datenregeln für Vokabeln]].
