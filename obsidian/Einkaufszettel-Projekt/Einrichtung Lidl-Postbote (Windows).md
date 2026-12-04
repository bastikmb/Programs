---
tags: [projekt/einkaufszettel, lidl, einrichtung, checkliste]
status: bei Schritt 7
aktualisiert: 2026-12-04
---

# Einrichtung Lidl-Postbote (Windows)

Zurück zu [[00 Einkaufszettel-Projekt]]. Hintergrund: [[Lidl-Bon-Postbote]].

- **Programmordner:** `C:\Users\Admin\Documents\04_Programme\Claude Code Projekte\Lidl-postbote`
- **Python:** 3.14.0
- **Eingabeaufforderung öffnen:** im Explorer in die Adresszeile des Ordners `cmd` tippen, dann Enter

## Erledigt

- [x] Schritt 1–2: Eingabeaufforderung im Ordner öffnen, Python prüfen (3.14.0)
- [x] Schritt 3: Dateien vom Branch `lidl-postbote` als ZIP geladen
- [x] Schritt 4: Pakete installiert mit `python -m pip install "lidl-plus[auth]" "blinker<1.8" "setuptools<81"`
- [x] Schritt 5: `python test_postbote.py` → alle Prüfungen bestanden
- [x] Schritt 6: `config.ini` angelegt (`copy config.example.ini config.ini`)

## Offen

- [ ] **Schritt 7:** Gmail-App-Passwort anlegen unter https://myaccount.google.com/apppasswords (Bestätigung in zwei Schritten muss an sein), Name „Lidl-Postbote“
- [ ] **Schritt 8:** `notepad config.ini` → `refresh_token = x`, `adresse`, `app_passwort` eintragen, speichern
- [ ] **Schritt 9:** `python lidl_postbote.py --test-mail` → Testmail in Gmail prüfen, auch im Spam
- [ ] **Schritt 10:** `python token_holen.py` → Telefonnummer, Passwort, SMS-Code eingeben. Der Token landet in `config.ini`.
- [ ] **Schritt 11:** `python lidl_postbote.py --trocken` → Bons werden angezeigt, nichts gesendet
- [ ] **Schritt 12:** `python lidl_postbote.py --max 1` → einen Bon in Gmail prüfen (Betreff, Positionen, JSON-Anhang)
- [ ] **Schritt 13:** `python lidl_postbote.py --seit 2025-04-30` → erster vollständiger Lauf
- [ ] **Schritt 14:** Aufgabenplanung einrichten: täglich 20:00, Programm `pythonw.exe` (Pfad über `where pythonw`), Argument `lidl_postbote.py`, „Starten in“ = Programmordner, Haken bei „nach verpasstem Start ausführen“
- [ ] **Schritt 15:** Aufgabe einmal von Hand ausführen, `postbote.log` prüfen
- [ ] PR #2 nach `main` übernehmen

> [!tip] Aufgabenplanung
> Der Ordnerpfad enthält Leerzeichen. Im Feld „Starten in“ funktioniert er ohne Anführungszeichen. Steht der Pfad dagegen in „Argumente“, muss er in Anführungszeichen gesetzt werden.

> [!warning] Nie teilen
> `config.ini` enthält den Lidl-Token und das Gmail-App-Passwort. Fehlermeldungen nur ohne diese Werte weitergeben.
