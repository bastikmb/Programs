---
tags: [projekt/vokabeltrainer, typ/historie]
aliases: [Änderungsprotokoll, Changelog, Vokabeltrainer Changelog, Vokabeltrainer – Änderungshistorie]
aktualisiert: 2026-12-31
---

# Änderungsprotokoll

← [[Vokabeltrainer – Überblick]] · Grundsätze: [[Grundsätze]]

157 Commits vom 2026-09-20 bis 2026-11-23. Das Repo selbst beginnt mit `81b4e1c` (2025-11-02, nur README).

## Phasen
| Zeitraum | Phase | Inhalt |
|---|---|---|
| 2026-09-20 – 09-23 | Grundversion | Upload der App, Latein, Camden Town 6, Pontes, Beispielsätze, Tipp-Button, Fortschritt je Seite und Richtung |
| 2026-09-30 – 10-03 | iPhone & Optik | Safe-Area, Buchcover, Sprach-Icons, Splash-Screen, Lando-System-Logo, falsche Wörter erneut abfragen |
| 2026-10-05 – 10-09 | Motivation & Online | Sounds, Rekorde, Tagesziel, Abzeichen, **Bundesliga-Tabelle (Firebase)**, Team-Tabelle, Bonuskarten, Camden Town 8, Code-/UX-Analysen |
| 2026-10-10 – 10-13 | Feinschliff | Sprachausgabe, Seiten-Sets, neue Abzeichen, Kindgerechtheit, Nachbartasten-Tippfehler, Fortschritt pro Vokabel, App-Icon, eingebettete Schrift, Tagesziel 25 |
| 2026-10-15 – 10-17 | Stadion & Leitner | Stadion-Design (Rasen/Flutlicht), Hell/Dunkel nach Uhrzeit, Saison 28 Tage, **Trainings-Sessions à 20 Wörter** |
| 2026-10-27 – 11-09 | Neue Bücher | 8 Erwachsenenbücher, **Tagalog**, Orange Line 1, Kennenlern-Schutz, Genauigkeit in der Tabelle fairer |
| 2026-11-17 – 11-23 | Training | Emoji-Hilfe an/aus, scrollendes Trainings-Fenster, Tipp-Regel ab dem 2. Tipp |

Regeln im Detail: [[Punkte pro Runde]] · Bücher: [[Bücher-Übersicht]]

## Warum? Begründungen zu wichtigen Änderungen

- **Tipp-Regel: ab dem 2. Tipp bleibt das Wort in seinem Fach** (`b1388c6`): Mit 2 oder mehr Tipps ist ein Wort noch nicht sicher. Ein Tipp zählt weiter als gelernt (Wunsch des Nutzers). → [[Lernkartei (Leitner)]]
- **Trainings-Fenster: Inhalt scrollt, Knöpfe bleiben auf kleinen Bildschirmen sichtbar** (`bf56ccd`): Auf kleinen Handys waren die Knöpfe „Los“ nicht erreichbar. → [[Trainings-Session]]
- **Trainings-Session: Emoji-Hilfe an/aus im Auswahl-Fenster (Standard aus)** (`0787b27`): Ohne Bild muss man das Wort wirklich wissen. Standard aus, wählbar. → [[Trainings-Session]]
- **Trainings-Sessions senken die Tabellen-Genauigkeit nie** (`6f42e05`): Training soll belohnen, nie bestrafen. → [[Saison-Tabelle]]
- **Tabelle: Tageshöchststand der Genauigkeit, auch bei mehr als 10 Runden am Tag** (`7fcdaa9`): Bei mehr als 10 Runden am Tag rutschten gute Runden aus dem Schnitt. Deshalb wird der beste Tageswert gehalten.
- **Tabelle: schwächere Runde senkt Genauigkeit erst ab dem nächsten Tag** (`8c79518`): Wer viel spielt, soll in der Tabelle nicht sofort Punkte verlieren.
- **Kennenlern-Schutz für neue Wörter, neue Abzeichen-Familie Neuzugang** (`2a49027`): Neue Wörter darf man noch nicht können. Fehler beim ersten Kennenlernen kosten nichts. → [[Punkte pro Runde]]
- **Trainings-Session: Lernrichtung immer wählbar** (`91ec1f2`): → [[Trainings-Session]]
- **Trainings-Session: Bücher vorab priorisieren** (`406c16e`): → [[Trainings-Session]]
- **Tagalog: Lektionen à 5 Wörter, kurze Trainings-Sessions** (`5369061`): Eine neue Sprache für alle: kurze Häppchen. → [[Familie & Tagalog]]
- **Satz- und Sonderzeichen in den Lösungen vorausgefüllt** (`4513ddd`): Apostroph und Bindestrich sind auf Handys schwer zu tippen und führten zu unnötigen Fehlern. → [[Antwortprüfung]]

