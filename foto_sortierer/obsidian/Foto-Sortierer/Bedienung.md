---
tags: [projekt/foto-sortierer, anleitung]
projekt: "[[Foto-Sortierer]]"
---

# Bedienung

Gehört zu [[Foto-Sortierer]].

## Starten

| Weg | So geht's |
|---|---|
| **Windows (empfohlen)** | `Foto-Sortierer.exe` aus dem [Release](https://github.com/bastikmb/Programs/releases/tag/foto-sortierer-aktuell) laden und doppelklicken. Kein Python nötig. |
| **Mac** | `Foto-Sortierer-macOS.zip` laden, entpacken, Rechtsklick auf die App → „Öffnen“ |
| **Aus dem Quellcode** | `Foto-Sortierer starten.bat` (Windows) oder `Foto-Sortierer starten.command` (Mac). Dafür muss Python 3.8+ installiert sein. |

> [!warning] Windows-Warnung beim ersten Start
> „Der Computer wurde durch Windows geschützt“ → **„Weitere Informationen“** → **„Trotzdem ausführen“**. Die Meldung kommt, weil das Programm nicht (kostenpflichtig) signiert ist.

## Ablauf

1. **Quelle** prüfen: Das Programm schlägt den Bilder-Ordner vor bzw. den zuletzt benutzten Ordner. Unterordner (z. B. `100APPLE`, `202205__`) werden mit durchsucht.
2. **Ziel** wählen: den Ordner, in dem die Jahresordner liegen, z. B. `Z:\Tresor\02_Bilder`.
3. **Vorgehen** festlegen (siehe unten).
4. **Vorschau** klicken. Dabei wird nichts verändert. Jede Zeile zeigt Datei → Zielordner und das gelesene Datum, z. B.
   `→ verschieben: IMG_4306.JPG -> 2022\10_Oktober\IMG_4306.JPG [19.10.2022 12:54 – Aufnahmedatum (Metadaten)]`
5. **Sortieren starten** und die Sicherheitsabfrage bestätigen.

Quelle, Ziel und die Option „ohne Aufnahmedatum“ merkt sich das Programm in `~/.foto_sortierer.json`.

## Optionen

| Option | Wirkung |
|---|---|
| **Kopieren** (Standard) | Originale bleiben im Quellordner. |
| **Verschieben** | Dateien werden verschoben, aber nur auf demselben Laufwerk (per Umbenennen). Auf einem anderen Laufwerk wird stattdessen kopiert. |
| **Dateien ohne Aufnahmedatum separat ablegen** | Solche Dateien landen in `_Ohne Datum` statt nach dem Änderungsdatum einsortiert zu werden. |
| **Geleerte Ordner nach dem Verschieben entfernen** | Nur im Modus „Verschieben“. Entfernt Ordner, die danach leer sind, siehe [[Sicherheitskonzept#Geleerte Ordner entfernen]]. Der Haken ist bei jedem Start wieder aus. |

## Anzeige während des Laufs

- **Kennzahlen:** Dateien, Abgelegt, Schon vorhanden, Fehler
- **Protokoll** in Farbe: grün = abgelegt, grau = übersprungen, rot = Fehler, blau = Hinweise
- **Abbrechen** erscheint nur, solange ein Lauf aktiv ist.
- Nach jedem echten Lauf liegt ein CSV-Protokoll in `Ziel\_Sortierprotokolle\` (lässt sich mit Excel öffnen).

## Kommandozeile

```bash
Foto-Sortierer.exe --quelle "Z:\Tresor\02_Bilder\Einsortieren" --ziel "Z:\Tresor\02_Bilder" --vorschau
python foto_sortierer.py --quelle QUELLE --ziel ZIEL --verschieben --leere-ordner-entfernen
```

| Parameter | Bedeutung |
|---|---|
| `--quelle` | Quellordner (Standard: Bilder-Ordner) |
| `--ziel` | Zielordner mit den Jahr/Monat-Ordnern |
| `--vorschau` | nur anzeigen, nichts verändern |
| `--verschieben` | verschieben statt kopieren |
| `--leere-ordner-entfernen` | nur mit `--verschieben` |
| `--ohne-datum-ordner` | Dateien ohne Aufnahmedatum nach `_Ohne Datum` |

Ohne Parameter öffnet sich das Programmfenster.

## Tipps

> [!tip] Datum im Explorer prüfen
> Der Explorer zeigt standardmäßig das **Änderungsdatum**, also meist den Zeitpunkt des Kopierens. Das **Aufnahmedatum** einblenden: Rechtsklick auf die Spaltenüberschrift → „Weitere …“ → „Aufnahmedatum“, für Videos zusätzlich „Medium erstellt“.

> [!tip] iPhone-Einstellung
> *Einstellungen → Fotos → Auf Mac oder PC übertragen → „Originale beibehalten“* lässt HEIC-Dateien samt Metadaten unverändert.
