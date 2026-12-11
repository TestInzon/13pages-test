# 13 Pages — TEST copy (Red Letter) — Version History

A test copy of the live 13 Pages site (13pages.github.io), hosted on the TestInzon test account so the live site is never touched while experimenting.
Version controlling follows Paul's standard rule (12 Dec 2026): every change + commit gets a version bump and a detailed entry in this file, in the same commit, with clear formatting and emojis to prioritise visibility.

- 🧪 **Test site:** https://testinzon.github.io/13pages-test/
- 📦 **Repository:** https://github.com/TestInzon/13pages-test (branch: `main`)
- 🌐 **Live site it copies:** https://13pages.github.io/ (13Pages account) — unchanged by anything here
- 🏷️ **Base version:** live 13 Pages **v2.5.2** — the copy's `index.html` is byte-identical to live at snapshot (blob `0e43bfc`), whose latest commit is `64ad56a` "13pages_v2.5.2 (Line-by-Line Hiding + Competency Exam 2026)", 12 Sep 2026. 📌 Paul, 12 Dec 2026: the live repo's commit details are its existing changelog — a changelog built from all 20 live commits (41bd4d7 Initial, 13 Apr 2026 → v2.5.2) is saved at `~/workspace/github/13pages/CHANGELOG-from-commits.md`, ready to add to the live repo on his sign-off.
- 👤 **Owner account:** TestInzon (Google sign-in via paulinzon2@gmail.com; connector write access is blocked on this account — uploads go by browser upload)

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