## Alle Commits
### 2026-09-20
- `11d42d1` Add files via upload

### 2026-09-21
- `1317320` Fix XSS/backup/CRUD gaps, add Latin language and iPad homescreen support
- `49ef4a8` Keep the on-screen keyboard open between vocab cards
- `af80ea7` Offer to replay the same round after finishing it
- `dc8d95b` Make the Prüfen button bigger and more prominent
- `2bca8ea` Show level-ups live during the round, not just on the summary screen
- `d4a7ff8` Fix stuck "Zurück" button on the stats screen
- `a40cdea` Add select-all/deselect-all buttons to the vocab pick screen
- `b0d9650` Show per-word correct/wrong history on the vocab pick screen
- `3ba69f6` Show which profile the stats screen belongs to

### 2026-09-22
- `051ce7d` Add Camden Town 6. Klasse book with Word Lists 2 & 3
- `dd23edc` Add Camden Town 6 Word Lists 1 & rest of Word List 2
- `5668f19` Add remaining Camden Town 6 Word List 1 pages (222-223)
- `34c23bb` Complete Camden Town 6 Word Lists: Themes 3-6
- `d3d4a82` Show the book's example sentence after the solution, double reveal pause
- `5a08e1b` Backfill example sentences for Camden Town 6, pages 222-241
- `7894d69` Backfill remaining example sentences (Themes 5-6), fix example not reaching cards
- `479ab7e` Neues Latein-Buch "Pontes (Gesamtband)" hinzufügen
- `482c53d` Sprachrichtungsauswahl dynamisch + Makronen bei Latein tippbar machen
- `18fa30e` Hilfstexte nach Antwort in eigenem Fenster statt Zeitautomatik
- `bc328b4` Tipp-Button: mehrere Buchstaben an zufälligen Positionen statt der Reihe nach
- `e6574e3` Seitenauswahl: Fortschritts-% korrekt über die ganze Seite berechnen
- `eb59198` Streak-Badge: eine Flamme pro Tag statt einer einzelnen Flamme
- `d8391b5` UX-Analyse-Fixes + einzeln anwählbare Buchseiten für alle Bücher

### 2026-09-23
- `a495870` Grammatik-Klammerhinweise wie "(no pl)" nicht mehr Teil der Antwort
- `1e7077d` Fortschrittsbalken je Buchseite, getrennt nach Lernrichtung
- `cb12d1e` Klammerinhalte generell optional statt nur bei erkannten Grammatikhinweisen
- `57002a2` Fix: Fortschrittsbalken zeigten bei bestehenden Profilen fälschlich 0%

### 2026-09-30
- `192fa06` Vokabel-Alternativen: Komma-getrennte Synonyme einzeln werten lassen

### 2026-10-02
- `358fd82` iPhone-Darstellung: Safe-Area, Input-Zoom und Autokorrektur fixen
- `23f715e` Vokabel-Alternativen: Suffix-Kurzschreibweisen und Mehrfachklammern fixen
- `a63fd50` UX-Fixes: Eingabefeld nach Fehler, doppelter Profilname, Schnellstart
- `0512580` Buchcover bei der Buchauswahl anzeigen
- `33eb777` Echte Camden-Town-5/6-Cover ergaenzen
- `36fc515` Pontes-Cover durch sauberere Version ersetzen
- `d55e637` Modernere, aufgeraeumtere und motivierendere Optik
- `eb30466` Farbige Sprach-Icons statt Flaggen-Emoji einbauen
- `ec1dce0` Hero-Banner fuer den Startbildschirm hinzufuegen
- `4d501ed` Eigenen Splash-Screen vor dem Startbildschirm einbauen
- `23ce9f8` Splash-Screen: persoenliche Zusatzzeile ergaenzen
- `0788043` Lando-System-Logo einbauen (Ecke auf jeder Seite + gross im Splash)
- `7da9446` Weiter/Zurück-Buttons in allen Ansichten am unteren Bildschirmrand sticky

### 2026-10-03
- `9527be5` Lando-System-Schriftzug auf dem Splash-Screen nicht mehr abgeschnitten
- `635fe17` Kleines Lando-Logo-Badge in der Bildschirmecke entfernen
- `f26b0f2` Falsch beantwortete Vokabeln innerhalb der Runde erneut abfragen

