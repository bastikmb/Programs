---
tags: [projekt/einkaufszettel, entscheidungen]
aktualisiert: 2026-12-04
---

# Entscheidungen

Zurück zu [[00 Einkaufszettel-Projekt]]. Die neuesten Entscheidungen stehen oben.

| Datum | Entscheidung | Begründung |
| --- | --- | --- |
| 2026-12-04 | Projekt-Doku als Obsidian-Notizen im Repo (`obsidian/Einkaufszettel-Projekt/`) | Claude hat keinen Zugriff auf den Vault. Das Repo ist überall verfügbar. |
| 2026-11-07 | `token_holen.py` statt `lidl-plus auth`, Pakete `blinker<1.8` und `setuptools<81` | `lidl-plus auth` stürzt unter Python 3.14 ab, `selenium-wire` braucht die älteren Pakete |
| 2026-11-07 | Offline-Selbsttest `test_postbote.py` und Testen in Stufen | Fehler lassen sich so eindeutig Gmail oder Lidl zuordnen |
| 2026-11-07 | Postbote per Pull Request #2 ins Repo, Branch `lidl-postbote` | Prüfen vor der Übernahme nach `main` |
| 2026-10-26 | Lidl-Abruf als PC-Programm, das jeden Bon per Mail an Gmail schickt | Wunsch: gleicher Weg wie bei den REWE-eBons. Kein Server nötig. |
| 2026-10-10 | App Stufe 1 ohne Server: Web-App mit Gmail-API, Daten lokal | eBons landen in Gmail. Keine Kosten, kein Betrieb. |
| 2026-10-10 | Postfach-Abruf als Standardweg | REWE-eBons kommen per Mail. Offizieller und stabiler Weg. |
| 2026-10-10 | App zuerst nur für mich, später eventuell für viele Nutzer | klein anfangen, im Alltag erproben |
| 2026-10-06 | Lidl-Bons über das Open-Source-Tool `lidl-plus` | In der App gibt es die Bons nur einzeln. Das Tool holt alle auf einmal. |
| 2026-10-06 | Ergebnis der Analyse als interaktives Dashboard | Muster und Sparpotenzial auf einen Blick, auch auf dem Handy |
