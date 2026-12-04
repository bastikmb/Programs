---
tags: [projekt/foto-sortierer, chronik]
projekt: "[[Foto-Sortierer]]"
---

# Entwicklungsverlauf

Gehört zu [[Foto-Sortierer]]. Entwickelt mit Claude Code, alle Änderungen im Pull Request #1 (`claude/photo-video-sorting-tool-yhhq8s`).

## Chronik

| Datum | Änderung | Commit |
|---|---|---|
| 2026-09-25 | Erste Version: Datumserkennung (EXIF/HEIC/MOV), Zielordner-Erkennung, Kopieren/Verschieben ohne Überschreiben, Vorschau, CSV-Protokoll, einfache Oberfläche, Kommandozeile, Tests | `1afcf1f` |
| 2026-10-03 | Modernes Design: dunkle Seitenleiste mit eingebettetem **Lando-Logo**, Karten, Kennzahlen, farbiges Protokoll | `9621731` |
| 2026-10-03 | Gelesenes **Aufnahmedatum** in jeder Protokollzeile, Regressionstest für iPhone-Ordner `202205__` | `33732d6` |
| 2026-10-03 | Darstellung bei **Windows-Skalierung** (150 %) repariert, eigenes skaliertes Kästchen | `f37fe7f` |
| 2026-10-03 | **Eigenständige Programme** (`.exe`, `.app`) per GitHub Actions, Programmsymbol | `64a9ea9` |
| 2026-10-03 | Option **geleerte Ordner entfernen** | `f28a955` |
| 2026-10-03 | `Thumbs.db` / `desktop.ini` dürfen dabei mit entfernt werden | `00979e8` |
| 2026-10-03 | Workflow startet auch bei Pull-Request-Änderungen, veröffentlicht das **Release mit festem Link** | `d31ed7e`, `1870837` |

## Entscheidungen

> [!info] Nur Standardbibliothek
> Keine Zusatzpakete. Damit startet das Programm aus dem Quellcode auf jedem Rechner mit Python, und die `.exe` bleibt klein. Dafür sind die Metadaten-Parser für EXIF, HEIC und QuickTime selbst geschrieben.

> [!info] Kopieren als Standard
> Verschieben nur auf ausdrückliche Wahl und nur per Umbenennen auf demselben Laufwerk. Über Laufwerksgrenzen wird kopiert, weil Verschieben dort „kopieren + Original löschen“ bedeuten würde.

> [!info] Ordner entfernen nur mit `os.rmdir`
> So kann das Entfernen technisch keine Datei mitnehmen. Die einzige Ausnahme sind `Thumbs.db` und `desktop.ini`, ausdrücklich vom Nutzer freigegeben.

> [!info] Logo eingebettet statt als Datei
> Das Programm bleibt eine einzige Datei. Das Logo stammt aus dem Vokabeltrainer (`lando_vocab_trainer_2.html`, Version mit nicht abgeschnittenem Schriftzug).

## Untersuchte Probleme

### „Alle Fotos landen in 2022/05_Mai“ (2026-10-03)

- **Beobachtung:** Die Vorschau sortierte alle Dateien aus `Sebastian Handy\202205__` nach `2022\05_Mai`, der Explorer zeigte aber Daten im August und September 2022.
- **Analyse:** Der Explorer zeigt das *Änderungsdatum*, also den Zeitpunkt des Kopierens vom iPhone. Das iPhone legt Fotos in Ordner nach Aufnahmemonat (`202205__` = Mai 2022). Ein Nachbau mit gemischten Aufnahmedaten wurde korrekt verteilt.
- **Ergebnis:** Kein Sortierfehler gefunden. Zur Kontrolle zeigt das Protokoll jetzt das gelesene Datum an. Ein späterer Lauf zeigte korrekt Oktober 2022 für `IMG_4306` ff.

### Seitenleiste abgeschnitten unter Windows (2026-10-03)

- **Ursache:** Bei 150 % Skalierung wuchsen die Schriften mit, die Seitenleiste behielt aber ihre feste Breite in Pixeln.
- **Lösung:** Pixelmaße mit der Tk-Skalierung umrechnen, die Seitenleiste wächst mit ihrem Inhalt. Getestet bei 100/150/200 %.

### GitHub-Workflow startete nicht (2026-10-03)

- Erst waren die Actions im Repository aus. Danach starteten Pushes von Claude Code trotzdem keine `push`-Läufe.
- **Lösung:** zusätzlicher Auslöser `pull_request`. Die Artefakte lassen sich aus der Claude-Umgebung nicht abholen, deshalb veröffentlicht der Workflow sie selbst als Release.
