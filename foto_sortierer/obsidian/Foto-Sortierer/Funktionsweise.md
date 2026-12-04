---
tags: [projekt/foto-sortierer, technik]
projekt: "[[Foto-Sortierer]]"
---

# Funktionsweise

Gehört zu [[Foto-Sortierer]].

## Ablauf eines Laufs

```mermaid
flowchart TD
    A[Quellordner rekursiv durchsuchen] --> B[Fotos/Videos zuerst, danach .AAE-Begleitdateien]
    B --> C{Aufnahmedatum ermitteln}
    C -->|gefunden| D[passenden Jahr/Monat-Ordner suchen]
    C -->|kein Datum, Option an| E[_Ohne Datum]
    D -->|fehlt| F[Monatsordner im vorhandenen Stil anlegen]
    D --> G{Datei mit gleichem Namen im Ziel?}
    F --> G
    E --> G
    G -->|nein| H[kopieren / verschieben]
    G -->|ja, gleicher Inhalt| I[überspringen: Duplikat]
    G -->|ja, anderer Inhalt| J["neuer Name: IMG_1234 (1).JPG"] --> H
    H --> K{Haken: geleerte Ordner entfernen?}
    I --> K
    K -->|ja| L[leere Quellordner entfernen]
    K -->|nein| M[CSV-Protokoll schreiben]
    L --> M
```

Die Vorschau durchläuft exakt denselben Weg, führt aber keine Aktion aus.

## Datumsermittlung

Die Quellen werden in dieser Reihenfolge geprüft. Die erste, die ein plausibles Datum liefert (Jahr 1990 bis nächstes Jahr), gewinnt.

| Rang | Quelle | Formate | Anzeige im Protokoll |
|---|---|---|---|
| 1 | **Metadaten** | JPG/JPEG (EXIF `DateTimeOriginal`), HEIC/HEIF (EXIF-Item über `iinf`/`iloc`), PNG (`eXIf`/XMP), TIF/DNG, MOV/MP4/M4V/3GP (Apple `creationdate` in Ortszeit, sonst `mvhd` in UTC → Ortszeit) | `Aufnahmedatum (Metadaten)` |
| 2 | **Dateiname** | z. B. `IMG-20240512-WA0001.jpg`, `2024-05-12 14.03.22.jpg` | `Dateiname` |
| 3 | **Änderungsdatum** | nur wenn „ohne Aufnahmedatum separat“ **aus** ist | `Änderungsdatum der Datei` |

Bei EXIF hat `DateTimeOriginal` Vorrang vor `DateTimeDigitized` und `DateTime`.

`.AAE`-Dateien (iPhone-Bearbeitungsinfos) bekommen das Datum des zugehörigen Fotos. `IMG_O1234.AAE` und `IMG_E1234.JPG` werden dabei `IMG_1234` zugeordnet.

> [!note] Unterstützte Endungen
> Bilder: jpg, jpeg, heic, heif, png, gif, tif, tiff, dng, webp, bmp
> Videos: mov, mp4, m4v, 3gp, avi, mkv, mts
> Begleitdateien: aae

## Zielordner-Erkennung

Das Programm nutzt die **vorhandenen** Ordner und erkennt den Monat an Zahl oder Name (deutsch oder englisch, ausgeschrieben oder abgekürzt).

| Struktur | Beispiel |
|---|---|
| Jahr / Monat (Zahl) | `2024\01`, `2024\1` |
| Jahr / Monat (Zahl + Name) | `2024\01_Januar`, `2024\01 - Januar`, `2024\01 Januar` |
| Jahr / Monatsname | `2024\Januar`, `2024\März`, `2024\Maerz` |
| Jahr / Jahr-Monat | `2024\2024-01` |
| flach | `2024-01` direkt im Ziel |

**Fehlt ein Monatsordner**, wird er im Stil der vorhandenen angelegt. Neben `01_Januar` entsteht also `06_Juni`, neben `2023-01` entsteht `2024-03`. Gibt es gar keine Vorlage, heißt der neue Ordner `JJJJ\MM`. Die Vorschau listet alle Ordner, die neu angelegt würden.

## Duplikate und Namenskonflikte

- Gleicher Name im Ziel **und** gleicher Inhalt (SHA-256) → **überspringen**. Beim Verschieben bleibt die Datei dann in der Quelle liegen.
- Gleicher Name, **anderer** Inhalt → neuer Name mit Zähler: `IMG_1234 (1).JPG`, `IMG_1234 (2).JPG` …
- Derselbe Lauf mehrfach hintereinander erzeugt deshalb keine Doppelten.

## Quell- und Zielordner ineinander

- Liegt das Ziel **innerhalb** der Quelle, wird es beim Durchsuchen übersprungen.
- Quelle und Ziel dürfen nicht identisch sein.
