---
tags: [projekt/einkaufszettel, konzept, app]
status: Entwurf
aktualisiert: 2026-12-04
---

# App-Konzept

Zurück zu [[00 Einkaufszettel-Projekt]]. Das ausführliche Konzept mit Diagrammen steht im Konzeptdokument: https://claude.ai/code/artifact/471614e9-62f8-43ec-a2cc-953feb707bcd

Die App soll Bons ohne Upload automatisch einlesen und daraus Einkaufsmuster, Preisentwicklungen und konkrete Spartipps machen. Sie ist zuerst nur für mich gedacht, später eventuell für viele Nutzer.

## Kernfunktionen (MVP)

- **Automatischer Abruf:** REWE-eBons per Gmail, Lidl-Bons über den [[Lidl-Bon-Postbote|Lidl-Bon-Postboten]], der sie ebenfalls per Mail schickt. Upload als Rückfallweg.
- **Auslesen und Prüfen:** Positionen, Pfand, Rabatte, Bonus. Jede Bon-Summe wird geprüft, Kategorien werden zugeordnet.
- **Dashboard:** Ausgaben, Kategorien, Händler, Preisverlauf der Stammartikel
- **Spar-Assistent:** offenes Guthaben, nicht genutzte Coupons, Vorratskauf, günstigere Kette oder Eigenmarke
- **Hinweise:** in Stufe 1 beim Öffnen der App, Push erst ab Stufe 2

## Abrufwege

| Weg | Bewertung | Einsatz |
| --- | --- | --- |
| Gmail-Postfach (Gmail-API, nur Lesen) | stabil, offiziell | Standard |
| Lidl Plus über PC-Programm per Mail | inoffiziell, kann ausfallen | Stufe 1 |
| REWE per Login | keine öffentliche Schnittstelle bekannt | nicht geplant |
| Upload von PDF, ZIP oder JSON | immer möglich | Rückfallweg |

Bankdaten enthalten nur die Bon-Summe, keine Artikel. Sie taugen höchstens zum Abgleich.

## Technik

- **Stufe 1 (nur für mich), ohne Server:**
  - Web-App (PWA) im Browser bzw. auf dem Handy
  - Gmail-API mit Leserecht, PDFs per pdf.js im Browser lesen
  - Daten lokal in IndexedDB, Export als Datei, optional Sync über Google Drive
  - statisch gehostet, z. B. GitHub Pages. Kosten: keine.
  - Grenzen: neue Bons kommen erst beim Öffnen der App, kein Push
- **Stufe 2 (viele Nutzer):** Backend (z. B. FastAPI + Postgres), Login, Parser-Plugins je Händler, DSGVO-Konzept

## Roadmap

```mermaid
flowchart LR
  P0["Phase 0 · fertig<br/>Analyse, Dashboard"] -->|Daten verlässlich| P1["Phase 1 · MVP für mich<br/>Gmail-Abruf, Web-App, Spartipps"]
  P1 -->|läuft von selbst| P2["Phase 2 · Komfort<br/>Lidl, Hinweise, Budgets, Preisalarm"]
  P2 -->|3 Monate im Alltag bewährt| P3["Phase 3 · viele Nutzer<br/>Login, Server, DSGVO"]
```

## Offene Fragen

- [x] Kommen die REWE-eBons per Mail? Ja, in Gmail.
- [x] Wo läuft Stufe 1? Ohne Server, im Browser mit Gmail-API.
- [ ] Welche Händler nach REWE und Lidl?
- [ ] Budget-Funktion schon im MVP?

Alle Entscheidungen stehen unter [[Entscheidungen]].
