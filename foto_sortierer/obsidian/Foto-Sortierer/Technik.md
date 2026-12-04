---
tags: [projekt/foto-sortierer, technik, python]
projekt: "[[Foto-Sortierer]]"
---

# Technik

Gehört zu [[Foto-Sortierer]].

## Dateien im Repository

```
foto_sortierer/
├── foto_sortierer.py               # das ganze Programm (Logik, Oberfläche, Logo)
├── test_foto_sortierer.py          # Tests (unittest)
├── Foto-Sortierer starten.bat      # Start aus dem Quellcode, Windows
├── Foto-Sortierer starten.command  # Start aus dem Quellcode, macOS
├── README.md
├── build_assets/icon.ico, icon.png # Programmsymbol
├── docs/screenshot.png
└── obsidian/                       # diese Notizen
.github/workflows/foto-sortierer.yml  # Build & Release
```

- **Sprache:** Python ≥ 3.8, **nur Standardbibliothek**. Die Metadaten-Parser für EXIF, HEIC und QuickTime sind selbst geschrieben, es gibt keine Zusatzpakete wie Pillow.
- **Oberfläche:** Tkinter, eigenes Design mit selbst gezeichneten Knöpfen und Kästchen
- **Logo:** als Base64-PNG im Code eingebettet (`LANDO_LOGO_GROSS`, `LANDO_LOGO_ICON`), damit das Programm eine einzige Datei bleibt

## Aufbau von `foto_sortierer.py`

| Bereich | Wichtige Funktionen/Klassen |
|---|---|
| Datum | `ermittle_datum`, `metadaten_datum`, `_jpeg_datum`, `_heif_datum`, `_png_datum`, `_video_datum`, `_datum_aus_tiff`, `datum_aus_dateiname` |
| Zielordner | `ZielStruktur.ordner_fuer`, `monat_aus_ordnername`, `ordnername_nach_vorlage` |
| Dateioperationen | `_kopiere_ohne_ueberschreiben`, `_verschiebe_ohne_ueberschreiben`, `gleicher_inhalt` (SHA-256), `_entferne_windows_hilfsdatei` |
| Ablauf | `Sortierer.ausfuehren`, `_verarbeite`, `_leere_ordner_entfernen`, `_protokoll_schreiben` |
| Oberfläche | `starte_gui` (Klassen `Knopf`, `Haekchen`), `FARBEN`, `_schriften` |
| Kommandozeile | `main` |

### Oberfläche – Details

- **Farben:** dunkle Seitenleiste `#0F172A` passend zum silbernen Logo, Akzent `#2563EB`
- **Hohe Bildschirmskalierung (125/150/200 %):** Pixelmaße werden über `px()` mit der Tk-Skalierung umgerechnet, die Seitenleiste wächst mit ihrem Inhalt. Unter Windows ist DPI-Awareness aktiv.
- **Ohne Konsole:** In der `.exe` gibt es kein `sys.stdout`. `main()` leitet es dann nach `os.devnull` um.
- Die Arbeit läuft in einem eigenen Thread. Meldungen kommen über eine `queue` zurück in die Oberfläche.

## Tests

```bash
cd foto_sortierer
python -m unittest -v test_foto_sortierer.py
```

**20 Tests** in drei Gruppen. Die Testdateien (JPEG mit EXIF, HEIC, MOV) werden im Test selbst erzeugt.

| Gruppe | prüft |
|---|---|
| `DatumsTests` | JPEG, HEIC, MOV (mvhd und Apple-Ortszeit), Dateiname, Änderungsdatum |
| `OrdnerTests` | Monatserkennung, Namensvorlagen (`01 - Januar` → `03 - März`), Zielstruktur |
| `SortierTests` | Vorschau, Kopieren, Duplikate, nie überschreiben, Verschieben, Ziel in Quelle, iPhone-Ordner `202205__` mit gemischten Daten, leere Ordner, Windows-Hilfsdateien |

Die Tests laufen auch bei jedem Build auf Windows und macOS (siehe [[Build und Release]]).
