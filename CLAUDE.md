# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A kid-facing learning app (Ukrainian UI, built for a first-grader) — a single-page vanilla JS web app with no build step, no framework, no package.json, no tests, and no linter. Data persists to Firebase Firestore. It started as a math trainer; an **English module is being added in a separate Claude session** — see «Subjects and the two-session setup» below before touching login, coins, saving or `index.html`.

## Running it

Serve the directory statically and open `index.html`:

```bash
python3 -m http.server 8000
```

Internet access is required at runtime: Firebase compat SDK 10.9.0 and Google Fonts load from CDNs, and persistence talks to Firestore. There is no local/offline fallback — without Firebase the login step fails.

There are no build, lint, or test commands. Verification is manual in the browser.

## Deployment

Pushing to `main` deploys to GitHub Pages via `.github/workflows/deploy-pages.yml`. Feature branches are NOT visible to the user's child — work only reaches the phone once it lands on `main`.

## Files

- `index.html` — every screen is a `<div class="screen">` in this one file (login, menu, submenu, game, completion, calendar, shop, achievements, plus the custom-mix modal). Buttons use inline `onclick` attributes calling global functions. Has no-cache meta tags so the HTML itself always revalidates on the phone.
- `main.js` — all logic (~2300 lines), organized in `// ===== SECTION =====` blocks. No modules, no classes; global functions and a single global `state` object.
- `style.css` — all styles; design tokens (pastel palette, shadows, radii) are CSS custom properties in `:root`.
- `firebase-config.js` — Firebase init; exposes global `db` (Firestore). Client-side keys, intentionally committed.
- `english/` — the English module (`english.js`, `english.css`, its own `CLAUDE.md`). **Owned by the English session**; the math session doesn't edit it.

## Cache busting (easy to forget)

Static assets are referenced with a version query (`style.css?v=N`, `main.js?v=N`, `firebase-config.js?v=N`) in `index.html`. When you change any of these files, bump the `?v=` number on **all three** references so users don't get stale cached scripts. The English module has its **own** numbers (`english/english.css?v=M`, `english/english.js?v=M`), bumped only by the English session; a comment line separates them from the core tags so the two sessions' bumps never land in the same diff hunk.

## Architecture

### State and config

- `state` (top of `main.js`) is the single mutable app state: current mode/problem/round, economy (coins, combo, robloxTime, robuxOwed), daily progress, per-fact stats, history, and the resumable `session` snapshot.
- `CONFIG` is the single source of truth for all tunables: rounds per session, daily-task bonuses, exam pass threshold, Robux exchange rate and daily limit, answer→next pacing delays, save debounce, history cap (400). Tune numbers here, not inline.
- `MODE_META` maps each mode to its label, calendar color, and coin reward per correct answer.

### Screens

`showScreen(id)` toggles the `.screen` divs and stamps `document.body.dataset.screen` so CSS can target the active screen. `goToMenu()` also resets in-game state and timers.

### Auth and persistence

- "Login" is a 4-digit PIN that is literally the Firestore document ID (`users/{pin}`) — no real authentication. The PIN is cached in `localStorage` (`savedPin`) for auto-login.
- The whole user document (coins, daily, achievements, history, stats, activeSession) is rewritten by `saveToFirebase()`.
- `saveGame()` is debounced (`CONFIG.saveDebounceMs`); call `saveGame(true)` for anything involving money or session boundaries so it can't be lost. `visibilitychange`/`beforeunload` flush pending saves.
- `history` is capped at `CONFIG.historyCap` entries to keep the Firestore doc under size limits.

### Session persistence (no restart loophole)

A started level is snapshotted by `persistSession(answered)` → `activeSession` in Firestore: when a question is shown (with the **problem itself**, so leaving and pressing «Продовжити» can't swap a hard example for an easier one) and again right after the answer (pointing at the **next** question, so a mistake can't be erased by leaving — it could be until Dec 2026, which is why most levels looked perfect). In «Крок за кроком» the first wrong step is recorded immediately for the same reason. Modes are listed once in `RESUMABLE_MODES`. All in-game delays go through `gameTimeout()`; `clearGameTimers()` cancels them on menu / resume / start / completion — never use a bare `setTimeout(nextProblem)`. Pressing "back" does not abandon it: the menu shows a resume banner, and `blockedBySession()` forces the child to finish the active session before starting a new one. Blitz is not resumable.

