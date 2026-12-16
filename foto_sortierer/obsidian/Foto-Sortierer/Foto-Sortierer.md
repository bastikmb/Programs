---
title: Foto-Sortierer
aliases: [Foto- & Video-Sortierer, Fotosortierer]
tags: [projekt, lando-system, python, werkzeug]
status: in Benutzung
erstellt: 2026-09-25
aktualisiert: 2026-10-03
sprache: Python 3 (nur Standardbibliothek)
plattformen: [Windows, macOS]
repository: https://github.com/bastikmb/Programs/tree/claude/photo-video-sorting-tool-yhhq8s/foto_sortierer
download: https://github.com/bastikmb/Programs/releases/tag/foto-sortierer-aktuell
---

# Foto-Sortierer

![[Foto-Sortierer Symbol.png|96]]

Desktop-Programm aus dem **Lando System**. Es sortiert Fotos und Videos vom iPhone nach ihrem **Aufnahmedatum** in vorbereitete Ordner nach **Jahr/Monat**, zum Beispiel `Z:\Tresor\02_Bilder\2022\05_Mai`.

> [!important] Grundregel
> **Fotos und Videos werden niemals gelöscht oder überschrieben.** Details in [[Sicherheitskonzept]].

![[Foto-Sortierer Oberfläche.png]]

## Auf einen Blick

| | |
|---|---|
| **Zweck** | iPhone-Importe automatisch in das Jahr/Monat-Archiv einsortieren |
| **Quelle** | Import-Ordner, z. B. `Z:\Tresor\02_Bilder\Einsortieren\Sebastian Handy` (mit Unterordnern wie `202205__`) |
| **Ziel** | Archiv mit Jahresordnern und Monatsordnern, z. B. `Z:\Tresor\02_Bilder\2022\05_Mai` |
| **Datum** | EXIF-Aufnahmedatum bzw. Video-Metadaten, siehe [[Funktionsweise]] |
| **Bedienung** | Programmfenster mit Vorschau, siehe [[Bedienung]] |
| **Download** | [Release „aktuelle Version“](https://github.com/bastikmb/Programs/releases/tag/foto-sortierer-aktuell): `.exe` für Windows, `.app` für Mac |
| **Quellcode** | `foto_sortierer/` im Repository `bastikmb/Programs`, Pull Request #1 |

## Notizen zum Projekt

- [[Bedienung]]: Programm starten, Ordner wählen, Optionen, Vorschau
- [[Funktionsweise]]: Datumserkennung, Erkennung der Zielordner, Ablauf eines Laufs
- [[Sicherheitskonzept]]: warum keine Daten verloren gehen können
- [[Build und Release]]: wie die `.exe` und die Mac-App entstehen und verteilt werden
- [[Technik]]: Aufbau des Codes, Tests, Abhängigkeiten
- [[Entwicklungsverlauf]]: Chronik, Entscheidungen, untersuchte Probleme

## Offene Punkte

- [ ] Pull Request #1 in `main` übernehmen (dann ist auch „Run workflow“ in GitHub Actions verfügbar)
- [ ] Erste feste Version taggen, z. B. `foto-sortierer-v1.0.0`
- [ ] Mac-Version auf einem älteren Intel-Mac ausprobieren (gebaut wird für Apple-Chips)
