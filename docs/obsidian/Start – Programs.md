---
tags: [projekt/programs, typ/moc]
aliases: [Programs, Start]
aktualisiert: 2026-12-04
---

# Programs – Übersicht

Sammlung privater Web-Apps im GitHub-Repo **bastikmb/programs**, veröffentlicht über GitHub Pages. Die Apps sind für das iPhone gebaut und werden über Safari → Teilen → „Zum Home-Bildschirm“ wie eine App installiert.

| App | Zweck | Adresse | Einstieg |
|---|---|---|---|
| **Osler Tracker** | Nasenbluten bei Morbus Osler (HHT) erfassen und auswerten, PDF für den Arzt | https://bastikmb.github.io/Programs/osler/ | [[Osler Tracker – Überblick]] |
| **Vokabeltrainer** | Vokabeln tippen im Fußball-Look, Leitner-Wiederholung, Abzeichen, Online-Tabelle | https://bastikmb.github.io/Programs/lando_vocab_trainer_2.html | [[Vokabeltrainer – Überblick]] |

## Osler Tracker
- [[Osler Tracker – Überblick]]
- [[Osler Tracker – Bedienung]]
- [[Osler Tracker – Kategorien]]
- [[Osler Tracker – Auswertungen]]
- [[Osler Tracker – Technik]]
- [[Osler Tracker – Änderungshistorie]]

## Vokabeltrainer
Einstieg: [[Vokabeltrainer – Überblick]]
- **Bedienung:** [[Startbildschirm & Kacheln]] · [[Bücher & Seiten wählen]] · [[Lernrunde]] · [[Trainings-Session]] · [[Profile & Kader]] · [[Tabelle & Teams]] · [[Abzeichen-Seite]] · [[Einstellungen & Design]]
- **Regeln:** [[Punkte pro Runde]] · [[Lernkartei (Leitner)]] · [[Tagesziel, Serie & Flammen]] · [[Level]] · [[Saison-Tabelle]] · [[Team-Wertung]] · [[Bonuskarten]] · [[Rekorde]]
- **Abzeichen:** [[Abzeichen-Übersicht]]
- **Inhalte:** [[Bücher-Übersicht]] · [[Schulbücher]] · [[Erwachsenen-Bücher]] · [[Familie & Tagalog]] · [[Eigene Bücher]] · [[Datenregeln für Vokabeln]]
- **Technik:** [[Architektur]] · [[Datenmodell (Profil)]] · [[Antwortprüfung]] · [[Firebase & Leaderboard]] · [[Offline, PWA & Icons]] · [[Neues Buch einbauen]] · [[Tests]] · [[Deployment]]
- **Entscheidungen:** [[Grundsätze]] · [[Änderungsprotokoll]]

## Allgemein
- [[Hosting & Deployment]]
- [[Arbeiten mit Claude Code]]

## Aufbau des Repos

```
Programs/
├── README.md
├── .nojekyll                         GitHub Pages liefert Dateien unverändert aus
├── lando_vocab_trainer_2.html        Vokabeltrainer (eine Datei, ~1,7 MB)
├── lando_vocab_trainer_2.webmanifest
├── vokabeltrainer-icons/             App-Icons Vokabeltrainer
├── LICENSE-Baloo2-OFL.txt            Lizenz der Schrift Baloo 2
├── osler/                            Osler Tracker
│   ├── index.html                    komplette App (HTML, CSS, JS)
│   ├── manifest.webmanifest
│   ├── sw.js                         Service Worker (offline)
│   ├── icons/
│   └── vendor/                       jsPDF + AutoTable für den PDF-Bericht
├── nasenbluten/                      alte Adresse, leitet auf /osler/ weiter
└── docs/obsidian/                    diese Dokumentation
```

> [!tip] Diesen Ordner nutzen
> `docs/obsidian/` lässt sich in Obsidian direkt als Vault öffnen („Ordner als Vault öffnen“) oder in einen bestehenden Vault kopieren. Alle Notizen sind über Wikilinks verbunden.

> [!warning] Daten liegen nur auf dem Gerät
> Beide Apps speichern Daten im Browser-Speicher (`localStorage`) des jeweiligen Geräts. Regelmäßig die Backup-Funktion der jeweiligen App nutzen.
