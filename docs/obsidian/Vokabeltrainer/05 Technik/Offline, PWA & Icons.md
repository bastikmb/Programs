---
tags: [projekt/vokabeltrainer, typ/technik, pwa]
aliases: [PWA, Icons, Offline]
aktualisiert: 2026-12-05
---
# Offline, PWA & Icons

← [[Vokabeltrainer – Überblick]]

## Als App
- `lando_vocab_trainer_2.webmanifest`: Name „Vokabeltrainer“, `display: standalone`, Hochformat, Themenfarbe `#1f7a3e` (Rasengrün).
- Icons in `vokabeltrainer-icons/`:
  - `icon-192.png`, `icon-512.png`
  - `icon-maskable-512.png` (Android)
  - `apple-touch-icon.png` (iPhone)
  - `favicon-32/48.png`
- Die Icon-Links haben `?v=2`, damit Geräte nach einer Icon-Änderung neu laden.

## Offline
- Alles, was zum Lernen nötig ist, steckt in der HTML-Datei: Vokabeln, Cover als Base64, Schrift als Base64, Töne synthetisch per Web Audio.
- Es gibt **keinen Service Worker**. Ob die Seite ohne Netz startet, hängt vom Browser-Cache ab. Ist sie einmal als Home-Bildschirm-App geöffnet, klappt das in der Regel.
- Ohne Netz fehlt nur die Tabelle, siehe [[Firebase & Leaderboard]].

## Vorlesen
Web Speech API mit Stimmen des Geräts: `en-US`, `la` (Latein), `fil-PH` (Tagalog). Für Tagalog muss eine passende Stimme installiert sein, sonst bleibt der Knopf aus.

Siehe [[Einstellungen & Design]].
