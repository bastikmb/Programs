---
tags: [projekt/vokabeltrainer, typ/referenz, generiert]
aliases: [Abzeichen, Badges, Achievements]
aktualisiert: 2026-12-05
---
# Abzeichen-Übersicht

← [[Vokabeltrainer – Überblick]]

Die App kennt **134 Abzeichen**. Diese Liste wurde direkt aus `ACHIEVEMENTS` und `ACHIEVEMENT_FAMILIES` im Code erzeugt (Stand Build `2026-11-23.1`).

- **Familien** fassen Stufen eines Themas zu einer Kachel zusammen (z. B. 5 Stufen „Torjäger“). Auf der [[Abzeichen-Seite]] sieht man je Familie die nächste Stufe und den Fortschritt.
- Freigeschaltet ist freigeschaltet: Abzeichen werden nie wieder entzogen, auch wenn sich eine Bedingung später ändert (z. B. ein neues Schulbuch bei „Weltreisender“).
- Beim Laden prüft die App rückwirkend, ob Abzeichen schon verdient sind („Retrofit“). Ausgenommen sind: `comeback_pause`, `newwords_100`, `newwords_1000`, `newwords_25`, `newwords_250`, `newwords_500` – diese gibt es nur für echte neue Leistungen ab ihrer Einführung.
- In die [[Saison-Tabelle]] gehen Abzeichen mit bis zu 100 Punkten ein (60 für neue in den letzten 28 Tagen, 40 für die Sammlung, fester Nenner 129).

## Familien

### 🔥 Serientäter-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🔥 Wochenform | Eine Lernserie von 7 Tagen erreicht | `streak_7` |
| 2 | 🌟 Monatsform | Eine Lernserie von 30 Tagen erreicht | `streak_30` |
| 3 | 💪 Formstark | Eine Lernserie von 60 Tagen erreicht | `streak_100` |
| 4 | 🎟️ Dauerkarte | Eine Lernserie von 100 Tagen erreicht | `streak_150` |
| 5 | 🐐 Vereinsikone | Eine Lernserie von 200 Tagen erreicht | `streak_200` |

### 🧤 Weiße-Weste-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🧤 Weiße Weste | Eine Runde mit 100 % auf Anhieb richtig (ab 8 Wörtern, ohne Tipp) | `clean_1` |
| 2 | 🔒 Zu-Null-Spiel | 5 Runden mit 100 % auf Anhieb richtig (ab 8 Wörtern, ohne Tipp) | `clean_5` |
| 3 | 🏯 Abwehrbollwerk | 15 Runden mit 100 % auf Anhieb richtig (ab 8 Wörtern, ohne Tipp) | `clean_15` |
| 4 | 💯 Fehlerlos | 30 Runden mit 100 % auf Anhieb richtig (ab 8 Wörtern, ohne Tipp) | `clean_30` |
| 5 | 🌟 Perfektionist | 60 Runden mit 100 % auf Anhieb richtig (ab 8 Wörtern, ohne Tipp) | `clean_60` |

### 🎩 Hattrick-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | ✌️ Doppelpack | 2 Runden in Folge mit 100 % auf Anhieb richtig | `cleanstreak_2` |
| 2 | 🎩 Hattrick | 3 Runden in Folge mit 100 % auf Anhieb richtig | `cleanstreak_3` |
| 3 | 🖐️ Fünferpack | 5 Runden in Folge mit 100 % auf Anhieb richtig | `cleanstreak_5` |
| 4 | 🎆 Torrausch | 8 Runden in Folge mit 100 % auf Anhieb richtig | `cleanstreak_8` |
| 5 | 🚀 Rekordserie | 12 Runden in Folge mit 100 % auf Anhieb richtig | `cleanstreak_12` |

