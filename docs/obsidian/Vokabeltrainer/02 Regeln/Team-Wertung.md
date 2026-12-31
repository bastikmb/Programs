---
tags: [projekt/vokabeltrainer, typ/referenz, team]
aliases: [Teams, Team-Tabelle]
aktualisiert: 2026-12-31
---
# Team-Wertung

← [[Vokabeltrainer – Überblick]]

Jedes Profil wählt ein Lieblingsteam aus **36 Teams** (1. und 2. Bundesliga 2026/27, `TEAM_LIST`).

## Teampunkte
Grundlage sind die Saisonpunkte der Mitglieder. Seit 2027 läuft die Saison über das Kalenderjahr, siehe [[Saison-Tabelle]]. Zum Jahreswechsel startet also auch die Team-Tabelle bei 0.

`(Summe der Saisonpunkte aktiver Mitglieder + 2 × Ligadurchschnitt) / (aktive Mitglieder + 2)`

Die zwei „virtuellen Durchschnittsspieler“ (`TEAM_SHRINK_K = 2`) sorgen dafür, dass ein Team mit nur einem sehr guten Spieler nicht sofort oben steht. Große und kleine Teams werden so fair verglichen.

## Wochenziel
- Ziel: **150 richtige Antworten pro aktivem Mitglied** in der Woche (`TEAM_WEEK_GOAL_PER_MEMBER`).
- Wird es erreicht, bekommt **jedes aktive Mitglied +10 Saisonpunkte** (`TEAM_GOAL_BONUS`). Das hebt auch den Teamwert.

> [!note] Früher Median
> Bis zur Saison-Tabelle (Mitte Oktober 2026) war der Teamwert der Median der Mitglieder. Dabei zählte nur das mittlere Kind. Seitdem gilt der gedämpfte Durchschnitt oben.

## Teamwechsel
Höchstens alle **30 Tage** (`TEAM_CHANGE_COOLDOWN_DAYS`).

Siehe [[Saison-Tabelle]], [[Tabelle & Teams]].
