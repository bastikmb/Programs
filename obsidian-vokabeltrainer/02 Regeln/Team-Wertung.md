---
tags: [vokabeltrainer, regeln, team]
aliases: [Teams, Team-Tabelle]
updated: 2026-12-04
---
# Team-Wertung

Jedes Profil wählt ein Lieblingsteam aus **36 Teams** (1. und 2. Bundesliga 2026/27, `TEAM_LIST`).

## Teampunkte
`(Summe der Saisonpunkte aktiver Mitglieder + 2 × Ligadurchschnitt) / (aktive Mitglieder + 2)`

Die zwei „virtuellen Durchschnittsspieler“ (`TEAM_SHRINK_K = 2`) sorgen dafür, dass ein Team mit nur einem sehr guten Spieler nicht sofort oben steht. Große und kleine Teams werden so fair verglichen.

## Wochenziel
- Ziel: **150 richtige Antworten pro aktivem Mitglied** in der Woche (`TEAM_WEEK_GOAL_PER_MEMBER`).
- Wird es erreicht, bekommt das Team **+10 Punkte je aktivem Mitglied** (`TEAM_GOAL_BONUS`).

## Teamwechsel
Höchstens alle **30 Tage** (`TEAM_CHANGE_COOLDOWN_DAYS`).

Siehe [[Saison-Tabelle]], [[Tabelle & Teams]].