### ⌛ 90-Minuten-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | ✅ Abpfiff | 5 Runden durchgespielt – nichts übersprungen oder aufgedeckt | `perfect_round` |
| 2 | 🕘 90 Minuten | 10 Runden durchgespielt – nichts übersprungen oder aufgedeckt | `perfect_5` |
| 3 | 📏 Volle Distanz | 25 Runden durchgespielt – nichts übersprungen oder aufgedeckt | `perfectionist` |
| 4 | 🧠 Mentalitätsmonster | 50 Runden durchgespielt – nichts übersprungen oder aufgedeckt | `perfect_25` |
| 5 | 🦿 Iron Man | 100 Runden durchgespielt – nichts übersprungen oder aufgedeckt | `perfect_50` |

### 🔋 Ohne-Auswechslung-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🔋 Durchspieler | 5 Runden in Folge durchgespielt – nichts übersprungen oder aufgedeckt | `perfect_streak_2` |
| 2 | 🫁 Ohne Auswechslung | 8 Runden in Folge durchgespielt – nichts übersprungen oder aufgedeckt | `hattrick` |
| 3 | 🐎 Pferdelunge | 12 Runden in Folge durchgespielt – nichts übersprungen oder aufgedeckt | `weisse_weste` |
| 4 | ⚙️ Unermüdlich | 20 Runden in Folge durchgespielt – nichts übersprungen oder aufgedeckt | `perfect_streak_10` |
| 5 | 🐉 Unaufhaltbar | 30 Runden in Folge durchgespielt – nichts übersprungen oder aufgedeckt | `perfect_streak_20` |

### 🧠 Gedächtnis-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🧠 Spielverständnis | 25 Wörter sicher gelernt (Fach 6) | `mastered_25` |
| 2 | 📖 Taktikfuchs | 100 Wörter sicher gelernt (Fach 6) | `mastered_100` |
| 3 | 🗂️ Spielintelligenz | 250 Wörter sicher gelernt (Fach 6) | `mastered_250` |
| 4 | 🎓 Fußballprofessor | 500 Wörter sicher gelernt (Fach 6) | `mastered_500` |
| 5 | 🦉 Trainerlegende | 1.000 Wörter sicher gelernt (Fach 6) | `mastered_1000` |

### 🆕 Neuzugang-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🆕 Neuzugang | 25 neue Wörter kennengelernt | `newwords_25` |
| 2 | 🔄 Transferkönig | 100 neue Wörter kennengelernt | `newwords_100` |
| 3 | 📋 Kaderplaner | 250 neue Wörter kennengelernt | `newwords_250` |
| 4 | 🔭 Scout-Legende | 500 neue Wörter kennengelernt | `newwords_500` |
| 5 | 🏭 Talentschmiede | 1.000 neue Wörter kennengelernt | `newwords_1000` |

### 👑 Krönung-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🏆 Meisterschale | Jedes Wort eines Buches sicher gelernt (Fach 6) | `full_book_mastery` |
| 2 | 🏅 Ballon d'Or | Jedes Wort in allen Büchern einer Sprache sicher gelernt (Fach 6) | `ballon_dor` |

### 🏅 Meisterschafts-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🧢 Startaufstellung | 5 verschiedene Seiten-Auswahlen komplett durchgespielt | `pages_3` |
| 2 | 🔀 Seitenwechsel | 10 verschiedene Seiten-Auswahlen komplett durchgespielt | `globetrotter` |
| 3 | ⏱️ Einsatzzeiten-König | 25 verschiedene Seiten-Auswahlen komplett durchgespielt | `pages_25` |
| 4 | 📒 Saisonbilanz | 50 verschiedene Seiten-Auswahlen komplett durchgespielt | `pages_50` |
| 5 | 🥇 Tabellenführer | 100 verschiedene Seiten-Auswahlen komplett durchgespielt | `pages_100` |

### 🏆 Doublesieger-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🔁 Rückspiel | 5 Trainings-Sessions abgeschlossen | `review_5` |
| 2 | 🏆 Doublesieger | 25 Trainings-Sessions abgeschlossen | `review_25` |
| 3 | 🥇 Triplesieger | 50 Trainings-Sessions abgeschlossen | `review_50` |
| 4 | 🛡️ Serienmeister | 100 Trainings-Sessions abgeschlossen | `review_100` |
| 5 | ⭐ Rekordmeister | 250 Trainings-Sessions abgeschlossen | `review_250` |

