---
tags: [projekt/vokabeltrainer, typ/referenz, daten, regeln]
aliases: [Vokabel-Format, Schreibregeln]
aktualisiert: 2026-12-05
---
# Datenregeln für Vokabeln

← [[Vokabeltrainer – Überblick]]

Jeder Eintrag sieht so aus:
```js
{de:"sich anpassen (an)", foreign:"to adapt (to)", icon:"🔄", example:"Plants have to be able to adapt ..."}
```
`example` ist optional und erscheint nach der richtigen Antwort. Mit `onlyDirection: "deToEn"` wird ein Eintrag nur in eine Richtung abgefragt, z. B. Grammatik-Erklärungen wie „Vergangenheitsform von ‚isn't‘“ → `wasn't`.

## Mehrere richtige Lösungen
| Schreibweise | Bedeutung | Beispiel |
|---|---|---|
| `a / b` | zwei gleichwertige Lösungen | `a / an` |
| `x, y` oder `x; y` | Liste von Bedeutungen, jede zählt einzeln. Gilt nur, wenn es **kein ganzer Satz** mit Satzzeichen am Ende ist | `lieben, mögen` |
| `(…)` | optionaler Teil. Mit und ohne zählt, auch Varianten in der Klammer | `would like (to)`, `würde(n/st/t)` |
| `Student/in` | deutsche Endung ohne Leerzeichen wird angehängt: „Student“ und „Studentin“ | `Erwachsene/r` |
| `der/die/das` am Anfang | Artikel darf fehlen | `das Haus` → `Haus` |
| `etw.`, `jdm.`, `sth`, `sb` | Abkürzungen, der Punkt gilt nicht als Satzende | `etw. fortsetzen, weitermachen` |

## Regeln beim Erstellen
1. **Deutsche Seite eindeutig** innerhalb einer Sprache halten. Gibt es denselben deutschen Begriff zweimal mit verschiedener Lösung, wird eine Klammer zur Unterscheidung ergänzt, z. B. „Empfehlung (Bericht)“.
2. Satz- und Sonderzeichen werden **vorausgefüllt** und müssen nicht getippt werden. Sie dürfen also in der Lösung stehen.
3. Englische Verben mit `to` angeben, wenn das Schulbuch es so macht.
4. Ein Emoji pro Eintrag als Hilfsbild.
5. Beispielsätze bei Schulbüchern nur, wenn das Buch einen hat.
6. Vor dem Einbauen das Prüfskript laufen lassen: Duplikate, leere Felder, Klammern. Siehe [[Tests]].

Wie die Prüfung im Detail funktioniert: [[Antwortprüfung]].

> [!note] Die Listen sind nicht von Muttersprachlern geprüft.
