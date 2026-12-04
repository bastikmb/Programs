---
tags: [projekt/einkaufszettel, moc]
status: in Arbeit
aktualisiert: 2026-12-04
---

# Einkaufszettel-Projekt

Ziel des Projekts: digitale Kassenbons automatisch auswerten. Die Auswertung soll Einkaufsmuster zeigen, die Wirkung von Rabatten und Coupons messen und konkretes Sparpotenzial finden. Begonnen hat es mit einer einmaligen Analyse der REWE-eBons. Daraus soll eine eigene App werden, zuerst nur für mich.

> [!info] Wo stehe ich?
> Der [[Lidl-Bon-Postbote]] ist gebaut und wird gerade auf dem Windows-PC eingerichtet. Als Nächstes steht **Schritt 7** an: das Gmail-App-Passwort anlegen. Siehe [[Einrichtung Lidl-Postbote (Windows)]].

## Bausteine

| Baustein | Stand | Notiz |
| --- | --- | --- |
| REWE-Analyse (95 eBons) | fertig | [[REWE-Analyse 2025-26]] |
| Dashboard „Einkaufsbilanz REWE“ | fertig, nur REWE | [[Dashboard Einkaufsbilanz]] |
| App-Konzept | Entwurf fertig | [[App-Konzept]] |
| Lidl-Bon-Postbote (PC-Programm) | gebaut, PR #2 offen | [[Lidl-Bon-Postbote]] |
| Einrichtung des Postboten auf dem PC | bei Schritt 7 | [[Einrichtung Lidl-Postbote (Windows)]] |
| Lidl-Bons im Dashboard | offen | wartet auf den Postboten |
| App, Stufe 1 (Web-App ohne Server) | offen | [[App-Konzept]] |

## Nächste Schritte

- [ ] Postbote fertig einrichten, ab Schritt 7 ([[Einrichtung Lidl-Postbote (Windows)]])
- [ ] PR #2 nach `main` übernehmen, wenn der erste echte Lauf geklappt hat
- [ ] Lidl-Bons ins Dashboard aufnehmen: REWE und Lidl gemeinsam, Preisvergleich
- [ ] App Stufe 1 (MVP) bauen ([[App-Konzept]])
- [ ] Offenes Bonus-Guthaben bei REWE einlösen (30,95 € laut letztem Bon)

## Links

- Dashboard: https://claude.ai/artifact/6yicFrdF6paDcZ4Y3vLQzr
- Konzeptdokument: https://claude.ai/code/artifact/471614e9-62f8-43ec-a2cc-953feb707bcd
- Pull Request #2 (Postbote): https://github.com/bastikmb/Programs/pull/2
- Programmcode im Repo: `lidl-postbote/` (Branch `lidl-postbote`)
- Entscheidungen: [[Entscheidungen]]