### ⬆️ Level-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🌱 Talent | Level 5 erreicht | `level_3` |
| 2 | 🚀 Aufsteiger | Level 10 erreicht | `level_5` |
| 3 | 🏆 Nationalspieler | Level 15 erreicht | `level_10` |
| 4 | ⭐ Weltklasse | Level 20 erreicht | `level_15` |
| 5 | 👑 Legendenstatus | Level 30 erreicht | `level_20` |

### 🗓️ Spieltage-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🥇 Newcomer | 5 Runden abgeschlossen | `first_round` |
| 2 | ⚽ Stammkraft | 25 Runden abgeschlossen | `rounds_25` |
| 3 | 🔥 Dauerbrenner | 100 Runden abgeschlossen | `rounds_100` |
| 4 | 🧡 Vereinstreue | 250 Runden abgeschlossen | `rounds_250` |
| 5 | 🎗️ Ehrenspielführer | 500 Runden abgeschlossen | `rounds_500` |

### 🥅 Torjäger-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 💯 Torriecher | 150 richtige Antworten insgesamt | `correct_100` |
| 2 | 👟 Knipser | 500 richtige Antworten insgesamt | `correct_500` |
| 3 | ⚽ Torjäger | 1.000 richtige Antworten insgesamt | `correct_1000` |
| 4 | 🎯 Goalgetter | 2.500 richtige Antworten insgesamt | `correct_2500` |
| 5 | 👑 Torschützenkönig | 5.000 richtige Antworten insgesamt | `correct_5000` |

### 📋 Startelf-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 📋 Startelf-Spieler | Das Tagesziel an 5 verschiedenen Tagen erreicht | `daily_goal_hit` |
| 2 | 💪 Leistungsträger | Das Tagesziel an 15 verschiedenen Tagen erreicht | `goal_days_15` |
| 3 | 🌟 Führungsspieler | Das Tagesziel an 30 verschiedenen Tagen erreicht | `goal_days_30` |
| 4 | 🫡 Kapitän | Das Tagesziel an 75 verschiedenen Tagen erreicht | `goal_days_75` |
| 5 | 🏛️ Vereinslegende | Das Tagesziel an 150 verschiedenen Tagen erreicht | `goal_days_150` |

### 🔄 Libero-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🔄 Libero | In beiden Richtungen je 50 Wörter richtig beantwortet | `libero` |
| 2 | ↔️ Allrounder | In beiden Richtungen je 150 Wörter richtig beantwortet | `libero_150` |
| 3 | 🧭 Spielgestalter | In beiden Richtungen je 300 Wörter richtig beantwortet | `libero_300` |
| 4 | 🕹️ Strippenzieher | In beiden Richtungen je 600 Wörter richtig beantwortet | `libero_600` |
| 5 | 🌐 Libero-Legende | In beiden Richtungen je 1.000 Wörter richtig beantwortet | `libero_1000` |

### 🔁 Nachholspiel-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🔁 Nachholspiel | 20 schwierige Wörter später doch noch richtig hinbekommen | `catchup_pro` |
| 2 | 🏆 Pokalfight | 50 schwierige Wörter später doch noch richtig hinbekommen | `catchup_50` |
| 3 | 🔂 Wiederholungsspiel | 100 schwierige Wörter später doch noch richtig hinbekommen | `catchup_100` |
| 4 | ⏱️ Verlängerung | 250 schwierige Wörter später doch noch richtig hinbekommen | `catchup_250` |
| 5 | 😱 Elfmeterkrimi | 500 schwierige Wörter später doch noch richtig hinbekommen | `catchup_500` |

