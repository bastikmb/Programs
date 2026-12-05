---
tags: [projekt/vokabeltrainer, typ/referenz]
aliases: [Vokabelbücher]
aktualisiert: 2026-12-04
---

# Vokabeltrainer – Bücher & Inhalte

← [[Vokabeltrainer – Überblick]]

Eingebaut sind **14 Bücher mit 5.256 Einträgen** (Konstante `BOOKS` in `lando_vocab_trainer_2.html`), davon 3.768 mit Beispielsatz.

| Schlüssel | Sprache | Buch | Seiten/Kapitel | Wörter |
|---|---|---|---|---|
| `en_5` | Englisch | Camden Town 5. Klasse (Gymnasium) | 15 | 415 |
| `en_6` | Englisch | Camden Town 6. Klasse | 29 | 958 |
| `en_8` | Englisch | Camden Town 8. Klasse | 26 | 789 |
| `en_ol1` | Englisch | Orange Line 1, 6. Klasse (Realschule) | 4 (S. 233–236) | 113 |
| `en_business` | Englisch | Business English (Erwachsene) | 12 | 337 |
| `en_usa` | Englisch | USA-Reise | 12 | 300 |
| `en_engineering` | Englisch | Engineering English | 12 | 300 |
| `en_automotive` | Englisch | Automotive & Sondermaschinenbau | 12 | 300 |
| `en_phrasal` | Englisch | Phrasal Verbs im Job | 12 | 300 |
| `en_projects` | Englisch | Projektmanagement & Agile | 12 | 300 |
| `en_writing` | Englisch | Technisch schreiben & False Friends | 12 | 300 |
| `en_energy` | Englisch | Erneuerbare Energien & E-Mobilität | 12 | 300 |
| `tl_family` | Tagalog | Familienbesuch | 60 Lektionen (12 Kapitel × 5) | 300 |
| `pontes` | Latein | Pontes (Gesamtband) – Salve bis Lektion 7 | 18 | 244 |

## Format eines Eintrags
```js
{ de: "der Bahnhof", foreign: "station", icon: "🚉",
  example: "…",            // optional, Beispielsatz
  onlyDirection: "deToEn"  // optional, nur eine Richtung (Grammatik-Erklärungen)
}
```
- Seiten-IDs z. B. `CamdenTown-207-209`, `Business-01`, `TL-01-1`; Kapiteltitel in `PAGE_TITLES`.
- Wort-Schlüssel für den Fortschritt: `sprache|deutsch|fremdwort` (`vocabKey`).
- Buchcover und Sprach-Icons sind als Bilddaten eingebettet (`BOOK_COVERS`, `LANG_ICON_IMG`).

## Eigene Bücher
Gespeichert unter `vocabCustomBooks` (Schlüssel `custom_<name>`), anlegen und CSV-Import siehe [[Vokabeltrainer – Bedienung#Eigene Bücher]].

## Neues Buch hinzufügen (Code)
Eintrag in `BOOKS` mit `lang`, `name`, `pages` (Seiten-ID → Liste von Einträgen); Erwachsenenbücher mit `extra: true`. Siehe [[Vokabeltrainer – Technik]] und [[Arbeiten mit Claude Code]].
