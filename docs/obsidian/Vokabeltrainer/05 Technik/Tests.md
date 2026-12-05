---
tags: [projekt/vokabeltrainer, typ/technik, tests]
aliases: [Tests, Prüfskripte]
aktualisiert: 2026-12-05
---
# Tests

← [[Vokabeltrainer – Überblick]]

Es gibt keine Test-Suite im Repo. Geprüft wird auf zwei Arten.

## 1. Eingebaut
Am Ende der Datei stehen einfache `console.assert`-Prüfungen, z. B. „`BOOKS.en_5` hat Seiten“. Ein globaler Fehler-Handler zeigt bei unerwarteten Fehlern ein Overlay statt eines leeren Bildschirms.

## 2. Playwright-Skripte (bei jeder Änderung)
Die Skripte laufen mit Node und Playwright gegen die lokale Datei (`file://…`). Sie rufen die App-Funktionen direkt über `page.evaluate` auf. Bisher genutzt:

| Skript | prüft |
|---|---|
| Smoke-Test | Profil anlegen, Schnellstart-Runde, Trainings-Session mit Richtung und Emoji, Lernfortschritt, Saisonpunkte; hell und dunkel; keine JS-Fehler |
| Buch-Check | alle Bücher: Duplikate innerhalb und zwischen Büchern derselben Sprache, leere Felder, Seitenzahl und Wortzahl |
| Tipp-Test | Leitner-Regel: 0/1 Tipp → Fach +1, 2+ Tipps → Fach bleibt, Fehler → Fach 1, neues Wort |
| Tabellen-Test | Tageshöchststand der Genauigkeit, Training senkt nie |
| Emoji-Test | Hilfsbild im Training an/aus |
| Scroll-Test | Trainings-Fenster bei 320 × 568: Knöpfe erreichbar |
| Screenshots | Bilder für diese Doku (`_assets/`) |

## Smoke-Test zum Kopieren
Aufruf aus dem Repo-Ordner: `PW=$(npm root -g)/playwright node smoke.js`

```js
const { chromium } = require(process.env.PW);
(async()=>{ const b=await chromium.launch(); const errs=[]; const out={};
 for(const dark of [false,true]){
  const p=await b.newPage({viewport:{width:390,height:844}}); p.on('pageerror',e=>errs.push(e.message)); p.on('console',m=>{ if(m.type()==='error' && !/firebase|gstatic|net::/i.test(m.text())) errs.push(m.text()); });
  await p.goto('file://'+require('path').resolve('lando_vocab_trainer_2.html')); await p.waitForTimeout(300);
  const play=()=>p.evaluate(()=>{ let g=0; while(state.roundIndex<state.roundCards.length && g++<800){ const c=state.roundCards[state.roundIndex]; answerInput.value=getAlternatives(c.answer)[0]; checkAnswer(); if(feedbackOverlay.style.display==='flex') feedbackOverlay.click(); }});
  await p.evaluate((d)=>{ createProfile('S'); applyDarkMode(d); const prof=getCurrentProfileObj(); const t=todayKey();
    Object.values(BOOKS.en_5.pages).flat().slice(0,30).forEach(w=>{ prof.stats.wordSchedule[vocabKey('en',w.de,w.foreign)]={box:2,dueDate:addDaysToDateKey(t,-1),direction:'deToEn'}; });
    prof.lastSession={bookKey:'en_ol1',selectedPages:['OrangeLine-235'],direction:'enToDe'}; switchScreen('screen-start'); renderStartScreen(); },dark);
  // normale Runde
  await p.evaluate(()=>startQuickRound()); await play(); await p.waitForTimeout(150);
  const r1=await p.evaluate(()=>({screen:document.querySelector('.screen.active')?.id, total:sumTotalPoints.textContent}));
  // Training mit Richtung Gemischt und Emoji an
  await p.evaluate(()=>{ switchScreen('screen-start'); renderStartScreen(); openTrainingStart(); });
  await p.evaluate(()=>{ document.querySelector('.training-picker-dir[data-dir="mixed"]').click(); document.querySelector('.training-picker-emoji[data-emoji="on"]').click(); [...document.querySelectorAll('.training-picker-box .btn')].find(b=>b.textContent.includes('Los')).click(); });
  const icon=await p.evaluate(()=>getComputedStyle(learnIcon).display); await play(); await p.waitForTimeout(150);
  const r2=await p.evaluate(()=>({screen:document.querySelector('.screen.active')?.id, review:sumReviewBonus.textContent, dir:getCurrentProfileObj().trainingDirection, emoji:getCurrentProfileObj().trainingEmojiHelp, sessions:reviewUnitsDoneToday(getCurrentProfileObj())}));
  // Fortschritt, Abzeichen, Tabelle-Berechnung
  await p.evaluate(()=>{ switchScreen('screen-start'); renderStartScreen(); openProgressScreen(); });
  const season=await p.evaluate(()=>{ const pr=getCurrentProfileObj(); const t=todayKey(); return computeSeasonFromRow({...buildSeasonPayload(pr,t), achievementsUnlocked:countUnlockedAchievements(ensureAchievements(pr).unlocked)},t).score; });
  out[dark?'dark':'light']={r1,icon,r2,season};
  await p.close();
 }
 console.log(JSON.stringify(out,null,1)); console.log('errs',errs); await b.close(); })();
```

## Vor jedem Push
- Smoke-Test ohne Fehler (`errs []`)
- Bei neuen Büchern: Buch-Check
- Bei Punkte- oder Tabellenänderungen: alte Profile laden und prüfen, dass sich **bestehende Punkte nicht ändern** ([[Grundsätze]])
