---
tags: [projekt/vokabeltrainer, typ/technik, daten]
aliases: [Datenmodell, Profil-Daten, localStorage]
aktualisiert: 2026-12-05
---
# Datenmodell (Profil)

← [[Vokabeltrainer – Überblick]]

Alles liegt im **localStorage** des Browsers. Es gibt keinen Server, außer für die Tabelle, siehe [[Firebase & Leaderboard]].

## localStorage-Schlüssel
| Schlüssel | Inhalt |
|---|---|
| `vocabProfiles` | alle Profile `{ name: profil }` |
| `vocabCurrentProfile` | Name des aktiven Profils |
| `vocabCustomBooks` | [[Eigene Bücher]] |
| `vocabPendingCloudDeletes` | Online-Einträge, die noch gelöscht werden müssen (offline gelöscht) |
| `vocabSoundMuted` | Ton aus |
| `vocabAutoSpeak` | automatisch vorlesen |
| `vocabAutoAdvance` | automatisch weiter |
| `vocabSplashSeen` | Begrüßung gesehen |
| `vocabDarkModeOverride` | `{dark, until}` für Hell/Dunkel per Hand |

## Wort-Schlüssel
Jede Vokabel heißt intern `sprache|deutsch|fremdsprache`, z. B. `en|sehen|to see` (`vocabKey()`). Dasselbe Paar in zwei Büchern derselben Sprache teilt sich also den Lernstand. `vocabKeySchema` merkt sich die Version dieser Schlüssel.

## Profil-Objekt (Auszug)
```text
profil
├─ team, avatar, themeColor, cloudId, leaderboardOptOut
├─ trainingDirection, trainingEmojiHelp, lastSession {bookKey, selectedPages, direction}
└─ stats
   ├─ totalPoints, roundsCompleted, totalTimeSec, totalCorrectAnswersEver
   ├─ correctCounts{key}, wrongCounts{key}, correctByDirection{deToEn,enToDe}
   ├─ wordSchedule{key: {box, dueDate, direction}}      → Lernkartei
   ├─ dailyGoal {date, correctToday}                    → Tagesziel
   ├─ streak {current, longest, lastActiveDate, lastFreezeUsedDate}
   ├─ lastFlawlessRoundDate
   ├─ dailyLog{datum: {correct, flame, freeze, mastered, newWords}}  (730 Tage)
   ├─ records {fastestRoundSec, fastestRoundWordCount, bestFirstTryPct,
   │           highestCombo, mostPointsInRound, mostWordsInRound}
   ├─ achievements {unlocked{id: datum}}
   ├─ bonusCards {redeemed}
   ├─ completedPageSets{key}, pendingPageSetWords
   ├─ recentFirstTry[≤10], seasonAccHold {day, value}  → Tabellen-Genauigkeit
   ├─ booksPlayed{key}, languagesPlayed{lang}
   └─ newWordsLearned, reviewRoundsCount, catchUpWordsCount, consecutivePerfectRounds …
```

## Sichern
„Daten sichern“ unter [[Profile & Kader]] exportiert alles als Datei, „Daten wiederherstellen“ liest sie ein.