### 2026-10-05
- `b3178b6` Soundeffekte für richtige/falsche Antworten, Combo und Level-Up
- `15a50f9` Persönliche Bestleistungen (Rekorde) hinzufügen
- `91ff7ac` Tagesziel (Mini-Quest) hinzufügen: 15 richtige Wörter pro Tag
- `f17fa6a` Achievements/Abzeichen-System hinzufügen

### 2026-10-06
- `ebd0aca` Geräteübergreifende Vokabel-Bundesligatabelle hinzufügen

### 2026-10-07
- `d5b120b` Fortschrittsanzeige für gesperrte Abzeichen hinzufügen
- `60a7e57` Aktuellen Bundesliga-Tabellenplatz auf der Startseite anzeigen
- `5e00d1e` Profilauswahl auf eigenen Bildschirm auslagern, Startseite persönlich begrüßen
- `825bbde` Echte Firebase-Konfiguration eintragen
- `a89a39e` Abzeichen und Bestleistungen fließen in die Tabellenpunkte ein
- `a4d96c4` Abkürzungen wie sth/sb/jdm. als gleichwertig zur ausgeschriebenen Form werten

### 2026-10-08
- `c31189d` Team-Tabelle (Bundesliga 1+2) und Bonuskarten bei Flammen-Schwellen hinzugefügt
- `cff2d2d` Vokabel-Bundesligatabelle und Team-Tabelle auf einer Seite zusammengeführt
- `01113f8` Flammen nur noch bei Erreichen des Tagesziels vergeben
- `d48a3bf` Button auf Startseite zeigt "Profil wählen" statt "Profil erstellen", wenn schon Profile existieren
- `c706082` Vereinsnamen bei der Teamauswahl ausschreiben statt nur Kürzel zu zeigen
- `e26c1c8` Ausgewähltes Profil bleibt über App-Neustarts hinweg aktiv
- `8ca18b5` Startseite neu gestaltet: kompaktes Dashboard-Raster statt gestapelter Badges
- `d21cee1` Dashboard-Kacheln klickbar gemacht, Floating-Buttons entfernt, Sprachauswahl ausgelagert
- `e70c9f9` Weiter-Buttons wirklich am Bildschirmrand fixiert, Live-Punktestand während der Runde
- `9236ea5` Neues Buch „Camden Town 8. Klasse (Gymnasium)" mit echtem Cover hinzugefügt
- `c7d6a50` Vokabeln für „Camden Town 8. Klasse (Gymnasium)" ergänzt (Theme 1–5)

### 2026-10-09
- `6cc1d0f` Tabelle und Team-Tabelle in zwei eigene Screens getrennt; Ton-/Hell-Dunkel-Button nur noch auf dem Splashscreen
- `9eda701` Bonuskarten auf eigenen Screen ausgelagert statt Inline-Aufklappen
- `64e27f8` Tabellen-Kacheln aktualisieren sich automatisch, sobald die Verbindung steht
- `ded8ad6` Weiter-/Zurück-Buttons wirklich an den Bildschirmrand gepinnt
- `895da11` Camden Town 8: zwei Erklär-Einträge statt echter Vokabeln entfernt
- `0d1e84e` UX-Analyse (H1): Toten Navigations-Code entfernt
- `1ff439e` UX-Analyse (H2+H3): Dashboard-Kacheln tastaturzugänglich + visuell konsistent
- `1a4f48a` UX-Analyse (M1+M2): Verbindungs-Wording und Leerzustände vereinheitlicht
- `9e79c9e` UX-Analyse (M3+M4): Größere Vokabel-Toggle-Buttons, fehlende aria-labels ergänzt
- `c605f26` Punktebonus für neue fehlerfreie Runden + Flamme erfordert fehlerfreie Runde
- `5d304df` Sicherheitslücke und Statistik-Bug aus Code-Analyse behoben
- `ec9527a` Architektur-Refactoring aus Code-Analyse: Duplikate reduziert, große Funktionen aufgeteilt
- `dc43892` Performance- und Robustheits-Verbesserungen aus Code-Analyse
- `26a4e22` Stil-Aufräumarbeiten aus Code-Analyse (Niedrig-Priorität)
- `dc9221d` Vier ausgewählte Optimierungen aus der Spiel-/Lern-/Motivations-Bewertung umgesetzt