### Game modes

All modes share the same game screen and `nextProblem()` → answer → `handleResult()` loop. **Answers are always typed on the numpad** — multiple-choice input was removed (leftover `choices-container`/`generateChoices` code is vestigial).

- **addition / subtraction** — **two-digit numbers without crossing the ten** (submenu «Двозначні»): `buildTwoDigitPool()` gives 25+43 / 41+37 (units sum ≤ 9, tens sum ≤ 9) and 87−62 / 66−53 (no borrow, answer ≥ 10); round numbers like 30 or 40 are excluded. 1296 addition and 1620 subtraction facts, adaptive via `pickWeightedFact()`. A wrong answer shows `columnHint()` — tens and units separately («десятки 20 + 40 = 60, одиниці 5 + 3 = 8 → 68») — which stays until dismissed. The old single-digit crossing-ten pool `buildAddSubPool()` is now used only by blitz; the step-by-step crossing container (`crossing-*` functions) is now used by **tens → Крок за кроком**; the commented-out «Через десяток» options in the add/sub submenus are obsolete.
- **plusminus** — the same two-digit pools with strictly alternating `+` / `−` (`startPlusMinus()`, no submenu). The +/- family (addition, subtraction, plusminus) also gets a per-question results table on the completion screen (`hasResultsTable`, `state.sessionLog`).
- **multiplication / division** — adaptive: `buildFactPool()` enumerates facts for the chosen tables (2–9, single table, or a custom mix picked in the mix modal), and `pickWeightedFact()` biases selection toward weak facts via `factWeight()` (errors, slowness, and recent misses raise weight; mastered facts drop to 0.25). Division facts are built from multiplication so answers are always whole. The multiplier / quotient is **3–9 only** — the trivial `× 2`, `× 10` and `4 ÷ 2` style facts were removed (the full table is 56 facts). The multiplication *exam* has its own queue and is unaffected.
- **logic** — 1 coin per answer. Content is deliberately non-trivial: equations with the unknown in either operand, `+` and `−` (including an unknown minuend, `? − 5 = 12`), numbers up to 30; sequences with step 2–9, ascending *and* descending. **Adaptive by task type**, not by individual problem (there are hundreds): `logicCategories()` defines 8 equation types (4 forms × numbers ≤20 / 21–30, keys `le:<form>:<s|b>`) and 16 sequence types (up/down × step, keys `ls:<up|down>:<step>`); `pickWeightedFact()` picks the type from stats, then the numbers are random within it.
- **blitz** — 60-second timer, no round limit. Problems come from `buildAddSubPool(op, true)`: single-digit, **crossing-the-ten only** — without that it was the fastest coin farm in the game.
- **tens** («🔟 Через десяток», shown after fix and words) — teaches crossing the ten, the child's measured weak spot (subtraction 13−9, 12−8, 11−7 and two-digit 27+5 / 34−8). One method everywhere (`tensSplit()`): 1) make the round ten, 2) split the second number, 3) add/subtract the rest. Pictures are ten-frames + "rods" of full tens (`tenFrameHTML()`, `tenRodsHTML()`, `tensPictureHTML(a, b, op, stage)` — stage 0–3 reveals the steps). Submenu (`state.tensLevel`):
  - 📖 **Урок** — `screen-tens-lesson`, 19 slides in 3 chapters (➕ / ➖ / 🚀 великі числа) defined in `TENS_LESSON`; worked examples come from `lessonExample()` and are interactive (3 steps, pick 1 of 3 buttons, the picture changes after each step). No coins. Last slide → «🪜 Тренуватися!» (`startTensLevel('steps')`).
  - 🤝 **Друзі числа 10** (`bonds`) — «10 = 7 + ?» and «6 = 4 + ?» (`tensBondsPool()`, keys `k:10=7`, `k:6=4`; shown with `op` «=» and `eqSymbol` «+»). Easy, so only `CONFIG.bondsDailyAnswers` (20) answers a day pay.
  - 🪜 **Крок за кроком** (`steps`, `state.crossingTens`) — `CONFIG.tensStepsRounds` (10) problems, each typed in three steps (`tensStepLines()`) in the old crossing container; counts (and pays) only if all three steps were right first time; the results table notes the step of the first mistake.
  - ✍️ **Сам** (`self`) — within 20, `tensSmallPool()` = blitz's crossing pool, + and − together, adaptive.
  - 🚀 **Великі числа** (`big`) — `tensBigPool()`: 21–98 ± 2–9, always crossing a round ten.
  A mistake in any level opens `showTensHint()` — picture + 3 numbered steps — which stays until closed. Fact keys are the shared `a:`/`s:` ones, so blitz, the 2-клас modes and this mode learn from the same stats. `tens` is in `DAILY_TASK_MODES`, but only «Сам» / «Великі числа» complete the task (`isDailyTaskSession()`).
