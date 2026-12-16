# 13 Pages — TEST copy (Red Letter) — Version History

A test copy of the live 13 Pages site (13pages.github.io), hosted on the TestInzon test account so the live site is never touched while experimenting.
Version controlling follows Paul's standard rule (12 Dec 2026): every change + commit gets a version bump and a detailed entry in this file, in the same commit, with clear formatting and emojis to prioritise visibility.

- 🧪 **Test site:** https://testinzon.github.io/13pages-test/
- 📦 **Repository:** https://github.com/TestInzon/13pages-test (branch: `main`)
- 🌐 **Live site it copies:** https://13pages.github.io/ (13Pages account) — unchanged by anything here
- 🏷️ **Base version:** live 13 Pages **v2.5.2** — the copy's `index.html` is byte-identical to live at snapshot (blob `0e43bfc`), whose latest commit is `64ad56a` "13pages_v2.5.2 (Line-by-Line Hiding + Competency Exam 2026)", 12 Sep 2026. 📌 Paul, 12 Dec 2026: the live repo's commit details are its existing changelog — a changelog built from all 20 live commits (41bd4d7 Initial, 13 Apr 2026 → v2.5.2) is saved at `~/workspace/github/13pages/CHANGELOG-from-commits.md`, ready to add to the live repo on his sign-off.
- 👤 **Owner account:** TestInzon (Google sign-in via paulinzon2@gmail.com; connector write access is blocked on this account — uploads go by browser upload)

---

## 🔀 [2.8.3] — 2026-12-16 — Firebase migration #2: Origin now writes to project "thirteen-pages-project" (test copy)

**Status: 🏗️ BUILT LOCALLY — DEPLOYMENT PENDING.** Companion release: the hub's v2.2.4. Paul's instruction (16 Dec 2026, ~4:30 PM AEDT): remake the Firebase project AGAIN so the built-in sign-in email reads "Sign in to thirteen-pages-project" / "Your thirteen-pages-project team". A NEW Firebase project (name "13 Pages Project", ID `thirteen-pages-project`, number 103761977063) replaces `the-13-pages-project` project-wide. BOTH older projects (`the-13-pages-project` and `revelation-reciting-game`) are kept fully intact as fallbacks. This release also carries the still-pending v2.8.2 build (true parallax + project-bar alignment).

