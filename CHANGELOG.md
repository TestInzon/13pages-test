# 13 Pages — TEST copy (Red Letter) — Version History

A test copy of the live 13 Pages site (13pages.github.io), hosted on the TestInzon test account so the live site is never touched while experimenting.
Version controlling follows Paul's standard rule (12 Dec 2026): every change + commit gets a version bump and a detailed entry in this file, in the same commit, with clear formatting and emojis to prioritise visibility.

- 🧪 **Test site:** https://testinzon.github.io/13pages-test/
- 📦 **Repository:** https://github.com/TestInzon/13pages-test (branch: `main`)
- 🌐 **Live site it copies:** https://13pages.github.io/ (13Pages account) — unchanged by anything here
- 🏷️ **Base version:** live 13 Pages **v2.5.2** — the copy's `index.html` is byte-identical to live at snapshot (blob `0e43bfc`), whose latest commit is `64ad56a` "13pages_v2.5.2 (Line-by-Line Hiding + Competency Exam 2026)", 12 Sep 2026. 📌 Paul, 12 Dec 2026: the live repo's commit details are its existing changelog — a changelog built from all 20 live commits (41bd4d7 Initial, 13 Apr 2026 → v2.5.2) is saved at `~/workspace/github/13pages/CHANGELOG-from-commits.md`, ready to add to the live repo on his sign-off.
- 👤 **Owner account:** TestInzon (Google sign-in via paulinzon2@gmail.com; connector write access is blocked on this account — uploads go by browser upload)

---

## 🔎 [2.7.3] — 2026-12-16 — Words-revealed tracker leaves the reading page (test copy)

**Status: 🏗️ BUILT LOCALLY — DEPLOYMENT PENDING.** Paul, on the voice call of 16 Dec 2026 (~04:40 AEDT): "We don't need to show the words revealed tracker on the actual 13 Pages site — it can just be in the homepage." The visible "🔎 Words revealed: N" counter is removed from the reading page's control bar (element + its CSS). **Counting itself is unchanged**: blackout reveals still count once per word per verse display and still accumulate into `users/<uid>/stats/wordsRevealed` (and the local total) — the number now displays only where Paul wants it, on the project homepage's profile personal trackers. Test copy only.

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