- **add2 / sub2** («Додавання (2 клас)», «Віднімання (2 клас)», no submenu, `startGrade2(mode)`) — two-digit first number (11–99, not round) ± `CONFIG.grade2OpMin..grade2OpMax` (3–19, not 10), **always crossing the ten judged by the units digit**: 25 + 17, 38 + 6 (units sum > 10, total ≤ 99); 64 − 8, 43 − 15 (borrow). `buildGrade2Pool()` (532 / 603 facts), adaptive, shared `a:`/`s:` keys. A mistake opens `showGrade2Hint()`: «tens first, then through the round ten» (`grade2HintText()`) plus the ten-frame picture of the units step. In `DAILY_TASK_MODES`, resumable, results table.
- **fix** («🩹 Робота над помилками», first card, `startFix()`) — up to `CONFIG.fixRounds` (10) problems rebuilt from the child's own `stats` by `problemFromKey()`: unresolved mistakes first, then slow ones (`slowLimitMs()`). A mistake is resolved when solved here, or twice in a row elsewhere (`stats[key].streak`). `streak` exists only on facts that ever had a mistake and `slow` only on slow ones, to keep the document small. The queue lives in `state.queue` and the snapshot. Hints by problem type: `showFixHint()`. Not in the daily rotation (the list may be empty).
- **words** — **hidden since Dec 2026 (too hard for the child for now, to come back later): one switch, `CONFIG.wordsEnabled`**, controls the menu card, daily rotation, resume and word mistakes in fix. («📚 Задачі», submenu 1 / 2 дії → `state.wordLevel` `w1` / `w2`) — `CONFIG.wordRounds` (10) word problems from templates in `wordCategories()` (9 one-step, 6 two-step), adaptive by template (`w1:…` / `w2:…` keys), numbers from `buildGrade2Pool()`. Problems carry `word`, `steps`, `tip`; the text shows in `#word-text` instead of `#problem-text`. Ukrainian agreement: counts go through `uaCount()` and must pass `wordNumOk()` (never end in 1 except 11).
- **exam** — **hidden from the menu since Dec 2026** (code kept to bring it back: re-add the card in `index.html` and `'exam'` to `RESUMABLE_MODES`). 100 multiplication questions built by `buildExamQueue()`: all 64 facts (2–9 × 2–9) once plus 36 repeats of the statistically weakest. No right/wrong feedback during the run (`handleExamResult`), pass = at most `CONFIG.examMaxErrors` (2) mistakes → `examPassBonus`.
- **goatexam** («🌷 Тренування на Весну») — **removed** in Dec 2026 (code deleted). Only its `MODE_META` entry and the legacy branch in `sessionCoinsOf()` remain so old history still renders. On login, an `activeSession` of a mode that is no longer offered (goatexam, exam) is dropped so it can't block or show a resume banner.

### Adaptivity stats