- 🔧 **Config change (this page):** the inline `FIREBASE_CONFIG` in `index.html` — the same project/config block as the hub — now points at thirteen-pages-project (new apiKey, authDomain, databaseURL, projectId, storageBucket, messagingSenderId, appId). Nothing else in the page changed. This page contains no reference to the old sign-in sender address (the spam-folder notes live on the hub's sign-in screen only).
- 📊 **Words-revealed keeps working:** this page's writes to `users/<uid>/stats/wordsRevealed` and `users/<uid>/trackers/words` now land in the NEW project's database, whose published rules are the same rules file as the hub's (stats owner-only, trackers public). The three existing user records (paulinzon, TesterA, Joy) were copied across in the same run.
- ⚠️ **Known consequence:** the shared session on this test origin now authenticates against the new project — a fresh sign-in on the hub is needed once; profiles/stats were copied across (under the old uids — see the hub v2.2.4 note).

---

## 🌊 [2.8.2] — 2026-12-16 — True parallax dot matrix + project bar aligned with the hub's full-width top bar (test copy)

**Status: 🏗️ BUILT LOCALLY — DEPLOYMENT PENDING.** Companion release: the hub's v2.2.2. Paul, after using v2.2.x live (16 Dec 2026): "Make dot matrix true parallax and not move regardless of scroll state", and "I like the bible.com implementation of top bar and collapsible nav bar. that it runs whole way through the top."

- 🌊 **True parallax, same as the hub's:** the canvas keeps every v2.7.7 stabiliser — fixed, sized to the large viewport (`100lvh`), GPU-promoted, resize guard ignoring height-only jitter ≤120px — so the layer itself never resizes, shifts or scrolls away. The drawn field now drifts at **0.15× the scroll distance**, lerped toward the target each frame (factor **0.12**) so it glides and never jumps; the offset **wraps modulo the grid spacing** and the grid grows one extra row above the viewport, so no gap opens at the edges and the density is identical at any scroll position. The wave rides on underneath, unchanged. `prefers-reduced-motion`: one static frame, no parallax. Both copies of `initProjectBackground()` carry identical constants — the draw math was verified identical between the two files.
- 🧭 **Project bar aligned with the hub's new full-width bar:** this page has no sidebar, and its bar already spanned the full width in flow — so this is a verify-and-align pass against the hub's `.topbar`: height 54px and padding 0 14px confirmed; the logo mark now renders at 36px with auto width and **no rounding** (exactly the hub's `.tb-logo` — it was 36×36 with rounded corners); the wordmark drops to regular weight with the accent bold kept on "Project" (it was all-bold); the **Sign in** pill and the account chip move to the hub's sizes (pill: 0.93rem/600, padding 8px 18px; chip: min-height 40px, 30px avatar). Background and border keep this page's own tokens (`--panel-bg` #FFFFFF / `--rule` #DCE5EE — the same hexes as the hub's panel/border pair, and they flip correctly in dark mode, which the hub's fixed white does not need to). Two deliberate non-changes: z-index stays 220 (stacking is per-page — here the bar only has to clear this page's own sticky banner at z 200), and the bar stays in-flow rather than fixed (there is no sidebar for it to span over, and this page's sticky reading banner measures from it).
- ✅ **Verification:** the shared jsdom suite (`/tmp/rrg-test/tests-v222.js`, recording canvas stub) ran the full parallax battery against THIS page's own copy of the background — canvas size and dot count frozen across simulated scrolls, offset tracking 0.15 × scrollY, mid-glide lerp proof, full-spacing wrap equivalence, wave still animating, height-only resize ignored, reduced-motion single static frame — plus the bar-alignment CSS statics above; **67/67 checks passed across both repos**, no page errors. The page's three inline scripts pass a syntax check.
- 📂 **Files:** `index.html` — 345,080 bytes — SHA-256 `5f44542d6c743820…` (background script + `#projBg`/bar comments, project-bar alignment). `translations.json` unchanged.

---

## 🔀 [2.8.1] — 2026-12-16 — Firebase migration: Origin now writes to the "13 Pages Project" Firebase project (test copy)

**Status: ✅ DEPLOYED — 16 Dec 2026, ~9:02 AM AEDT.** Commit `df2f57e` on `main`; Release **v2.8.1**. Companion release: the hub's v2.2.1 (commit `4357630`). Companion to the hub's v2.2.1. Paul approved route #1 on 16 Dec 2026: a NEW Firebase project (name "13 Pages Project", ID `the-13-pages-project`, number 364523147055) replaces `revelation-reciting-game` project-wide, so Firebase's sign-in emails can carry the "13 Pages Project" name. The old project is kept fully intact as a fallback.

- 🔧 **Config change (this page):** the inline `FIREBASE_CONFIG` in `index.html` — the same project/config block as the hub — now points at the-13-pages-project (new apiKey, authDomain, databaseURL, projectId, storageBucket, messagingSenderId, appId). Nothing else in the page changed.
- 📊 **Words-revealed keeps working:** this page's writes to `users/<uid>/stats/wordsRevealed` and `users/<uid>/trackers/words` now land in the NEW project's database, whose published rules are the same rules file as the hub's (stats owner-only, trackers public). The two existing user records (paulinzon, TesterA) were copied across in the same run.
- ⚠️ **Known consequence:** the shared session on this test origin now authenticates against the new project — a fresh sign-in on the hub is needed once; profiles/stats were copied across (under the old uids — see the hub v2.2.1 note).

## 🏷️ [2.8.0] — 2026-12-16 — Renamed 13 Pages Origin: new logo + favicon, the hub's top bar, tablet layout (test copy)

**Status: ✅ DEPLOYED & VERIFIED LIVE — 16 Dec 2026, ~8:23 AM AEDT.** Commits `d30972e` (root files) + `a64ba1b` (assets) on `main`; Release **v2.8.0** published as Latest: https://github.com/TestInzon/13pages-test/releases/tag/v2.8.0. Pages build Run #10 succeeded. Live checks: ✅ title reads "13 Pages Origin — TEST (Red Letter)"; ✅ hub-style top bar in place; ✅ new logo + favicon live. Part of Paul's fix list of 16 Dec 2026 (07:53 AEDT) — the items that live on this page. Companion release: the hub's v2.2.0. Paul's naming, from the same message: the reading site is renamed **13 Pages Origin** (item 9), the game is **13 Pages Showdown**, the platform stays the **13 Pages Project**.

- 🏷️ **Item 9 — Renamed, with Paul's new artwork:** the page is now **13 Pages Origin** (`<title>13 Pages Origin — TEST (Red Letter)</title>`). The favicon and header logo no longer hotlink the live site's artwork: the hub's asset set was copied into `assets/` (`logo-full.png`, `logo-icon.png`, `favicon.ico`, `favicon-16/32/48/192/512.png`, `apple-touch-icon.png`) and wired in — the favicon links point at the local set, and the header banner shows the new full logo (desktop and mobile variants). The hub's labels for this site (shelf card, sidebar) now say "13 Pages Origin" too (hub v2.2.0).
- 🧭 **Item 10 — The same top bar as the homepage:** the project bar is rebuilt to the hub's shell bar: fixed 54px, the new logo mark + "13 Pages **Project**" wordmark on the left (→ hub home), the account chip / filled **Sign in** pill on the right (chip behaviour unchanged — it still reflects the shared Firebase session / guest profile from the hub, same test origin), and the **Return to Session** pill slot in the middle (item 4: while a Showdown session is live, an orange-outlined **↩ Return to Session** pill appears here exactly as on the hub pages — the slot is always in the bar, so it fades in without moving anything). The old 📖 Read / 🎮 Reciting Game pills are gone: the hub bar has none, and mobile/tablet navigation is the new bottom tab bar (item 17). The page's own banner + reading controls below the bar are untouched.
- 📊 **Trackers plumbing (hub items 2+3):** the silent words-revealed flush now ALSO increments the small public node `users/<uid>/trackers/words` (alongside the private `stats/wordsRevealed`), so friends can be shown the words-revealed number — only when its owner allows it — without anyone reading another player's stats. Counting rules are otherwise unchanged (still silent here; the numbers show on the hub profile).
- 👆 **Item 16 — Button tap highlight fixed:** same fix as the hub — `-webkit-tap-highlight-color: transparent` on this page's interactive elements (buttons, links, selects, inputs, the chapter arrows), `touch-action: manipulation` on buttons/links, and keyboard `:focus-visible` rings drawn inside the element's bounds (`outline-offset: -2px`). No global reset.
- 📱 **Item 17 — Tablets get the mobile layout:** "(thoughts?)" — done Paul's way: the mobile layout breakpoints move from 700px to **1024px** (compact top bar and project bar, small logo, hidden side arrows, reveal shield/pad, and the chapter bottom bar), the desktop cutoff moves to 1025px, and a **Project bottom tab bar** (🏠 Home / 📖 Read / 🎮 Play — the same bar the hub shows on mobile) appears at ≤1024px. The chapter bar now sits directly ABOVE the tab bar (`bottom: 54px`), and the floating cluster, save indicator, zoom readout and reveal pad/shield offsets all rise by the tab bar's height so nothing overlaps. Desktop >1024px is unchanged. Two small queries deliberately stay at 700px: the tooltip positioning and the reading-column centring are not layout-defining and behave identically on tablets.
- ✅ **Verification:** the shared jsdom suite (`/tmp/rrg-test/tests-v220.js`, in-memory Firebase stub) covers this page: title is 13 Pages Origin; favicon resolves to the local `assets/favicon.ico` with no `13pages.github.io` hotlinks left; the bar carries the new logo mark + Project wordmark and no pills; the header logo is `assets/logo-full.png`; the Return to Session pill renders from a seeded session flag; the tab bar renders with three entries; the ≤1024px rules and the lifted chapter bar are present in the CSS; the tap-highlight fix is present. The page's three inline scripts pass `node --check`, and the hub-side suite passed 138/138 overall.
- 📂 **Files:** `index.html` — 342,353 bytes — SHA-256 `e4603897cd1127c6…`; new `assets/` folder (9 files copied from the hub repo's assets). `translations.json` unchanged.

---

## 🌊 [2.7.7] — 2026-12-16 — The dots ride the wave + scroll-twitch fix (test copy)

**Status: ✅ DEPLOYED & VERIFIED LIVE — 16 Dec 2026, ~6:18 AM AEDT.** Commit `1036b3b` on `main` (stacked on v2.7.6). Pages build succeeded; the halftone dot background confirmed rendering live. Paul, after seeing v2.7.6 live on his Galaxy Z Fold8: "The dot matrix in the background looks great! However it's twitching whenever I scroll (using fold8). Maybe it's happening bc it's not holding its position and still moving together with the elements. Maybe do a parallax effect and keep it still? Also I see the dots stay put while their colours change, beautiful! Is it possible to make it into a wave effect where the particles are moving like a wave?" — with a particle-wave reference video (https://m.youtube.com/watch?v=ndG2GfXDQ-c). The hub gets the identical upgrade as its v2.1.1 — same algorithm, same constants, both copies of `initProjectBackground()` kept in sync.

- 🌊 **Real wave motion:** until now the dots sat on their grid points and only their size/opacity pulsed. Now each dot's position is displaced by the same travelling wave field: `phA = x·0.011 − t·0.00042`, `phB = y·0.013 + t·0.00031`, `phD = (x+y)·0.005 − t·0.00021`; vertical drift `dy = ampY·(0.55·sin phD + 0.45·sin phA)` with `ampY = 0.18 × grid spacing`, sideways sway `dx = ampX·sin(phB + 1.3)` with `ampX = 0.09 × spacing`. Radius (0.7–2.2 px) and alpha (0.04–0.13) still follow the combined phase `n = (sin phA + sin phB + sin phD + 3)/6`, and the vertical drift is in phase with the diagonal brightening — so a crest visibly lifts, swells and brightens as it travels diagonally across the field, like the reference. Amplitudes scale with the grid spacing, so the drift is a few pixels at any screen size: motion, not migration. Still a whisper — same pale Muse blue (`#0064D1` / `#4C9AFF`), same centre-column fade (×0.35), same ~30 fps, DPR ≤1.5, ~4,200-dot cap, pause on hidden tab.
- 🐛 **Scroll twitch killed (Fold8/mobile):** the twitch was the fixed canvas being resized mid-scroll — on mobile, the URL bar showing/hiding changes the viewport height, and the old handler rebuilt the whole grid on *every* resize (150 ms debounce), repainting the field at a new size as Paul scrolled. Stabilisers: (1) the canvas layer is sized to the **large viewport** — `height: 100lvh` after the `100%` fallback — so URL-bar show/hide cannot change its box; (2) the resize handler (now 250 ms debounce) **ignores height-only changes of ≤120 px** and rebuilds only on a width change or a genuine height change >120 px (rotation, fold/unfold); (3) `transform: translateZ(0)` + `will-change: transform` keep the layer on its own compositor surface. No literal scroll parallax — Paul's "keep it still" is honoured: the layer is rock-steady under scroll and the only motion is the wave inside the pattern.
- ♿ **`prefers-reduced-motion`** still gets exactly one static frame — now drawn at the same settled phase (t=1400), so the still frame shows the wave's displaced, crested shape rather than a flat grid.
- ✅ **Local verification (new jsdom harness `/tmp/rrg-test/bg-wave-test.js`, recording canvas stub): 43/43 checks passed across both repos** — on this page: multiple full frames of exactly the grid count (1,452 dots at 1024×768); >80% of dots measurably moved between frames; every dot's displacement within the amplitude bound (|dx| ≤ 0.09×spacing, |dy| ≤ 0.18×spacing) with real amplitude (max |dy| > 1 px); resize guard — height-only −80 px left the canvas untouched, −200 px rebuilt, width change rebuilt; reduced motion drew exactly one wave-displaced frame and never looped; no page errors. The hub pages (home/index/game/settings) passed the same movement/bounds/error checks against the shared `app-common.js` copy.
- 📂 **Files:** `index.html` — 338,281 bytes — SHA-256 `154e743dff4e76b2…` (only the `#projBg` CSS block and the `initProjectBackground()` script changed). `translations.json` unchanged.

---

## 🌊 [2.7.6] — 2026-12-16 — Animated halftone wave background (test copy)

**Status: ✅ DEPLOYED & VERIFIED LIVE — 16 Dec 2026, ~5:35 AM AEDT.** Commit `f5ad491` on `main` (v2.7.4–v2.7.6 in one commit); Release **v2.7.6** published as Latest: https://github.com/TestInzon/13pages-test/releases/tag/v2.7.6. Pages build Run #7 succeeded. Live checks: ✅ pale-blue bar in place; ✅ no "Words revealed" text anywhere; ✅ halftone dot background visible. Paul, on the voice call of 16 Dec 2026: he likes "an animated halftone dot grid or 3D particle wave" — the After Effects look made with CC Ball Action + Turbulent Displace, or Trapcode Form — and wants it as a background for the 13 Pages Project as a whole: "a very very light undertone of something animated and a little bit wavy to make the place feel lively."

- 🌊 **The web equivalent, built as one self-contained snippet:** a `<canvas id="projBg">` as the first element in `<body>`, a small `#projBg` CSS block, and one `initProjectBackground()` script — a grid of dots in pale Muse blue (`#0064D1` light theme, `#4C9AFF` dark) whose radius (~0.7–2.2 px) and alpha (~0.04–0.13) undulate under three combined slow sine fields, a travelling wave at ~30 fps. Dots are faintest behind the central reading column (strength ×0.35 at the centre line, easing to full at the edges), so the text sits on the quietest part of the field.
- 🎨 **The reading experience is untouched:** the canvas is `position: fixed; z-index: -1; pointer-events: none` behind everything — the body's own parchment background paints beneath it, and every panel (project bar, top banner, control bar, cards) keeps its own opaque background exactly as before. Text contrast and the blackout bars are unchanged; the wave only shows through where the page was already transparent parchment.
- 🐢 **Performance & manners:** grid spacing scales with viewport area so the dot count stays under ~4,200; DPR capped at 1.5; the loop **pauses when the tab is hidden** (`visibilitychange` + `cancelAnimationFrame`) and resumes on return; **`prefers-reduced-motion`** gets one still frame of the wave and no animation (and no fade); light/dark theme switches are followed live (a MutationObserver on `data-theme` repaints the still frame for reduced-motion users).
- 📐 **No-snapping rule honoured:** fixed position means the layer can never shift layout, and it **fades in over 1.6 s** on load instead of popping.
- 📌 **Shared Project pattern:** this snippet is the 13 Pages Project's background pattern — the hub pages adopt it later by including the same canvas + CSS + `initProjectBackground()` (noted here so the adoption is a copy, not a redesign).
- ✅ **Local verification (jsdom harness, canvas stubbed with a recording 2D context): 24/24 checks passed** — no page errors before or after; existing-element structure unchanged (tag census across 20 tag types; project-bar and top-bar markup byte-identical; body background identical; word-span counts within the page's own run-to-run noise — the unmodified page's blackout seeding varies by ~10 spans between its own loads, proven by loading the pre-edit file twice); canvas is the first body element, computed `position: fixed`, `z-index: -1`, `pointer-events: none`, and fades in; the loop drew ~109k dot-arcs in the first seconds, grew by **0** during 450 ms hidden, and resumed on visible; under reduced motion exactly one frame (1,452 dots at 1024×768) was drawn and never looped. Static checks confirm the `visibilitychange` pause, `prefers-reduced-motion` handling in JS and CSS, the density cap and the theme-aware palette in the shipped code.
- 📂 **Files:** `index.html` — 335,857 bytes — SHA-256 `0b4c21cc77714bd9…` (canvas element + `#projBg` CSS + `initProjectBackground()` only; no existing element, rule or script changed). `translations.json` unchanged.

---

## 🔤 [2.7.5] — 2026-12-16 — Lexend font, project-wide (test copy)

**Status: ✅ DEPLOYED & VERIFIED LIVE — 16 Dec 2026, ~5:35 AM AEDT** (deployed with v2.7.4–v2.7.6, commit `f5ad491`, under the v2.7.6 release). Paul, on the voice call of 16 Dec 2026: "let's use this font project wide" — sending the Lexend specimen page (https://fonts.google.com/specimen/Lexend). Lexend is now the typeface across the whole 13 Pages Project (this reading page and the game hub, which gets the same change as its v2.0.6).

- 🔤 **Lexend loaded from Google Fonts** in the page head: preconnect to `fonts.googleapis.com` / `fonts.gstatic.com`, then the Lexend stylesheet at weights 300–800 with `display=swap`.
- ✍️ **Every font stack updated:** all 21 `font-family` declarations in `index.html` (body, reading text, controls, headings — the file uses the one shared stack throughout) now read `'Lexend', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`, keeping the previous system stack as the fallback. No serif display font reintroduced.
- 📐 **No sizes or weights remapped** — Lexend covers every weight in use, and no dimensions changed, so the swap can't shift the layout (Paul's no-snapping rule).

---

## 🐛 [2.7.4] — 2026-12-16 — Word Count button dead on mobile: long-press tooltip was swallowing the tap (test copy)

**Status: ✅ DEPLOYED & VERIFIED LIVE — 16 Dec 2026, ~5:35 AM AEDT** (deployed with v2.7.4–v2.7.6, commit `f5ad491`, under the v2.7.6 release). Paul, live-reviewing on the voice call of 16 Dec 2026 (~04:49 AEDT): the Word Count button on the mobile website does nothing when toggled. Diagnosis (verified): the toggle logic itself was fine — click tests flip `body[data-wc]` on/off with no errors on both this copy and the live v2.5.2 file. The failure was in `setupTooltip`'s touch path: a press held ≥500 ms fired the long-press tooltip, and the `touchend` handler then `preventDefault`ed the click, so the toggle never fired. A deliberate press on the small mobile button commonly crosses 500 ms, so the button felt completely dead (the same trap sat under the theme and Sealed buttons, which share `setupTooltip`).

- 🔧 **The touch path now makes the decision itself** (all three tooltip buttons): a **short press always toggles** — `touchend` fires the button's own click exactly once and swallows the browser's synthetic click (via `preventDefault` plus a guarded capture-phase click listener with a 500 ms window, so the tap can never double-fire); a **long press (threshold raised to ~600 ms)** shows the tooltip and does **not** toggle; a press that turns into a scroll/swipe never toggles. Desktop mouse behaviour (click toggles, hover tooltip) is unchanged, and exam-mode locking is untouched (the toggle functions still guard `globalPct==='exam'`, and a disabled button is never fired).
- ✅ **Test results** (jsdom harness with a controllable fake clock and simulated touch sequences): plain click toggles (re-run of the original test) ✅; short press toggles exactly once with the stray synthetic click swallowed ✅; short press shows no tooltip ✅; long press shows the tooltip in touch mode and does not toggle ✅; outside tap closes the tooltip ✅; scroll/swipe gesture does not toggle ✅; plain click still toggles afterwards ✅; the theme button (same code path) toggles exactly once on a short press ✅; no page errors ✅ — **11/11 pass**.

---

## 🔎 [2.7.3] — 2026-12-16 — Words-revealed tracker leaves the reading page (test copy)

**Status: ✅ DEPLOYED & VERIFIED LIVE — 16 Dec 2026, 4:51 AM AEDT.** Commit `d7fb7d4` on `main`. Live checks: ✅ pale-blue banner bar still in place; ✅ no "Words revealed" text anywhere on the page; ✅ a blackout reveal still works silently (the chapter counter moved 0/116 → 1/116 with nothing displayed). Paul, on the voice call of 16 Dec 2026 (~04:40 AEDT): "We don't need to show the words revealed tracker on the actual 13 Pages site — it can just be in the homepage." The visible "🔎 Words revealed: N" counter is removed from the reading page's control bar (element + its CSS). **Counting itself is unchanged**: blackout reveals still count once per word per verse display and still accumulate into `users/<uid>/stats/wordsRevealed` (and the local total) — the number now displays only where Paul wants it, on the project homepage's profile personal trackers. Test copy only.

---

## 🔧 [2.7.2] — 2026-12-16 — Banner tint v2: the bar behind the logo goes pale blue (test copy)

**Status: ✅ DEPLOYED & VERIFIED LIVE — 16 Dec 2026, 4:24 AM AEDT.** Commit `2cb71d0` on `main` ("v2.7.2 — Banner tint v2: pale-blue bar behind the logo (test copy)"). Live check on https://testinzon.github.io/13pages-test/: ✅ the bar behind the logo reads pale blue (soft blue-grey gradient), clearly distinct from the white project bar above it, no longer a white block; ✅ logo artwork crisp (gold figure, green Alpha/Omega, red/blue book); ✅ reading view intact (Rev 1, blackout words, Words revealed counter visible). ⚠️ **Correction to v2.7.1's premise:** the live check of v2.7.1 (16 Dec 2026, 4:20 AM AEDT, commit `6a32530`) showed the tint had **no visible effect** — because the logo PNG is **transparent** (77% of its pixels are fully transparent; there is no white in the image to blend). The white Paul saw was the **top bar's own background** (white `--panel-bg`) showing through the transparent logo. v2.7.2 fixes the actual source: the `.top-bar` gradient now runs from the pale-blue inset (`--parchment-dark`, #EAF1F8) to the page colour (`--parchment`), so the whole banner area reads pale blue like the rest of the page, in both themes (the dark variables map to the dark blues). The ineffective `mix-blend-mode` rule from v2.7.1 is removed. Test copy only.

---

## 🔧 [2.7.1] — 2026-12-16 — Banner tint: logo blends into the bar (test copy)

**Status: ✅ DEPLOYED 16 Dec 2026, 4:20 AM AEDT (commit `6a32530`) — ⚠️ tint ineffective, superseded by v2.7.2 (see the correction there).** Paul, reviewing the test copy on the voice call of 16 Dec 2026 (~04:10 AEDT), found the top banner's white background jarring against the pale-blue page — "a white square on top of light blue" — and chose the tint option: in **light mode** the logo blends into the top bar's pale-blue gradient (`mix-blend-mode: multiply` on `.logo-img`). Also fixed while here: the mobile logo pointed at a local `logo.png` that doesn't exist in this repo (the "broken banner image" seen in the v2.7.0 live checks) — it now uses the same live-site logo URL as the desktop banner (that part works). Test copy only.

---

## 🎨 [2.7.0] — 2026-12-16 — Meta Muse retheme + 🧭 project bar + 🔎 words-revealed counter

**Status: ✅ DEPLOYED & VERIFIED LIVE — 16 Dec 2026, 3:44 AM AEDT.** Commit `1979fd3` on `main` ("v2.7.0 — Muse retheme, project bar and words-revealed counter (test copy)"); Release **v2.7.0** published as Latest. Live checks on https://testinzon.github.io/13pages-test/: ✅ Muse theme serving (white/pale blue-grey, blue pills, sans); ✅ project bar with Read active and a Sign in link; ✅ blackout reveals work and the counter counted 0 → 4 for three clicked spans (one span held two words) and persisted across blackout changes and a page reload (local total — the checking browser was not signed in, so the Firebase write path is still to be smoke-tested with a signed-in session); ✅ red letters confirmed live at Rv 1:17–18. The bar's hub links (home.html / game.html on the game repo) return 404 until the game site's v2.0.0 deploys — expected, they light up then. Test copy only — the live 13 Pages site is untouched, as always.

### 🎨 Changed — full retheme to the Meta Muse app design language
- The whole page now uses the **same Muse theme as the Revelation Reciting Game site**, so the two feel like one family: clean white / very pale blue-grey background (`#F7FAFC` page, white panels), near-black ink (`#101418`), pale blue-grey panels and insets (`#EAF1F8` / `#EFF5FB`), **Muse blue `#0064D1`** accent (hover `#0053AE`), **pill-shaped buttons**, white cards with 1px `#DCE5EE` borders and soft cool shadows, and clean system sans typography throughout (the EB Garamond / Cinzel webfonts are gone).
- The theme is a pure variable remap: every colour flows through the site's existing CSS variables, so **no content and no behaviour changed** — reading view, blackout mode, translation switching (NIV 2011 / NIV 1984 / Korean), search/navigation all work exactly as in v2.6.0 (verified by a seeded DOM-equivalence check: the rendered word spans are byte-for-byte identical to v2.6.0 in all three translations, reading and blackout views).
- 🔴 **Red-letter mapping untouched:** Jesus' words stay `#C0272D` on the light theme; the dark-mode toggle is kept and now maps to a Muse-style dark (deep blue-grey `#0D141B` page, `#131D27` panels, Muse blue `#4C9AFF` accent, softer red `#FF7A6E`). Spot checks passed: Rv 1:18–20 fully red, Rv 2:1 red only from "These are the words of him who…", Rv 22:20 only "Yes, I am coming soon." red — in all three translations; the v2.6.0 📌 speaker decisions (Rv 1:8, 21:5 etc. left ink) are preserved.
- Test-copy markers unchanged: "TEST" title wording stays; GoatCounter analytics stays removed.

### ✨ Added — 🧭 project navigation bar + ← Home (navigation research, 16 Dec 2026)
- A slim Muse-themed **project bar** (~54px) at the very top, the same shell the game hub uses: **project mark at left** (click = Home, to the hub's homepage), **📖 Read** shown as the active Muse-blue pill, **🎮 Reciting Game** link, and at far right the **player's avatar + username chip** when a session exists (linking to the hub's Settings) — or a subtle **Sign in** link when there is none. No identity is ever faked: the chip only appears for a real Firebase session or the hub's guest profile stored on this origin.
- One quiet **← Home** link at the top of the reading content for people who arrive directly on a chapter (cold entry) — it points at the hub homepage URL, never at `history.back()`.
- **No sidebar** (research recommendation: three destinations don't earn one, and the reading site needs its width).

### ✨ Added — 🔎 "Words revealed" counter
- Counts each word uncovered in blackout mode **once per display of its verse** — re-hiding and re-revealing the same word in the same panel build doesn't count again; a rebuilt panel (translation, level or randomise change) is a new display. Reveals restored from the saved state on page load are not counted (no uncovering happens). A small unobtrusive counter sits in the controls row ("🔎 Words revealed: N") so the count can be seen working.
- Wired to the **same Firebase project as the game** (`revelation-reciting-game`, config values reused from the game's `firebase-config.js`): for a signed-in player the count accumulates into **`users/<uid>/stats/wordsRevealed`** — the exact field the game hub reads for the profile counter (Paul's setting to hide the counters lives on the hub profile, not here). Writes are batched (2.5s debounce, flushed on tab hide/close) using `ServerValue.increment`; the current rules already permit the owner write.
- **Limitations (test version):** no sign-in UI is built into this page — it writes to a Firebase session only if one already exists in this browser (on the shared test origin, signing in on the hub genuinely carries here). Signed-out visitors keep a **localStorage-only** running total. A local total built up before signing in stays local; on sign-in the display adopts the database total if it is larger. If Firebase is unreachable, counting continues locally with no error shown.

### 📌 Decisions
- 📌 **One family look (Paul, 16 Dec 2026):** the 13 Pages theme is changed to match the game site's Meta Muse design, on the test copy first — the live site is not touched.
- 📌 **"The 13 Pages project" (Paul, 16 Dec 2026):** the whole system — hub, the 13 Pages reading site (the main part) and the Reciting Game (one part) — is framed as the **13 Pages project**; this bar is its shared shell.
- 📌 **Navigation (research, 16 Dec 2026):** hub-and-spoke with a thin shared top bar and a labelled ← Home in each part; no sidebar; in-app Home links always point at the hub's real URL.
- 📌 **Cross-origin note:** against the **live** 13 Pages origin (`13pages.github.io`) this continuity is **visual only** — a Firebase session cannot cross origins, so nothing is shared silently. On the **shared test origin** (`testinzon.github.io`) the session genuinely carries across hub, game and this test copy.

### 📂 Files
- `index.html` — 327,698 bytes — SHA-256 `e2762b59e4cba52f7f700658a92ad114df77b70724ff9cc4ca5a7141734175e5` (retheme + project bar + counter; the Firebase compat SDKs load from Google's CDN, no new local files)
- `translations.json` — **unchanged** from v2.6.0 — 199,824 bytes — SHA-256 `6d98d576ffc12fcfd5b892f542ca61f04f61a7dcd193e9afa02ec493a3d71710`
- `CHANGELOG.md` — this entry.

### ✅ Local verification (jsdom harness, 39/39 passed)
- Seeded DOM equivalence vs v2.6.0 (identical word-span structure, all translations, reading + 100% blackout); red-letter spot checks via the page's own mapping (Rv 1:18–20, 2:1, 22:20; Korean 22:20); computed colours in light (body `#F7FAFC`, Jesus `#C0272D`) and dark (body `#0D141B`, Jesus `#FF7A6E`); blackout reveal click-through.
- Project bar renders; project mark → hub home URL; **📖 Read is the active pill** (computed background Muse blue `#0064D1` light / `#4C9AFF` dark) and the only active pill; 🎮 link → hub `game.html`; **← Home target is exactly the hub homepage URL**; no `history.back`, no sidebar; no-session state shows Sign in and no chip; a hub guest profile in localStorage renders the chip with that name/avatar, linking to hub Settings.
- Counter: display starts at the stored total; clicking a hidden line in blackout added its 5 words once; hide + re-reveal in the same display added nothing; after a panel rebuild, revealing counted again; localStorage total matched the display throughout. (Live Firebase write not exercised locally — SDK is network-blocked in the harness; the write path is code-reviewed against the published rules.)

---

## 🚀 [2.6.0] — 2026-12-12 — Test copy created + 🔴 Jesus' words in red

> 🏷️ **Numbering (Paul, 12 Dec 2026):** this project goes off the live site's existing version history — live is v2.5.2, so this red-letter test starts at **v2.6.0**.

### ✨ Added
- Full test copy of the live 13 Pages `index.html` (Revelation, all 22 chapters; translations NIV 2011, NIV 1984, Korean; blackout memorising mode and scoring unchanged from live).
- 🔴 **Red-letter colouring — the words of Jesus are now shown in red** (`#c0272d` on the light theme, `#ff7a6e` on the dark theme), in all 3 translations:
  - 📖 **62 verses per translation** carry red words, worked out verse by verse from the text itself (word ranges are stored per translation, so the Korean red starts and ends at the Korean wording, not the English).
  - Full red verses: Rv 1:18–20; **all of Rv 2–3 from verse 2 of each chapter** (the seven letters are Jesus dictating); Rv 16:15; Rv 22:12, 22:13.
  - Part-red verses (only Jesus' words coloured, the narration stays ink):
    - Rv 1:11 — from "Write on a scroll…"
    - Rv 1:17 — from "Do not be afraid…"
    - Rv 2:1, 2:8, 2:12, 2:18, 3:1, 3:7, 3:14 — from "These are the words of him who…" (the "To the angel of the church in … write:" address line stays ink)
    - Rv 22:7 — the whole saying, stopping before the Korean reporting tail "하시더라/하더라"
    - Rv 22:16 — "I, Jesus, have sent my angel…" (Korean stops at "…새벽별이라", before "하시더라")
    - Rv 22:20 — only "Yes, I am coming soon." — "Amen. Come, Lord Jesus." is John's reply and stays ink.
  - Red applies in normal reading and when a hidden word is revealed in blackout mode; still-hidden words stay hidden.

### 🔧 Changed (test copy only, live site untouched)
- Page title: "13 Pages — TEST (Red Letter)".
- Logo and favicon load from the live site (13pages.github.io) so the test copy shows the real branding without duplicating the image files.
- GoatCounter analytics script removed, so test visits don't pollute the live site's visitor counts.

### 📌 Decisions — speakers NOT coloured red in v2.6.0 (Paul to confirm or overturn)
- Rv 1:8 — "I am the Alpha and the Omega," says **the Lord God** — left ink (not clearly Jesus speaking).
- Rv 18:4–20 — a voice from heaven ("Come out of her, my people…") — left ink (speaker not identified as Jesus).
- Rv 21:5–8 — the One seated on the throne ("I am making everything new!") — left ink (God on the throne, not identified as Jesus in the text).
- Rv 11:12 and Rv 14:13 — voices from heaven — left ink.
- Angels, elders, the Spirit and the bride, and the crowds — never red.

### ⚠️ Known issues / notes
- Korean letter openings (Rv 2:1 etc.): the red segment runs to the end of the Korean verse, which ends with "…이가 가라사대" ("…says") because of Korean sentence order — a translation-syntax quirk, noted rather than hidden.
- Opening quotation marks and punctuation sit outside the word spans in the site's code, so a quote mark next to a red word can stay ink-coloured.
- This test copy is a snapshot of the live site as at 11 Dec 2026; later live-site changes won't appear here automatically.