### 💪 Comeback-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 💪 Comeback | Ein schwieriges Wort (3+ Fehler) endlich auf Anhieb gemeistert | `comeback_word` |
| 2 | 🧸 Stehaufmännchen | 5 schwierige Wörter endlich auf Anhieb gemeistert | `comeback_5` |
| 3 | 🦅 Phönix | 15 schwierige Wörter endlich auf Anhieb gemeistert | `comeback_15` |
| 4 | 🔙 Rückkehrer | 30 schwierige Wörter endlich auf Anhieb gemeistert | `comeback_30` |
| 5 | 🤴 Comeback-König | 60 schwierige Wörter endlich auf Anhieb gemeistert | `comeback_60` |

### 🪄 Dribbelkönig-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🌀 Dribbelkönig | 5 Runden ohne Tipp und ohne „Lösung zeigen“ geschafft | `dribbelkoenig` |
| 2 | 🪄 Ballzauberer | 15 Runden ohne Tipp und ohne „Lösung zeigen“ geschafft | `hintfree_15` |
| 3 | 🃏 Trickser | 30 Runden ohne Tipp und ohne „Lösung zeigen“ geschafft | `hintfree_30` |
| 4 | 🧵 Filigrantechniker | 60 Runden ohne Tipp und ohne „Lösung zeigen“ geschafft | `hintfree_60` |
| 5 | 🏙️ Straßenfußballer | 100 Runden ohne Tipp und ohne „Lösung zeigen“ geschafft | `hintfree_100` |

### 🌪️ Sturmlauf-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🌪️ Sturmlauf | In 5 Runden eine 15er-Combo geschafft | `sturmlauf` |
| 2 | 🪽 Flügelflitzer | In 15 Runden eine 15er-Combo geschafft | `combo_rounds_15` |
| 3 | ↩️ Konterkönig | In 30 Runden eine 15er-Combo geschafft | `combo_rounds_30` |
| 4 | 💨 Offensivwirbel | In 60 Runden eine 15er-Combo geschafft | `combo_rounds_60` |
| 5 | 🌋 Sturmlegende | In 100 Runden eine 15er-Combo geschafft | `combo_rounds_100` |

### 📈 Aufholjagd-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 📈 Aufholjagd | 5 Runden trotz mindestens 3 Fehlversuchen komplett durchgespielt | `aufholjagd` |
| 2 | 😤 Kampfgeist | 10 Runden trotz mindestens 3 Fehlversuchen komplett durchgespielt | `hardcomeback_10` |
| 3 | 🧒 Comeback-Kids | 25 Runden trotz mindestens 3 Fehlversuchen komplett durchgespielt | `hardcomeback_25` |
| 4 | 🌧️ Wunder von Bern | 50 Runden trotz mindestens 3 Fehlversuchen komplett durchgespielt | `hardcomeback_50` |
| 5 | 🦾 Unkaputtbar | 100 Runden trotz mindestens 3 Fehlversuchen komplett durchgespielt | `hardcomeback_100` |

### ⏱️ Blitzschnell-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | ⚡ Blitzschnell | Eine Runde schnell UND richtig geschafft | `fast_round` |
| 2 | 🏃 Sprinter | 5 Runden schnell UND richtig geschafft | `fast_5` |
| 3 | 🎽 Tempomacher | 15 Runden schnell UND richtig geschafft | `fast_15` |
| 4 | 🚀 Flügelrakete | 30 Runden schnell UND richtig geschafft | `fast_30` |
| 5 | 💫 Tempo-Legende | 60 Runden schnell UND richtig geschafft | `fast_60` |

### 🏔️ Laufwunder-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🏔️ Laufwunder | Eine Runde mit 60 oder mehr Wörtern abgeschlossen | `marathon` |
| 2 | 🥾 Dauerläufer | Eine Runde mit 70 oder mehr Wörtern abgeschlossen | `words_75` |
| 3 | 🫁 Ausdauerwunder | Eine Runde mit 80 oder mehr Wörtern abgeschlossen | `words_100` |
| 4 | 🧗 Marathonmann | Eine Runde mit 90 oder mehr Wörtern abgeschlossen | `words_150` |
| 5 | 🦵 Ultraläufer | Eine Runde mit 100 oder mehr Wörtern abgeschlossen | `words_200` |