Every answer is recorded per fact key (`m:3x7`, `a:5+8`, …) in `state.stats` via `recordStat()` — this feeds adaptive problem generation and the exam's repeat selection. Keep fact-key formats stable or existing user stats break. `pruneStats()` keeps at most `CONFIG.statsCap` facts (Firestore caps index entries per document), dropping the oldest mistake-free +/− facts.

### Economy (deliberately anti-abuse)

`awardCorrect()` is the single reward pipeline for per-answer rewards: combo, coins per `MODE_META`, achievements, UI, save. **Every per-answer rate is 1 coin** (× 2 facts 0). Guardrails that exist on purpose — don't "simplify" them away:

- **Coins are credited only when a level is finished.** `awardCorrect()` adds to `state.sessionCoins`, not to `state.coins`; `showCompletion()` moves the pending amount onto the balance (with a «+N 💰 за рівень» toast) — the child used to abandon a level on a hard problem and restart it. Pending coins live in the resume snapshot (`persistSession()` saves `sessionCoins` with `coinsPending: true`), so leaving to the menu and pressing «Продовжити» keeps them; resetting the level with ✖ (`resetActiveSession()`) or leaving blitz before the minute is up (`goToMenu()`) discards them. A snapshot without `coinsPending` was made under the old pay-per-answer rules — its coins are already on the balance, so `resumeSession()` restarts the pending counter at 0 instead of paying twice. In-game the coin chip (`#game-coins`) shows the pending «+N» for the current level, not the balance. Bonuses (daily task, exam pass) are added at completion as before.

