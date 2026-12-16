---
tags: [projekt/foto-sortierer, sicherheit]
projekt: "[[Foto-Sortierer]]"
---

# Sicherheitskonzept

Gehört zu [[Foto-Sortierer]].

> [!important] Anforderung
> „Es dürfen niemals Dateien gelöscht werden.“ Das war die Kernvorgabe beim Start des Projekts.

## Regeln im Code

| Regel | Umsetzung |
|---|---|
| **Nie löschen** | Für Fotos und Videos gibt es keinen Löschbefehl. Einzige, ausdrücklich freigegebene Ausnahme: siehe [[#Geleerte Ordner entfernen]]. |
| **Nie überschreiben** | Kopien werden mit dem Dateimodus `x` (nur neu anlegen) geschrieben. Bei einem Namenskonflikt bekommt die neue Datei einen Zähler, z. B. `(1)`. |
| **Keine halben Dateien** | Kopie zuerst als `.NAME.kopie-laeuft`, Größe prüfen, erst dann umbenennen. Bricht etwas ab, bleibt höchstens diese Temp-Datei liegen. |
| **Verschieben ohne Risiko** | Nur per Umbenennen (`os.rename`) auf **demselben Laufwerk**. Dabei werden die Daten nicht neu geschrieben. Auf einem anderen Laufwerk wird **kopiert**, das Original bleibt. |
| **Vorher sehen** | Die „Vorschau“ zeigt jede geplante Aktion, ohne etwas zu verändern. |
| **Nachvollziehen** | Jeder echte Lauf schreibt ein CSV-Protokoll nach `Ziel\_Sortierprotokolle\`. |
| **Fehler stoppen nicht alles** | Ein Fehler bei einer Datei wird protokolliert, der Lauf geht weiter. |
| **Bestätigung** | Vor „Sortieren starten“ fragt eine Sicherheitsabfrage nach, mit Modus, Quelle, Ziel und ggf. Ordner-Entfernen. |

## Geleerte Ordner entfernen

Optionaler Haken, nur im Modus **Verschieben**, bei jedem Programmstart wieder **aus**.

- **Kandidaten** sind nur Ordner, aus denen *in diesem Lauf* etwas verschoben wurde, plus deren Elternordner bis unterhalb der Quelle.
- **Nie entfernt werden:**
  - der Quellordner selbst
  - der Zielordner und alles darin bzw. darüber
  - Ordner, die schon vorher leer waren
- Der Ordner wird ausschließlich mit `os.rmdir` entfernt. **Das Betriebssystem verweigert das bei jedem Ordner, der noch etwas enthält.**
- **Einzige Ausnahme (freigegeben am 2026-10-03):** Liegen im Ordner *nur noch* die Windows-Hilfsdateien `Thumbs.db` und/oder `desktop.ini`, werden diese vorher entfernt. Das ist auf genau diese beiden Namen begrenzt und wird doppelt geprüft. Eine schreibgeschützte `desktop.ini` wird dafür vorher beschreibbar gemacht.

> [!example] Wann ein Ordner stehen bleibt
> - Ein Foto war schon identisch im Ziel → übersprungen → es liegt noch in der Quelle.
> - Eine fremde Datei liegt im Ordner (z. B. `.docx`, `.txt`).
> - Verschieben über Laufwerksgrenzen → es wurde kopiert, das Original liegt noch da.
>
> Vorschau und Protokoll nennen jeweils den Grund („enthält noch: …“).

## Abgesichert durch Tests

- Vorschau verändert nichts
- Kopieren lässt die Quelle unverändert
- vorhandene Dateien werden nie überschrieben
- leere Ordner werden nur beim Verschieben entfernt
- Duplikate halten den Ordner am Leben
- Windows-Hilfsdateien werden nur bei gesetztem Haken mit entfernt

Mehr dazu in [[Technik#Tests]].
