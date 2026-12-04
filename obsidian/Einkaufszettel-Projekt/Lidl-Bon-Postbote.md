---
tags: [projekt/einkaufszettel, lidl, python, programm]
status: gebaut, Einrichtung läuft
aktualisiert: 2026-12-04
---

# Lidl-Bon-Postbote

Zurück zu [[00 Einkaufszettel-Projekt]]. Die Einrichtung ist abgehakt unter [[Einrichtung Lidl-Postbote (Windows)]].

Lidl-Bons gibt es nur in der Lidl-Plus-App, als Download jeweils einzeln. Der Postbote ist ein kleines Python-Programm auf dem PC. Er holt täglich neue Bons und schickt jeden als Mail an meine Gmail-Adresse. Die geplante App ([[App-Konzept]]) liest sie dort genauso wie die REWE-eBons.

```mermaid
flowchart LR
  L["Lidl-Plus-Konto"] -->|lidl-plus, täglich| P["Postbote auf dem PC"]
  P -->|Mail mit JSON-Anhang| G["Gmail"]
  R["REWE-eBons"] -->|Mail| G
  G -->|Gmail-API| A["Einkaufs-App"]
```

## Dateien

Im Repo unter `lidl-postbote/`, Branch `lidl-postbote`, PR #2: https://github.com/bastikmb/Programs/pull/2

| Datei | Zweck |
| --- | --- |
| `lidl_postbote.py` | das Programm |
| `token_holen.py` | holt einmalig den Lidl-Token und trägt ihn in `config.ini` ein |
| `test_postbote.py` | Selbsttest ohne Zugangsdaten, mit nachgebautem Lidl und Gmail |
| `config.example.ini` | Vorlage für `config.ini` |
| `ANLEITUNG.md` | Einrichtung Schritt für Schritt |

Lokal bleiben (per `.gitignore` ausgeschlossen): `config.ini` mit Token und App-Passwort, `state.json`, `postbote.log`.

## Aufruf

| Befehl | Wirkung |
| --- | --- |
| `python lidl_postbote.py` | neue Bons senden |
| `--trocken` | nur anzeigen, nichts senden |
| `--test-mail` | nur eine Testmail senden, Lidl wird nicht abgefragt |
| `--max N` | höchstens N Mails pro Lauf (Standard 40) |
| `--seit JJJJ-MM-TT` | ältere Bons ignorieren |

Mail-Betreff: „Lidl Plus Bon vom TT.MM.JJJJ – Betrag“. Damit findet die App die Mails über die Gmail-Suche.

## Verhalten

- `state.json` merkt sich die gesendeten Bon-IDs. Jeder Bon kommt nur einmal.
- Lidl gibt bei jeder Anmeldung einen **neuen Refresh-Token** aus. Das Programm speichert ihn sofort in `config.ini`, die Kommentare dort bleiben erhalten. Die Konfiguration darum nicht auf zwei Rechnern gleichzeitig nutzen.
- Höchstens 40 Mails pro Lauf, das schont das Gmail-Limit beim ersten Lauf mit vielen alten Bons.

## Besonderheiten mit Python 3.14 (Windows)

> [!note] Gelöst
> - `pip` ist nicht im PATH → `python -m pip install …` verwenden.
> - `selenium-wire` braucht ältere Hilfspakete: `python -m pip install "lidl-plus[auth]" "blinker<1.8" "setuptools<81"`.
> - `lidl-plus auth` stürzt unter Python 3.14 ab → stattdessen `python token_holen.py`.

## Grenzen

- `lidl-plus` ist inoffiziell und kann ausfallen, wenn Lidl seine App ändert.
- Der echte Abruf bei Lidl und der Versand über Gmail sind noch nicht getestet. Getestet ist nur mit nachgebauten Schnittstellen.
- Der PC muss ab und zu laufen. Verpasste Läufe holt die Aufgabenplanung nach.

## Fehlerhilfe

| Meldung | Lösung |
| --- | --- |
| „Abruf bei Lidl fehlgeschlagen“ | `python token_holen.py` erneut ausführen |
| „Gmail-Anmeldung fehlgeschlagen“ | App-Passwort prüfen, nicht das Google-Passwort |
| `No module named 'blinker._saferef'` / `'pkg_resources'` | Installation mit den beiden Zusätzen wiederholen |
| „Der Befehl pip … nicht gefunden“ | `python -m pip` verwenden |