- "Завдання дня" is an endless chain of *mode-specific* tasks: each task names a mode from `DAILY_TASK_MODES` (rotation order shifts daily via a date-seeded offset in `dailyTaskMode()`, so the child can't grind one mode), and only a session of THAT mode finished with zero mistakes calls `completeDailyTask()` — the first completed task each day pays `dailyBonus` and grows the streak, repeats pay the smaller `dailyRepeatBonus`, and the next task (next mode) appears immediately (menu panel shows the task number, required mode, and 🏅 medals earned today). Division counts only with at least `CONFIG.dailyDivisionMin` (3) different numbers — the full table or a bigger mix, not «На 9» (`isDailyTaskSession()`, note text in `dailyTaskNote()`). The day rolls over in `goToMenu()` and, when an app left open since yesterday is shown again on a menu, by a page reload (`refreshForNewDay()`), which also picks up new code. Blitz, fix and exam never complete tasks. Any perfect session still triggers `launchFireworks()` (full-screen salute) on the completion screen; a perfect session of the wrong mode gets a toast pointing at the required one. `CONFIG.dailyGoal` is legacy — kept only to migrate old saves' streaks in `handleLogin`.
- Multiplication pays on its own scale (`multAnswerReward()`): **`× 2` facts pay 0 everywhere** (even inside the full table or a mix; a once-a-day toast explains why); «Вся таблиця» (`multRewardFull`) and every other table / custom mix (`multRewardOther`) both pay 1 now — the two knobs stay separate so the full table can be made pricier again. The submenu badge is computed per option, so «На 2» shows «без монет».
- Division pays 1 for everything, but trivial division content (2 and/or 5 only) pays for at most `easyDailyAnswers` (20 ≈ one session) answers per day. The check is `isTrivialDrill()`, which reads `activeFactors()` — the actual number set — so it covers both the dedicated drills and a custom mix of the same numbers.
- The (hidden) exam awards nothing per answer (`isExamMode()` guard) — only a pass bonus at completion.
- The shop trades coins for Robux (`buyRobux`; small 5/10 packs at `robuxRate` coins per 1, capped at `robuxDailyLimit` per day; the big 500/1000 packs are priced explicitly — 8000 and 15000 coins — and are exempt from the daily cap; `robuxOwed` tracks what the parent still owes and delivers manually) and for Roblox minutes (`buyRobloxTime` — the real-world reward the child is playing for).

### Parent report (audit trail)

`saveSession()` records now carry `coins` — the coins actually awarded in that session (`state.sessionCoins`, accumulated in `awardCorrect()`, plus an exam pass bonus). `showParentReport()` (menu → 📊 Звіт для батьків) breaks today's coins down by mode + difficulty with percentage shares, flags farmable rows (`isFarmRow()` — single-digit ×2/×5 custom mixes), and compares the reconstructed total against `daily.count` and the balance, so a suspicious jump can be traced. Records saved before this feature have no `coins` field and are reconstructed from current `MODE_META` rates by `sessionCoinsOf()` — the report labels those as approximate.

### Visual theme

The current look is a **New Year winter-night theme** (replaced the Halloween theme in Dec 2026, same dark palette so text colours didn't change): a dark blue sky with a moon and a soft aurora glow, **falling snow** (two CSS layers on `.floating-decorations::before/::after`, seamless `snowFall` animation, off under `prefers-reduced-motion`), floating ❄️⛄🎄🎁 decorations (`createFloatingDecorations()` item list), a **twinkling garland** fixed at the top (`#garland`, built by `createGarland()` — SVG wire in arcs + static dim bulbs, with two layers of lit bulbs (`.garland-lights`) alternating by opacity; rebuilt on resize, `pointer-events: none`; the theme block pushes `.screen` padding and `.global-stats-header` down a bit so bulbs don't cover them), and **shimmering rainbow digits** — problem digits (`.problem-num`, `.crossing-num`), the numpad digit buttons and the answer display (`.rainbow-digit`) share one `rainbowFlow` animation: a 200%-tall gradient holding two full rainbows, shifted by exactly one height so the colours flow top-to-bottom seamlessly (off under `prefers-reduced-motion`). On buttons the rainbow sits on an **inner** `<span class="rainbow-digit">`, because `background-clip: text` clips every background layer — applied to the button itself it would erase the button's white fill; for the same reason `#numpad-display` is now the inner span, and the box styling stays on the outer `.numpad-display` div (JS only ever sets its `textContent`). The four coin **balance counters** show a drawn Robux-style icon (`.robux-icon`, an inline SVG data URI) instead of 💰; prices, reward badges and toasts deliberately keep 💰 so a shop button never reads as “pay 8000 Robux for 500 Robux”. The whole theme lives in one block at the end of `style.css` (overriding `--bg-gradient` and the colours of text that sits directly on the page background), so it can be swapped for another season without touching the rest. Because the background is dark, **any new text placed directly on the page background (not inside a white card) must use `var(--text-on-bg)`** — the pastel `--text`/`--text-light` vars are for text on white/pastel cards and are unreadable on the night sky.

### Animation performance (the child noticed the lag)

- **Endless animations may change only `transform` and `opacity`.** Animating `background-position`, `box-shadow` or `filter` repaints on every frame; snow + garland + rainbow digits once caused ~1700 paints per second and made the whole app stutter. The one exception is `rainbowFlow` (gradient under `background-clip: text` can't be composited): it runs in `steps(30)`, i.e. 10 repaints a second.
- No `backdrop-filter` and no `background-attachment: fixed`: the sky is the background of the fixed `.floating-decorations` layer.
- Fireworks and confetti share one canvas loop (`startFx()` → `animateConfetti()`): movement is time-based (same speed at any frame rate), sparks are pre-rendered sprites (`sparkSprite()`), `fxQuality` lowers the number of sparks on a slow phone, and the canvas is hidden when idle.

## Subjects and the two-session setup (math + English)

The app is becoming multi-subject. **Math is developed in one Claude session, English in another**, both pushing to the same repo and the same `main`. This section is the contract between them; both sessions read it.

### How subjects plug in

- `SUBJECTS` (main.js) is a registry. Math is built in; other subjects call `registerSubject({ id, icon, label, desc, start(), onLogin(userDoc)?, onLogout()? })` from their own script when it loads (`english/english.js` is included right after `main.js`).
- After login `handleLogin()` calls every subject's `onLogin(userDoc)` with the whole Firestore document (a subject reads its own field, e.g. `userDoc.english`), then `enterApp()`: with more than one subject it shows the picker screen `screen-subject` («Що вчимо?»), otherwise it goes straight to the math menu — **so while `english.js` registers nothing, the child sees no change**. The math menu shows «🔀 Інший предмет» (`#btn-switch-subject`) only when there are several subjects; `showSubjectPicker()` is the way back from any subject.
- Subject hooks run inside `callSubjectHook()` / a try-catch in the picker: an exception in another module is logged and never breaks login or math.

### The contract — rules for any non-math module

1. **Coins.** The balance is shared (`state.coins`, one Robux pool). A module changes it **only** via `awardCoins(amount, source)` — an integer `0..CONFIG.maxAwardPerCall`, anything else is rejected. Never assign `state.coins` and never write the `coins` field to Firestore: the math session persists it (`saveGame()`), and a second writer would overwrite it with a stale value. Spending stays in the shop.
   **Same rule as math: coins only for a finished session.** Accumulate the session's earnings yourself and call `awardCoins()` once, when the session is completed; an abandoned session pays nothing. (The math session set this rule because the child was quitting levels on hard problems to restart them.)
2. **Rates.** English reward rates live in `CONFIG.english` (`rewardTyped`, `rewardChoice`, `rewardMastered`, `firstTryOnly`) in main.js and are **owned by the math session**, which owns the whole economy and its anti-abuse rules. The module reads them; to change a rate, the English session asks the user to relay the request to the math session.
3. **Saving.** Each subject keeps its data in **its own top-level field** of `users/{pin}` (`english`) and writes only that field: `db.collection('users').doc(state.userId).set({ english: … }, { mergeFields: ['english'] })`. `saveToFirebase()` writes math's fields with `mergeFields` too — a plain `set()` replaces the whole document and would wipe the other subject on every save. Keep the field compact (a Firestore document is capped at 1 MiB and math already stores history + stats there).
4. **History.** A finished session goes through `recordSubjectSession(mode, label, correct, total, coins, extra)` with a mode registered by `registerMode(id, { icon, label, color })`. Ids must carry the subject prefix (`en-words`, `en-letters`…) — `registerMode` refuses math ids and unprefixed ones. That's how English shows up in the calendar, achievements and the parent report.
5. **Hands off math state.** Don't use math's resume slot (`state.session` / `activeSession`), the daily-task chain (`state.daily`, `completeDailyTask`), `MODE_META` entries of math, or `CONFIG` values other than `CONFIG.english`. If English needs resume or daily goals, it keeps them inside its own field.
6. **Files.** English creates its screens from `english.js` (append `<div class="screen">` elements to `<body>`, show them with `showScreen()`), styles them in `english.css`, and touches `index.html` only to bump its own `?v=` numbers. Text directly on the night background uses `var(--text-on-bg)`.

### Ownership

| What | Owner |
|---|---|
| `main.js`, `style.css`, `index.html` (except the `english/*?v=` numbers), `firebase-config.js`, this `CLAUDE.md` | math session |
| `english/**` (incl. `english/CLAUDE.md`) | English session |
| Economy: `CONFIG` (incl. `CONFIG.english`), `awardCoins`, shop, Robux prices, anti-abuse rules | math session |

A session that needs something outside its area (a new hook, a rate change, a fix in the other's code) writes the request down for the user to relay — it does not edit the other session's files.

### Git with two sessions on one `main`

Each session works on its own branch and ships by fast-forwarding `main`:

```bash
git fetch origin main && git rebase origin/main   # pick up the other session's work
# re-test, then:
git push origin HEAD:main                         # rejected? the other session shipped first — fetch, rebase, re-test, push again
git push --force-with-lease origin HEAD           # update your own (rebased) feature branch
```

Never force-push `main`, never rewrite commits that are already on `main`.

## Conventions

- **All user-facing text is Ukrainian.** Code comments are a mix of Ukrainian/Russian/English; write new UI strings in Ukrainian.
- Global functions + inline `onclick` in HTML is the established pattern — follow it rather than introducing modules, frameworks, or event-listener refactors.
- The app is designed mobile-first for a child on an iPhone: big touch targets, `user-scalable=no`, playful emoji-heavy UI. Test layout changes at narrow widths.
- Commit messages follow `feat:` / `fix:` prefixes, written in English.