### 2026-10-10
- `406c7d3` Fleißbonus für die Tabellenplatzierung: +100/+50/+10 für die 3 Fleißigsten
- `d5ca352` Explorer-Bonus: belohnt Erkunden neuer Seiten-Sets in der Tabellenpunktzahl
- `575b581` Aussprache: Vokabeln per Sprachausgabe vorlesen (Web Speech API)
- `278f024` Automatische Sprachausgabe nach richtiger Antwort/Aufdecken
- `532a31a` Seiten-Sets nachträglich vervollständigen über schwierige Wörter
- `5392fce` Seiten-Sets über Wortfortschritt + Bonus für perfekte Runden
- `6ee5bce` Fix: Seiten-Set-Wortfortschritt pro Wort statt pro Richtungsbalken prüfen
- `6480b2c` Fix: Firestore-Regeln-Dokumentation um distinctPageSetsCompleted ergänzt
- `b6b1d21` Team-Tabellenpunkte: Median statt Durchschnitt der Mitgliederpunkte
- `2f0fdda` Fleißbonus fließt jetzt auch in die Team-Tabellenwertung ein
- `1a68fea` 13 neue Abzeichen: Fleiß, Können, Entdecker, Nachhaltigkeit, Team
- `d26069c` Neue Abzeichen rückwirkend für bereits aktive Profile freischalten
- `d06cc71` Kindgerechtheit: Texte/Buttons vergrößern, eigenes Bestätigungs-Overlay, Serie entschärfen, Rundenergebnis entschlacken
- `04e0550` Abzeichen-Beschreibungen kindgerechter formulieren
- `299d802` App-Design: Spacing/Typografie-Tokens, Farb-Drift-Fixes, Radius/Animations-Konsistenz, dezente Markenakzente

### 2026-10-11
- `040b5bb` Ursprüngliche Lernrichtung bei Wiederholungen beibehalten
- `1edcb9b` Grammatik-Erklärungen als "Deutsch"-Feld nur in lernbarer Richtung abfragen

### 2026-10-12
- `6c9dadc` Kaputten Vokabeleintrag "Lass uns .../Komm schon!" reparieren
- `a587527` Nachbartasten-Tippfehler erkennen: Hinweis + eigener Korrekturversuch, ohne Strafe
- `7f2c548` 9 Abzeichen-Titel ins Fußball-Thema umbenennen
- `9e83bc2` 10 neue Fußball-Abzeichen: Dribbelkönig, Weiße Weste, Elfmeterkönig, Pokaljäger, Flutlichtspiel, Libero, Sturmlauf, Grätsche, Aufholjagd, Wochenendprofi
- `500aec0` Abzeichen-Familien: 20 neue Stufen + gruppierte Anzeige mit Detail-Übersicht
- `91e7515` Hotfix: Absturz beim App-Start durch retrofitRetroactiveAchievements()
- `327d9ec` Quick-Fixes aus der Analyse: Punkte-Exploits, Lösungs-Overlay, Import, Umlaute, Fokus
- `7bc9a99` Fortschritt pro Vokabel statt pro deutschem Wort speichern
- `4e0fe2d` UX-Umbauten: Weiterlernen auf der Startseite, Auto-Weiter, Einstellungen
- `d52f414` Online-Tabelle: Austragen, Löschen eigener Einträge, weniger Lesezugriffe
- `5b61ad8` Kontraste, Barrierefreiheit und eingebettete Schrift statt Google Fonts
- `7321eab` Lernfortschritt-Screen: Serien, Flammen-Kalender, Antworten pro Tag
- `90af7f8` App-Icon für den Homescreen und Web-App-Manifest

### 2026-10-13
- `36b5450` Tagesziel 25, Level-Kurve 4x langsamer, höhere Abzeichen-Schwellen

### 2026-10-15
- `0937508` Antwortprüfung: Artikel optional, Synonyme zählen, Latein-Stolperfallen
- `b3c1fae` Wiederholungen belohnen: Doublesieger-Abzeichen, Bonus, Fächer-Übersicht
- `b1207a2` Abzeichen-Familien für fast alle Einzel-Abzeichen, neue Frühaufsteher-Familie
- `69e5744` Abzeichen überarbeitet: klare Begriffe, ein Maßstab pro Familie, Namen bereinigt
- `9b93f93` Abzeichen auf eigener Seite, Statistik ohne Abzeichen
- `3140fb6` Startseite im Stadion-Look (Mockup C): Anzeigetafel statt Kacheln
- `c3942fa` Stadion-Design: Rasen (hell) und Flutlicht (dunkel) auf allen Seiten
- `c705442` Tagesziel-Kachel als reine Anzeige, Hell/Dunkel nach Uhrzeit
- `aeb4fdf` Level-Kachel öffnet Level-Übersicht mit hervorgehobenem aktuellem Level
- `43b7b73` App-Symbol mit Fußball-Thema (Rasen-Mittelkreis)
- `9b2ffbd` Tabellen-Kachel: eigener Platz auch nach Neuinstallation
- `97c3258` Eigener Tabelleneintrag über Profil-Kennung erkennen, Versionsanzeige
- `886695b` Saison-Tabelle: Einzel- und Team-Wertung über die letzten 28 Tage

