---
tags: [projekt/foto-sortierer, build, github]
projekt: "[[Foto-Sortierer]]"
---

# Build und Release

Gehört zu [[Foto-Sortierer]].

## Ergebnis

| Datei | Plattform | Größe | Inhalt |
|---|---|---|---|
| `Foto-Sortierer.exe` | Windows | ca. 11 MB | eine Datei, enthält Python und Tk |
| `Foto-Sortierer-macOS.zip` | macOS (Apple-Chip) | ca. 11 MB | `Foto-Sortierer.app` |

**Fester Download-Link:** <https://github.com/bastikmb/Programs/releases/tag/foto-sortierer-aktuell>

> [!tip] Weitergeben
> Den **Link** verschicken, nicht die Datei. Gmail und Outlook blockieren `.exe`-Anhänge, auch innerhalb einer ZIP-Datei.

## Wie gebaut wird

Workflow: `.github/workflows/foto-sortierer.yml` (GitHub Actions)

```mermaid
flowchart LR
    T[Auslöser] --> W[Windows-Runner]
    T --> M[macOS-Runner]
    W --> W1[Tests] --> W2[PyInstaller --onefile] --> W3[Probestart] --> A[Artefakte]
    M --> M1[Tests] --> M2[PyInstaller .app] --> M3[Probestart] --> A
    A --> R[Release foto-sortierer-aktuell aktualisieren]
```

- **Werkzeug:** PyInstaller mit Python 3.12, Optionen `--onefile --windowed`, auf dem Mac `.app`-Bundle
- **Symbol:** `build_assets/icon.ico` (Windows) und `build_assets/icon.png` (Mac), aus dem Lando-Logo erzeugt
- **Probestart:** Das fertige Programm läuft einmal als Kommandozeilen-Vorschau über leere Ordner.

### Auslöser

| Ereignis | baut | veröffentlicht |
|---|---|---|
| Änderung am Pull Request | ✅ | Release „aktuelle Version“ |
| Push nach `main` | ✅ | Release „aktuelle Version“ |
| Manuell („Run workflow“, nur ab `main`) | ✅ | Release „aktuelle Version“ |
| Tag `foto-sortierer-v*` | ✅ | zusätzlich eigenes festes Release |
| Push auf andere Branches | ✅ | – |

> [!warning] Eigenheit
> Pushes, die Claude Code über seinen GitHub-Zugang macht, lösen in diesem Repository **keinen** `push`-Workflow aus. Änderungen am Pull Request (`pull_request`) dagegen schon. Deshalb reagiert der Workflow auch auf `pull_request`.

## Voraussetzungen im Repository

- *Settings → Actions → General → Actions permissions:* **Allow all actions and reusable workflows**
- *Workflow permissions:* **Read and write** (zum Anlegen des Releases)

## Bekannte Einschränkungen

- **Nicht signiert:** Windows SmartScreen und macOS Gatekeeper warnen beim ersten Start, siehe [[Bedienung#Starten]].
- **Mac:** Gebaut auf `macos-latest` (Apple-Chip). Auf Intel-Macs ungetestet.
- Eine Windows-`.exe` lässt sich nicht unter Linux bauen. Deshalb läuft der Build auf GitHub.
