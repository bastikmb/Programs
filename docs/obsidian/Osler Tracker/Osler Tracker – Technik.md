---
tags: [projekt/osler, typ/technik]
aliases: [Osler Technik]
aktualisiert: 2026-12-04
---

# Osler Tracker – Technik

← [[Osler Tracker – Überblick]] · Deployment: [[Hosting & Deployment]]

## Dateien
| Datei | Inhalt |
|---|---|
| `osler/index.html` | komplette App: HTML, CSS, JavaScript in einer Datei (~790 Zeilen), kein Build-Schritt, kein Framework |
| `osler/manifest.webmanifest` | Web-App-Manifest: Name „Osler Tracker“, `display: standalone`, Hochformat, Hintergrund `#f6f8f9` |
| `osler/sw.js` | Service Worker (Network-first) |
| `osler/icons/` | apple-touch-icon (180), favicon-32, icon-192, icon-512, icon-maskable-512 – weißer Grund, Petrol-Tropfen mit Balken |
| `osler/vendor/` | jsPDF 4.2.1 und jsPDF-AutoTable 5.0.9 (MIT, Lizenzen daneben) |
| `nasenbluten/` | Weiterleitung + Service Worker, der sich selbst abmeldet (siehe [[Hosting & Deployment#Weiterleitung nasenbluten → osler]]) |

## Aufbau von `index.html`
```mermaid
flowchart TD
  H[head: Meta, Manifest, Uhrzeit-Farbschema-Skript, CSS mit Design-Tokens] --> B[body: 4 Sections + Tab-Leiste]
  B --> E[Erfassen v-add]
  B --> V[Verlauf v-stats]
  B --> L[Liste v-list]
  B --> S[ESS v-ess]
  JS[Script] --> ST[store laden/speichern]
  JS --> F[Formular]
  JS --> AG[Auswertungsfunktionen]
  AG --> V
  AG --> PDF[buildReport → PDF]
  JS --> IO[Backup / CSV / Import]
```

Wichtige JavaScript-Abschnitte (Kommentare `/* ---------- … ---------- */`):
- **Helfer:** `iso`, `parse`, `monday`, `kw` (ISO-Kalenderwoche), `fmt1`, `daytimeFor`, `dayOf`, `stopList`/`normStop`
- **Speicher:** `load()`, `persist()`
- **Toast / Sheet:** `toast(msg, action, fn)`, `sheet(build)`
- **Formular:** `blankForm`, `paintForm`, Speichern, `startEdit`
- **Verlauf:** `renderStats`, `renderWeeks`, `renderCal`, `renderTrig`, `renderSide`, `renderTod`, `hbars`
- **Liste:** `renderList`, Detail-Sheet
- **Daten:** `deliver()` (Teilen-Dialog, sonst Download), Backup, CSV, Import (`parseCsv`)
- **PDF:** `loadPdfLibs()`, `buildReport(jsPDF, sel)`
- **ESS:** `ESSQ`, `essScore`, `band`, `renderEss`

### Gemeinsame Auswertungsfunktionen
Werden vom Bildschirm **und** vom PDF genutzt:

| Funktion | Liefert |
|---|---|
| `period(sel)` | Zeitraum zu `13`/`26`/`52`/`"all"`: Wochen, monatlich ja/nein, Startdatum |
| `chartBuckets(P, met)` | Balken pro Woche/Monat mit Aufteilung nach Stärke |
| `chartLabel(P, d, i)` | Achsenbeschriftung (KW, Monat, Jahr) |
| `countTriggers`, `countSides`, `countDaytimes`, `countStopped` | Verteilungen ab Startdatum |

## Datenmodell
`localStorage`-Schlüssel **`nasenbluten_v1`** (Name aus der Zeit vor der Umbenennung, bewusst beibehalten, damit keine Daten verloren gehen):

```json
{
  "episodes": [{
    "id": "lq3x…", "created": "2026-11-17T08:15:00.000Z",
    "date": "2026-11-17", "time": "08:15",
    "duration_min": 3, "intensity": 1,
    "side": "links", "triggers": ["Niesen"],
    "stopped": "Abdrücken, Abtupfen", "note": ""
  }],
  "ess": [{ "id": "…", "date": "2026-09-01", "score": 3.8, "answers": { "q1": 2 } }],
  "lastBackup": "2026-11-20T…",
  "patient": { "name": "", "dob": "" }
}
```

**Migrationen beim Laden** (`load()`):
- `stopped` wird normalisiert (Alias „Tamponade selbst“/„Ausstopfen“ → „Ausstopfen / Tamponade“).
- Ein früher gespeichertes Feld `daytime` wird entfernt; Tageszeit kommt nur noch aus `time`.

`intensity` 0 = Schmierblutung ist ein **falsy**-Wert – im Code daher `!= null`, `??` und `in INT` statt `||` verwenden.

## Service Worker (`osler/sw.js`)
- Network-first: online immer die neueste Version, offline die letzte Kopie aus dem Cache.
- Cache-Name `osler-vNN` – **bei jeder Änderung hochzählen**, damit installierte Apps die neue Version laden (Stand 04.12.2026: `osler-v24`).
- Vorab gecacht: `./`, `index.html`, Manifest, apple-touch-icon. Alles andere (auch `vendor/`) beim ersten Abruf.

## Farbschema & Design
- Design-Tokens als CSS-Variablen in `:root` (u. a. `--accent #0f7c7e` Petrol, `--i0…--i3` Stärke-Farben, `--h0…--h4` Kalender).
- Dunkles Set unter `:root[data-theme="dark"]`.
- Ein kleines Skript im `<head>` setzt `data-theme` nach **Uhrzeit** (hell 7–19:59, sonst dunkel), prüft jede Minute und beim Zurückkehren in die App; passt `theme-color` an.

## PDF-Erzeugung
- Bibliotheken werden beim Öffnen des PDF-Fensters per `<script>` nachgeladen (`loadPdfLibs`).
- `buildReport` zeichnet mit jsPDF (Helvetica; Umlaute, „–“, „·“ werden unterstützt, „−“ U+2212 nicht → normales „-“ verwenden).
- Tabellen mit `doc.autoTable`; Stärke-Farbstreifen über `didDrawCell` (Zeilen tragen die Stärke als Eigenschaft `k`, robust bei Seitenumbrüchen).
- Ausgabe als Blob → `deliver()` → Teilen-Dialog.

## Testen
Kein Test-Framework im Repo. Bewährt hat sich:
- lokaler Server: `python3 -m http.server 8765` im Repo-Ordner
- Playwright-Skripte (Chromium), die Testdaten in `localStorage` schreiben, Uhrzeit fixieren (`page.clock.setFixedTime`) und Texte/Screenshots prüfen
- PDF: Download abfangen, mit `pdftoppm`/`pdftotext` prüfen

Siehe [[Arbeiten mit Claude Code]].
