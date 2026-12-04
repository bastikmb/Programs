---
tags: [vokabeltrainer, entscheidungen, changelog]
aliases: [Änderungsprotokoll, Changelog, Versionen]
updated: 2026-12-04
---
# Änderungsprotokoll

Aus `git log -- lando_vocab_trainer_2.html`, neueste zuerst. Die Begründungen stammen aus den Gesprächen zu den Änderungen.

> [!info] Vor dem 22.10.2026
> Die Datei kam mit dem ersten Commit vom 22.10.2026 ins Repo. Darin steckt schon alles, was vorher entstanden war: Stadion-Design, Profile, Leitner-Kartei, Serie und Flammen, Level, Abzeichen-Familien, Bonuskarten, Saison-Tabelle mit Teams und Trainings-Sessions. Diese Entwicklung ist nicht einzeln dokumentiert. Die Commit-Nachricht nennt ein anderes Projekt, weil mehrere Dateien zusammen eingecheckt wurden.

## 2026-11-23
- Tipp-Regel: ab dem 2. Tipp bleibt das Wort in seinem Fach (`b1388c6`)  
  *Warum:* Mit 2 oder mehr Tipps ist ein Wort noch nicht sicher. Ein Tipp zählt weiter als gelernt (Wunsch des Nutzers). → [[Lernkartei (Leitner)]]

## 2026-11-19
- Trainings-Fenster: Inhalt scrollt, Knöpfe bleiben auf kleinen Bildschirmen sichtbar (`bf56ccd`)  
  *Warum:* Auf kleinen Handys waren die Knöpfe „Los“ nicht erreichbar. → [[Trainings-Session]]

## 2026-11-17
- Trainings-Session: Emoji-Hilfe an/aus im Auswahl-Fenster (Standard aus) (`0787b27`)  
  *Warum:* Ohne Bild muss man das Wort wirklich wissen. Standard aus, wählbar. → [[Trainings-Session]]

## 2026-11-09
- Orange Line 1: Seiten 235 und 236 ergänzt (`9d630ed`)
- Orange Line 1: 6. Klasse (Realschule) (`c684c30`)
- Neues Schulbuch: Orange Line 1 (Unit 6, Seiten 233–234) (`b2e1c99`)
- Trainings-Sessions senken die Tabellen-Genauigkeit nie (`6f42e05`)  
  *Warum:* Training soll belohnen, nie bestrafen. → [[Saison-Tabelle]]
- Tabelle: Tageshöchststand der Genauigkeit, auch bei mehr als 10 Runden am Tag (`7fcdaa9`)  
  *Warum:* Bei mehr als 10 Runden am Tag rutschten gute Runden aus dem Schnitt. Deshalb wird der beste Tageswert gehalten.
- Neues Buch: Erneuerbare Energien & E-Mobilität (Erwachsene) (`53bc6fe`)

## 2026-11-08
- Tabelle: schwächere Runde senkt Genauigkeit erst ab dem nächsten Tag (`8c79518`)  
  *Warum:* Wer viel spielt, soll in der Tabelle nicht sofort Punkte verlieren.

## 2026-11-07
- Neues Buch: Technisch schreiben & False Friends (Erwachsene) (`8802edd`)
- Neues Buch: Projektmanagement & Agile (Erwachsene) (`ef8ac1f`)
- Neues Buch: Phrasal Verbs im Job (Erwachsene) (`02fcdee`)
- Neues Buch: Automotive & Sondermaschinenbau (Erwachsene) (`2d67c5b`)
- Kennenlern-Schutz für neue Wörter, neue Abzeichen-Familie Neuzugang (`2a49027`)  
  *Warum:* Neue Wörter darf man noch nicht können. Fehler beim ersten Kennenlernen kosten nichts. → [[Punkte pro Runde]]

## 2026-10-30
- Trainings-Session: Lernrichtung immer wählbar (`91ec1f2`)  
  *Warum:* → [[Trainings-Session]]

## 2026-10-29
- Trainings-Session ohne Hilfsbild auf der Lernkarte (`cf7bac2`)
- Trainings-Session: Bücher vorab priorisieren (`406c16e`)  
  *Warum:* → [[Trainings-Session]]

## 2026-10-27
- Tagalog: Lektionen à 5 Wörter, kurze Trainings-Sessions (`5369061`)  
  *Warum:* Eine neue Sprache für alle: kurze Häppchen. → [[Familie & Tagalog]]
- Sprachauswahl: alle Sprach-Buttons gleich groß untereinander (`93f848b`)
- Sprachauswahl: Hinweistext nennt Tagalog (`5e82572`)
- Neue Sprache Tagalog mit Buch "Familienbesuch" (`fd3e269`)
- Neues Buch: Engineering English (Maschinenbau) für Erwachsene (`a1ae15e`)
- Buchauswahl: gleich breite Kacheln, Schul- und Erwachsenenbücher getrennt (`08e7f54`)
- Neues Buch: USA-Reise für Erwachsene (`9eb1bca`)
- Business English: ungenaue Übersetzungen korrigiert (`7eb9d27`)
- Neues Buch: Business English (Job) für Erwachsene (`0ffda74`)
- Satz- und Sonderzeichen in den Lösungen vorausgefüllt (`4513ddd`)  
  *Warum:* Apostroph und Bindestrich sind auf Handys schwer zu tippen und führten zu unnötigen Fehlern. → [[Antwortprüfung]]

## 2026-10-22
- Vokabeltrainer ins Repo aufgenommen (Sammel-Commit) (`4fa6520`)

## 2026-12-04
- Diese Obsidian-Dokumentation angelegt.