### 🛡️ Tippfehler-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🩹 Erste Hilfe | 3 Nachbartasten-Tippfehler selbst korrigiert | `typo_3` |
| 2 | 🛡️ Grätsche | 5 Nachbartasten-Tippfehler selbst korrigiert | `graetsche` |
| 3 | 🧱 Abwehrchef | 10 Nachbartasten-Tippfehler selbst korrigiert | `typo_25` |
| 4 | 🏰 Abräumer | 15 Nachbartasten-Tippfehler selbst korrigiert | `typo_50` |
| 5 | 🦾 Abwehrhüne | 25 Nachbartasten-Tippfehler selbst korrigiert | `typo_100` |

### 🎁 Bonuskarten-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🥅 Elfmeterkönig | Die erste Bonuskarte verdient (3 Tage Lernserie) | `elfmeterkoenig` |
| 2 | 🎫 Pokaljäger | 3 Bonuskarten verdient (je 3 Tage Lernserie) | `pokaljaeger` |
| 3 | 🎖️ Pokalheld | 5 Bonuskarten verdient (je 3 Tage Lernserie) | `bonus_10` |
| 4 | 🏵️ Rekordhalter | 10 Bonuskarten verdient (je 3 Tage Lernserie) | `bonus_20` |
| 5 | 🏛️ Hall of Fame | 20 Bonuskarten verdient (je 3 Tage Lernserie) | `bonus_50` |

### 📅 Wochenend-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 📅 Wochenendprofi | An Samstag UND Sonntag desselben Wochenendes gelernt | `wochenendprofi` |
| 2 | 🏟️ Bundesliga-Samstag | An 5 Wochenenden Samstag UND Sonntag gelernt | `weekends_5` |
| 3 | 🌤️ Sonntagsschuss | An 10 Wochenenden Samstag UND Sonntag gelernt | `weekends_10` |
| 4 | 🦸 Wochenend-Held | An 25 Wochenenden Samstag UND Sonntag gelernt | `weekends_25` |
| 5 | 📆 Ganzjahresprofi | An 52 Wochenenden Samstag UND Sonntag gelernt | `weekends_52` |

### 🌅 Frühaufsteher-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🐓 Frühaufsteher | Eine Runde morgens vor 8 Uhr abgeschlossen | `early_1` |
| 2 | ☕ Morgentraining | 5 Runden morgens vor 8 Uhr abgeschlossen | `early_5` |
| 3 | 🌄 Frühschicht | 15 Runden morgens vor 8 Uhr abgeschlossen | `early_15` |
| 4 | 🌞 Sonnenaufgang-Kicker | 30 Runden morgens vor 8 Uhr abgeschlossen | `early_30` |
| 5 | 🐦 Morgenlegende | 60 Runden morgens vor 8 Uhr abgeschlossen | `early_60` |

### 🌍 Weltreise-Familie

| Stufe | Abzeichen | Bedingung | ID |
|---|---|---|---|
| 1 | 🧳 Auswärtsspiel | In 2 verschiedenen Büchern gespielt | `books_2` |
| 2 | 📚 G.O.A.T. | In 3 verschiedenen Büchern gespielt | `bookworm` |
| 3 | 🗣️ Allzweckwaffe | In jeder verfügbaren Sprache mindestens eine Runde gespielt | `polyglot` |
| 4 | ✈️ Weltreisender | In jedem eingebauten Buch mindestens eine Runde gespielt | `books_all` |

## Einzel-Abzeichen

Abzeichen, die zu keiner Familie gehören.

| Abzeichen | Bedingung | ID |
|---|---|---|
| 🔆 Wiedereinstieg | Nach mindestens 7 Tagen Pause wieder gelernt | `comeback_pause` |
| 🤝 Teamplayer | Einem Team beigetreten | `teamplayer` |
| 🌃 Flutlichtspiel | 5 Runden nach 21 Uhr abends abgeschlossen | `flutlichtspiel` |

Siehe auch: [[Abzeichen-Seite]], [[Saison-Tabelle]], [[Grundsätze]]