### 2026-10-17
- `602ce35` Training in Einheiten à 20 Wörter, neue sofort richtige Wörter starten in Fach 2
- `07d302d` Trainingseinheit in Trainings-Session umbenannt
- `8637526` Sprach-Plakette auf der Lernkarte (Deutsch → Englisch / Latein → Deutsch)

### 2026-10-27
- `4513ddd` Satz- und Sonderzeichen in den Lösungen vorausgefüllt
- `0ffda74` Neues Buch: Business English (Job) für Erwachsene
- `7eb9d27` Business English: ungenaue Übersetzungen korrigiert
- `9eb1bca` Neues Buch: USA-Reise für Erwachsene
- `08e7f54` Buchauswahl: gleich breite Kacheln, Schul- und Erwachsenenbücher getrennt
- `a1ae15e` Neues Buch: Engineering English (Maschinenbau) für Erwachsene
- `fd3e269` Neue Sprache Tagalog mit Buch "Familienbesuch"
- `5e82572` Sprachauswahl: Hinweistext nennt Tagalog
- `93f848b` Sprachauswahl: alle Sprach-Buttons gleich groß untereinander
- `5369061` Tagalog: Lektionen à 5 Wörter, kurze Trainings-Sessions

### 2026-10-29
- `406c16e` Trainings-Session: Bücher vorab priorisieren
- `cf7bac2` Trainings-Session ohne Hilfsbild auf der Lernkarte

### 2026-10-30
- `91ec1f2` Trainings-Session: Lernrichtung immer wählbar

### 2026-11-07
- `2a49027` Kennenlern-Schutz für neue Wörter, neue Abzeichen-Familie Neuzugang
- `2d67c5b` Neues Buch: Automotive & Sondermaschinenbau (Erwachsene)
- `02fcdee` Neues Buch: Phrasal Verbs im Job (Erwachsene)
- `ef8ac1f` Neues Buch: Projektmanagement & Agile (Erwachsene)
- `8802edd` Neues Buch: Technisch schreiben & False Friends (Erwachsene)

### 2026-11-08
- `8c79518` Tabelle: schwächere Runde senkt Genauigkeit erst ab dem nächsten Tag

### 2026-11-09
- `53bc6fe` Neues Buch: Erneuerbare Energien & E-Mobilität (Erwachsene)
- `7fcdaa9` Tabelle: Tageshöchststand der Genauigkeit, auch bei mehr als 10 Runden am Tag
- `6f42e05` Trainings-Sessions senken die Tabellen-Genauigkeit nie
- `b2e1c99` Neues Schulbuch: Orange Line 1 (Unit 6, Seiten 233–234)
- `c684c30` Orange Line 1: 6. Klasse (Realschule)
- `9d630ed` Orange Line 1: Seiten 235 und 236 ergänzt

### 2026-11-17
- `0787b27` Trainings-Session: Emoji-Hilfe an/aus im Auswahl-Fenster (Standard aus)

### 2026-11-19
- `bf56ccd` Trainings-Fenster: Inhalt scrollt, Knöpfe bleiben auf kleinen Bildschirmen sichtbar

### 2026-11-23
- `b1388c6` Tipp-Regel: ab dem 2. Tipp bleibt das Wort in seinem Fach

### 2026-12-05
- Ab dem 2. Tipp wird das Wort in derselben Runde noch einmal abgefragt  
  *Warum:* Wer viele Tipps braucht, soll das Wort direkt noch einmal selbst schreiben. Fach bleibt (kein Rückfall auf Fach 1).
### 2026-12-12
- Wörter mit 2 oder mehr Tipps stehen bei „Schwierige Wörter“  
  *Warum:* Sie sollen in der nächsten Runde („Schwierige üben“) noch einmal geübt werden. Fach, Punkte und Quote bleiben unberührt; echte Fehler unverändert.
### 2026-12-31
- Saison = Kalenderjahr: Am 1. Januar starten Tabelle und Team-Tabelle bei 0, die Punkte sammeln sich bis Silvester an  
  *Warum:* Wunsch nach einer echten Saison mit Neustart zum Jahreswechsel. Abzeichen-Sammlung wird mitgenommen; der 31.12.2026 bleibt unverändert.

## Dokumentation
- 2026-12-04: Obsidian-Vault für das Repo angelegt (`docs/obsidian/`).
- 2026-12-05: Ausführliche Vokabeltrainer-Doku (Bedienung, Regeln, Abzeichen, Inhalte, Technik, Grundsätze) eingegliedert.
