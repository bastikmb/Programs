---
tags: [projekt/vokabeltrainer, typ/technik, firebase]
aliases: [Firebase, Firestore, Leaderboard]
aktualisiert: 2026-12-31
---
# Firebase & Leaderboard

← [[Vokabeltrainer – Überblick]]

Die Online-[[Tabelle & Teams|Tabelle]] nutzt **Google Firebase**: Firestore und anonyme Anmeldung. Das SDK (10.14.1, compat) kommt von gstatic. Die Konfiguration steht öffentlich im Code (`FIREBASE_CONFIG`). Das ist bei Firebase so üblich. Geschützt wird über die Sicherheitsregeln.

## Ablauf
1. `fbAuth.signInAnonymously()`: Jedes Gerät bekommt eine anonyme `uid`. Es gibt kein Konto und keine E-Mail.
2. Jedes Profil hat eine `cloudId`. Die Dokument-ID ist `uid_cloudId`.
3. Nach jeder Runde schreibt `doSyncProfileToLeaderboard()` in die Collection **`leaderboard_v1`**:
   - Basisfelder: `cloudId`, `nickname` (≤ 24 Zeichen), `totalPoints`, `roundsCompleted`, `bestFirstTryPct`, `longestStreak`, `achievementsUnlocked`, `distinctPageSetsCompleted`, `team`, `leagueScore`, `updatedAt`
   - Saisonfelder aus `buildSeasonPayload()`: `sDays` (Tag → [richtige, Flamme, gemeistert]) der laufenden Saison (Kalenderjahr; bis 2026: letzte 28 Tage), `sBadgeDays`, `sAcc`, `lastActiveDay`, `seasonVersion`
   - Lehnen die Regeln die Saisonfelder ab (alte Regeln), wird nur der Basisteil geschrieben (`legacyData`).
4. Die Tabelle lädt die Einträge und rechnet **auf dem Gerät** mit `computeSeasonFromRow()` die Saisonpunkte aus, siehe [[Saison-Tabelle]].

## Sicherheitsregeln (Kurzfassung)
Die Regeln stehen als Kommentar im Code und werden in der Firebase-Konsole eingefügt.
- Lesen: alle.
- Schreiben und Löschen: nur Dokumente mit dem eigenen `uid_`-Präfix.
- Feldprüfung: Typen und Grenzen, z. B. `nickname` 1–24 Zeichen, `totalPoints` ≤ 1.000.000.

## Löschen und Abmelden
- Profil löschen oder „nicht in der Tabelle“ → Online-Eintrag wird gelöscht.
- Offline → merken in `vocabPendingCloudDeletes`, später nachholen.
- Nach mehreren Fehlschlägen hintereinander zeigt die App einmal einen Hinweis auf die Verbindung.

## Ohne Internet
Lernen geht immer. Nur Tabelle und Teams brauchen eine Verbindung. Siehe [[Offline, PWA & Icons]].
