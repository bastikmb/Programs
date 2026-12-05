---
tags: [projekt/vokabeltrainer, typ/entscheidung, grundsätze]
aliases: [Grundsätze, Regeln für Änderungen, Prinzipien]
aktualisiert: 2026-12-05
---
# Grundsätze

← [[Vokabeltrainer – Überblick]]

Diese Regeln gelten für **jede** Änderung an der App.

## 1. Punkte-Änderungen wirken nur in die Zukunft
> „Die ab jetzt geänderte Punktevergabe darf nicht zur Anpassung der aktuellen Punktestände der Spieler führen, sondern nur für die Zukunft wirken.“

- Bestehende `totalPoints`, Level, Rekorde und Abzeichen werden **nie** neu berechnet.
- Neue Regeln, z. B. [[Punkte pro Runde#Kennenlern-Schutz (neue Wörter)|Kennenlern-Schutz]] oder die Tipp-Regel, gelten ab der ersten Runde nach dem Update.
- Neue Abzeichen werden beim Laden rückwirkend geprüft („Retrofit“). Ausnahme sind Abzeichen, die nur echte neue Leistungen belohnen sollen (`RETROFIT_EXCLUDED_IDS`). Siehe [[Abzeichen-Übersicht]].

## 2. Einmal verdient bleibt verdient
Abzeichen, Bonuskarten und Rekorde werden nie entzogen, auch wenn sich Bedingungen ändern, z. B. ein neues Schulbuch.

## 3. Training senkt die Tabelle nie
Eine [[Trainings-Session]] darf die Tabellen-Genauigkeit nur heben. Allgemein: Am selben Tag sinkt die Genauigkeit nie. Eine schwächere Runde wirkt erst ab dem nächsten Tag. Siehe [[Saison-Tabelle]].

## 4. Fair für alle Altersstufen
- Kinder und Erwachsene spielen in derselben Tabelle. Deshalb zählen Fleiß (mit Wurzel gedämpft), Genauigkeit, Konstanz, Gelerntes und Abzeichen, nicht nur Masse.
- Feste Nenner (z. B. 129 Abzeichen) sorgen dafür, dass neue Inhalte niemandem Punkte wegnehmen.

## 5. Neue Wörter dürfen schwer sein
Beim ersten Kennenlernen kosten Fehler nichts. Bestraft wird nur Vergessen, nicht Nichtwissen.

## 6. Eine Datei, keine Abhängigkeiten
Alles steckt in einer HTML-Datei, damit sie überall läuft und einfach zu verteilen ist. Siehe [[Architektur]].

## 7. Datenschutz
- Die Daten bleiben auf dem Gerät. Online stehen nur Spitzname und Zahlen, die Anmeldung ist anonym. Siehe [[Firebase & Leaderboard]].
- In Doku und Repo stehen keine echten Namen von Kindern und keine E-Mail-Adressen.

## 8. Ablauf
Änderungen kommen auf einen eigenen Branch und werden getestet ([[Tests]]). `main` wird erst nach Freigabe aktualisiert. Siehe [[Deployment]].

## 9. Vokabeln ehrlich kennzeichnen
Die Listen sind nicht von Muttersprachlern geprüft. Das wird bei neuen Büchern immer dazugesagt.
