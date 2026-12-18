# PRD UX Digest — Vention Holiday Invaders (FF-1)

Source: `_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md` (status final, 2026-12-15). Behavior only, no visual styling. `[A]` = PRD-tagged assumption.

## 1. Form factor, platform, input, constraining NFRs

- Desktop web browser only, publicly reachable, online-only `[A]`; no offline play (§7, D-14).
- Mobile/tablet/touch unsupported; a notice must say so (NFR-COMP-2, §8, §2.2).
- Min viewport 1280×720; playfield scales keeping aspect ratio (NFR-COMP-2).
- Browsers: latest 2 of Chrome/Edge/Firefox (Win+macOS), Safari macOS `[A]` (NFR-COMP-1).
- Input: keyboard only. Left/Right + A/D move, Space fires, P or Esc pauses; no mouse/gamepad in gameplay R1 `[A]` (FR-8).
- 60 FPS incl. Boss Levels on mid-range laptop (NFR-PERF-1); key press applied next frame (NFR-PERF-2).
- Login page interactive ≤3 s; per-mode Skin loads on first choice with a loading indicator, ≤5 s (NFR-PERF-3).
- API calls (Leaderboard, Run-start, Boss-defeat, submit, Checkpoint) ≤500 ms p95 (NFR-PERF-4).
- Menus and Login page fully keyboard-operable, WCAG 2.1 AA contrast; gameplay has mute + separate music/SFX volume; no color-blind palette R1 `[A]` (NFR-A11Y-1).
- No full-screen flashing >3/s, incl. fireworks/lasers (NFR-A11Y-2).
- English only, all text externalized (NFR-EVO-3, D-15).
- Only strictly-necessary storage (session); no cookie banner `[A]`; no local storage of pending submissions (FR-23, FR-12).
- Email never shown to other Players; Leaderboard visible only to logged-in Players (NFR-PRIV-1).
- Content light-hearted, cartoon style, 16+ audience (NFR-LEG-2).

## 2. Information architecture (§6 + implied)

Named in §6 (7 surfaces):
1. **Login page** — email/password login, "Continue with Google", Register, Forgot password, links to Privacy Notice + Terms of Use (§6, FR-2, FR-3, FR-23).
2. **Onboarding step** (new Accounts, email or Google) — 16+ confirmation, Terms + Privacy acceptance, Display Name (§6, FR-3, FR-23).
3. **Mode Select** (home) — 3 mode tiles each with Checkpoint, Banked Score, Best Score; verify-email banner (+ resend) for unverified; links to Leaderboard and Account menu (Logout, Delete account) (§6, FR-1, FR-6, FR-23).
4. **Game screen** — playfield + HUD (mode, Level, Run Score, Lives, active Power-ups with time remaining); Pause overlay (Resume, Quit) (§6, FR-12, FR-13, FR-19).
5. **End screens** — Game Over / "More levels coming soon" / "Mode complete": Run Score, Best Score, Level reached; Retry, Mode Select, Leaderboard (§6, FR-13, FR-18).
6. **Leaderboard** — filter (Overall + 3 modes), top 100, own row highlighted or pinned (§6, FR-20, FR-21).
7. **Admin tool** (Admin only) — moderation, Display Name renames, rejected-submission log (§6, FR-25, NFR-SEC-5).

Implied by FRs/NFRs (9 more):
8. **Registration form** (email, password, Display Name, bot check; links Privacy/Terms) (FR-1, FR-23, FR-26).
9. **Forgot password** (email + bot check, uniform confirmation) (FR-4).
10. **Set new password** (reset-link landing) (FR-4).
11. **Link expired** state (reset and verification links) with request-new action (FR-4, UJ-2, FR-1).
12. **Email verification landing** (link result) (FR-1).
13. **Account menu + Delete-account confirmation** (FR-23).
14. **Forced rename** blocking step after Admin rename (FR-25).
15. **Unsupported device/viewport notice** (NFR-COMP-2).
16. **Mode-entry choice + Skin loading** (Start from Level 1 / Continue; loading indicator) (FR-6, NFR-PERF-3).

Plus non-screen messaging: "score could not be verified" (FR-24), submission retry state (FR-12).

## 3. User journeys (condensed)

- **UJ-1 Olga, first Christmas Run.** Team chat link → Chrome laptop → Login page → "Continue with Google" → confirm 16+, accept Terms/Privacy, choose Display Name → Mode Select → Christmas / New Year → Level 1 (Santa, party poppers vs devils). Climax: first Formation clears, "Level 2" appears with score. Resolution: loses 3rd Life on Level 4; Game Over shows Run Score + new Best Score, already on Leaderboard. Edge: declines Google consent → Login page with neutral message → email registration; scores reach Leaderboard only after verification (FR-1, FR-3, FR-6, FR-18, D-6).
- **UJ-2 Pavel resets password.** Login page → "Forgot password?" → bot check + email → reset email → link → new password → logged in. Edge: expired/used link → "link expired" + request new (FR-4).
- **UJ-3 Olga returns, beats L20 Boss.** Persistent session → Mode Select → Christmas tile "Continue from Level 11 — 18,400 pts" (Banked Score) → Run Score starts 18,400 → L20 Boss with health bar + attack patterns. Climax: Boss destroyed, Boss bonus added, Checkpoint → 21, Run Score banked. Resolution: dies on L23; Best Score updates; next Continue from L21 with new Banked Score (FR-6, FR-15, FR-16).
- **UJ-4 Marina checks standing.** Leaderboard defaults Overall; Overall = sum of 2 per-mode Bests, rank 143 → own row pinned at bottom. Switches filter to Saint Valentine's Day → rank 37, highlighted in list (FR-20, FR-21).

## 4. Feature-area behaviors, states, messages, rules

### 4.1 Accounts & Login
- Register fields: valid email, password (≥8 chars, not common) (NFR-SEC-2), unique Display Name, bot check, 16+ confirm, Terms+Privacy accept; success → logged in → Mode Select (FR-1).
- Duplicate email error: "An account with this email already exists — log in or reset your password" (FR-1).
- Display Name: unique, 3–20 chars `[A]`, profanity filter; field-level error on fail (FR-1, FR-3, FR-26).
- Verification email single-use, 24 h `[A]`; resend from Mode Select; rate-limited (FR-1, FR-26).
- Unverified: can play, progress saved, not on Leaderboard; Mode Select banner "Verify your email to join the Leaderboard"; on verify, existing Bests appear (FR-1, D-6).
- Login error: one generic message, no field hint (FR-2). 5 fails → 15 min throttle `[A]` — UI needs throttled state (FR-2, NFR-SEC-3).
- Session persists 30 days of inactivity `[A]`; Logout → any game screen redirects to Login (FR-2).
- Google: first login creates Verified Account, then onboarding (16+, Terms, Display Name) before Mode Select (FR-3). Auto-link to matching Verified email Account; takeover of matching unverified Account (password removed, other sessions ended) (FR-3, D-7, D-18).
- Google email unverified → no Account, ask to use email registration (FR-3). Cancel/deny → Login page, neutral message (FR-3, UJ-1).
- Forgot password: bot check; same confirmation regardless of Account existence; link 60 min `[A]`; used/expired → "link expired" + request new; success → logged in, Account Verified, other sessions ended (FR-4).
- Access control: unauthenticated deep link → Login → back to requested screen; no guest path (FR-5, D-2).

### 4.2 Modes & Skins
- Three tiles always available regardless of date (FR-6, D-5).
- Tile shows Checkpoint Level, Banked Score, Best Score (FR-6).
- Actions: always **Start from Level 1**; **Continue from Level N (Banked Score)** when Checkpoint >1 and Available (FR-6).
- Locked: Checkpoint beyond Last Available Level (e.g. 31) → Continue disabled + "New levels coming soon"; Start enabled (FR-6, FR-13).
- Completed: after L100 Boss → "Mode complete", Continue hidden, Start enabled (FR-6, D-10).
- Everything in-game from the active Skin only; spread-shot uses mode's second Weapon, no extra controls (FR-7, D-20).
- Hero/weapons: Christmas — Santa sleigh, party poppers/fireworks, devils; Valentine — Saint Valentine, hearts/heart volley `[A]`, bonfires; Defender — red-star starship, missiles/lasers, enemy starships (§4.2, FR-7).
- First choice of a mode loads its Skin with indicator (NFR-PERF-3).

### 4.3 Gameplay & HUD
- Hero clamped to playfield; fire rate capped, 1–2 Hero Projectiles in flight `[A]` (FR-8).
- Formation steps down on edge; Enemy hit costs a Life; Enemy reaching Hero line = immediate Game Over regardless of Lives (FR-9, FR-18).
- 4 Cover Shields `[A]`, fresh each Level incl. Boss Levels, erode progressively (FR-10, D-21).
- Bonus Target crosses top at random in non-Boss Levels; points shown at its position (FR-11, FR-17).
- Pause freezes all gameplay/timers; offers Resume, Quit; auto-pause on tab blur `[A]` (FR-12).
- Quit ends Run, submits Run Score; Checkpoint/Banked unchanged (FR-12).
- Failed final submission retried while game open; lost on reload `[A]`; mid-play interruption → abandoned, later points not counted (FR-12, NFR-REL-1).
- HUD always: Holiday Mode, Level, Run Score, Lives; timed Power-ups with time remaining (FR-13, FR-19).
- Life loss → respawn with ~2 s invulnerability `[A]` (FR-18).

### 4.4 Levels, Bosses, Checkpoints
- R1: Levels 1–30 per mode (27 standard + 3 Boss) (FR-13, D-9).
- Clear Level N < Last Available → N+1 keeping Lives + score (FR-13). Clear Last Available → end: "More levels coming soon" (<100) or "Mode complete" (=100); nothing after 100 (FR-13, D-10).
- Difficulty rises within Level as Formation thins; between Levels alternates speed / fire rate (FR-14, D-19).
- Boss Level: single Boss, visible health bar, ≥2 attack patterns `[A]`, shields present, no Enemies, no Bonus Targets (FR-15, D-21).
- Boss defeat (server-validated): Checkpoint → 10k+1 if higher (cap 100; L100 → completed), Banked Score = Run Score incl. Boss bonus; saved immediately (FR-15, NFR-REL-1).
- Replay of the Checkpoint Boss: Banked = max(saved, current) (FR-15). Lower Boss changes nothing; Checkpoint never moves back (FR-15).
- Banked Score ≤ Best Score always; Best raised at Boss defeat if Banked exceeds it (FR-15, FR-16).
- Continue = Checkpoint Level, 3 Lives, Run Score = Banked; Start = L1, score 0, Checkpoint/Banked kept (FR-16, D-3, D-8).
- Same progress on any desktop browser (FR-16).

### 4.5 Scoring, Lives, Power-ups
- Tougher Enemy types worth more; bonuses for Bonus Target, Boss, Level clear; Boss bonus > any Level-clear bonus; same table across modes `[A]` (FR-17).
- Run end submits score; Best updated if exceeded (FR-17).
- 3 Lives start; extra Life every 10,000 pts `[A]`, not for milestones already in Banked Score; cap 5 `[A]` (FR-18).
- End screens show Run Score, Best Score, Level reached; Retry (= Continue if available else Start from Level 1), Mode Select, Leaderboard (FR-18).
- Power-ups: rapid fire, spread shot, temporary shield (timed), extra Life (instant, cap-bound); collected by touch; lost if off-screen (FR-19).

### 4.6 Leaderboard
- Filter: **Overall** (default), Christmas / New Year, Saint Valentine's Day, Defender of the Fatherland Day (FR-20).
- Row: Rank, Display Name, score; Overall also shows per-mode Bests `[A]` (FR-20).
- Ties share rank, earlier achiever first `[A]` (FR-20).
- Only Verified, score >0, not hidden by moderation (FR-20, FR-25).
- Max 100 rows, no paging/search (FR-21, §8). In top 100 → own row highlighted in place; outside → own row (rank, name, score) pinned at bottom, separated (FR-21, D-11).
- Own-row empty states: "Play this mode to get ranked" (no score >0); "Verify your email to get ranked" (unverified) (FR-21).
- New Best visible within 10 s `[A]` (FR-22). All-time only (§8, D-4).

### 4.7 Privacy & Legal
- Login page and registration link Privacy Notice + Terms (FR-23).
- 16+ and Terms acceptance mandatory before Mode Select for every new Account; versioned and timestamped (FR-23).
- Delete account from Account menu with confirmation; leaves Leaderboard immediately; data erased ≤30 days `[A]` (FR-23).
- Data export by contacting Admin (no self-service) (FR-23, §9.2). No Player Display Name change in R1 (§9.2).

### 4.8 Fair play & Moderation (incl. Admin)
- Run ID per Run, 24 h expiry `[A]` (FR-24). Rejected submission → neutral "score could not be verified"; previous Best/Checkpoint/Banked kept (FR-24).
- Run starts rate-limited (~60/h `[A]`) — UI needs a limit-hit state (FR-24, NFR-SEC-3).
- Bot check on registration and password reset (FR-26).
- Admin: remove a Best Score (fallback to next highest or 0; Banked lowered if needed); reset Checkpoint/Banked per mode; hide/unhide Player; force-rename Display Name; view rejected-submission log per Player; every action requires/records reason, Admin, time, target; minimal internal UI acceptable `[A]`; separate role, unreachable from Player Accounts (FR-25, NFR-SEC-5).
- Force-renamed Player must choose new name before next screen or Run (FR-25).

## 5. Glossary terms to use verbatim (§3)

Player, Admin, Account, Display Name, Verified, Login page, Holiday Mode (Christmas / New Year, Saint Valentine's Day, Defender of the Fatherland Day), Skin, Hero, Weapon (base shot, spread-shot weapon), Projectile, Enemy, Formation, Level, Release Phase, Available Levels, Last Available Level, Boss Level, Boss, Run, Checkpoint, Banked Score, Life/Lives, Cover Shield, Power-up, Bonus Target, Run Score, Best Score, Overall Score, Leaderboard (per-mode view, Overall view). UI labels: Mode Select, Start from Level 1, Continue from Level N, Retry, Resume, Quit, Game Over, "Mode complete", "More levels coming soon", "New levels coming soon", "Continue with Google", "Forgot password?".

## 6. Requirement index

| ID | Gist |
|---|---|
| FR-1 | Email registration + 24 h verification; unverified can play, not ranked |
| FR-2 | Email login/logout, generic error, throttle, 30-day session |
| FR-3 | Google login as trusted provider, onboarding, linking/takeover |
| FR-4 | Password reset, uniform confirmation, 60-min link, verifies Account |
| FR-5 | Auth-gated screens, redirect back after login, no guest |
| FR-6 | Mode Select tiles, Start/Continue, locked & completed states |
| FR-7 | Per-mode Skin, original assets, PO sign-off |
| FR-8 | Keyboard Hero control, clamp, fire cap |
| FR-9 | Formation movement/fire; reaching Hero line = Game Over |
| FR-10 | 4 Cover Shields per Level, erodible |
| FR-11 | Bonus Targets in non-Boss Levels |
| FR-12 | Pause/auto-pause, Quit, retry, abandoned Runs |
| FR-13 | Levels 1–100 by Release Phase; end-of-content screens; HUD |
| FR-14 | Difficulty curve, alternating speed/fire rate |
| FR-15 | Boss Levels, Checkpoint/Banked/Best update rules |
| FR-16 | Continue with Banked Score; Start resets score only |
| FR-17 | Scoring table, submission, Best update |
| FR-18 | Lives, extra Life milestones, cap, end screens |
| FR-19 | Power-ups set, HUD timers, drop rules |
| FR-20 | Leaderboard filters, ordering, rows, ties, eligibility |
| FR-21 | Top 100, own row highlighted/pinned, empty messages |
| FR-22 | Leaderboard freshness ≤10 s |
| FR-23 | Privacy Notice, Terms, 16+, delete account, export via Admin, no trackers |
| FR-24 | Server Run validation, rejection message |
| FR-25 | Admin moderation, forced rename, audit, rejected log |
| FR-26 | Bot check, rate limits, profanity filter |
| NFR-PERF-1 | 60 FPS on reference laptop |
| NFR-PERF-2 | Input applied next frame |
| NFR-PERF-3 | Login ≤3 s; Skin load ≤5 s with indicator |
| NFR-PERF-4 | APIs ≤500 ms p95 |
| NFR-SEC-1 | HTTPS, hashed passwords |
| NFR-SEC-2 | Password ≥8, common-list check |
| NFR-SEC-3 | Rate limits on auth and Run endpoints |
| NFR-SEC-4 | Server-side score integrity |
| NFR-SEC-5 | Separate audited Admin role |
| NFR-PRIV-1 | GDPR, minimization, email never shown |
| NFR-PRIV-2 | Retention periods |
| NFR-PRIV-3 | First-party analytics only |
| NFR-COMP-1 | Browser matrix |
| NFR-COMP-2 | Min 1280×720, scaling, mobile notice |
| NFR-REL-1 | Durable saves, submission retry |
| NFR-REL-2 | 99.5% availability |
| NFR-A11Y-1 | Keyboard menus, AA contrast, mute + volume controls |
| NFR-A11Y-2 | No flashing >3/s |
| NFR-LEG-1 | Original assets with provenance |
| NFR-LEG-2 | Light-hearted, 16+ content |
| NFR-LEG-3 | Legal + cultural-sensitivity review pre-R1 |
| NFR-MNT-1 | Data-driven levels/tuning |
| NFR-MNT-2 | New mode via Skin + data only |
| NFR-EVO-1 | More social providers later |
| NFR-EVO-2 | Monetization-ready model |
| NFR-EVO-3 | Externalized text, English R1 |

## 7. UX GAPS (decisions EXPERIENCE.md must settle)

1. **Controls mapping display / rebinding** — Show a static controls legend (Arrows/A-D, Space, P/Esc) on mode-entry and in Pause; no rebinding in R1 (FR-8).
2. **Hold-to-fire vs tap** — Holding Space auto-fires at the capped rate; no need to mash (FR-8).
3. **Pause overlay contents** — Pause shows Resume (default focus), Quit (with confirm noting score will be submitted), audio controls and controls legend; Esc/P toggles resume (FR-12, NFR-A11Y-1).
4. **Resume after pause / tab-away** — On return from auto-pause, stay paused until the Player presses a key; resume with a 3-2-1 countdown (FR-12).
5. **Quit confirmation** — One-step confirm "Quit and submit your Run Score?" since Quit is irreversible (FR-12).
6. **Level transition** — Brief (~2 s) non-interactive "Level N" interstitial showing Run Score and Lives; Boss Levels get a "Boss incoming" variant (FR-13, UJ-1).
7. **Life-loss feedback** — Hero hit animation + SFX, Lives counter decrements with emphasis, Hero blinks during ~2 s invulnerability; no screen-wide flash (FR-18, NFR-A11Y-2).
8. **Boss-defeat / Checkpoint-saved feedback** — Show Boss bonus popup then a "Checkpoint saved: Level N" toast; on save failure show non-blocking retry notice (FR-15, NFR-REL-1).
9. **Extra Life / Power-up pickup feedback** — Floating label ("+1 Life", "Rapid fire") at pickup point plus HUD icon with countdown; "Lives full" label when at cap (FR-18, FR-19).
10. **Game Over cause** — Game Over screen states the cause ("Out of Lives" vs "The invaders landed") (FR-9, FR-18).
11. **New Best Score celebration** — End screen flags "New Best!" when Best updated; show rank/Leaderboard link (FR-17, FR-18, UJ-1).
12. **Submission pending / failed state on end screen** — End screen shows "Saving score…" spinner, then success; while retrying show "Couldn't save yet — keep this tab open, retrying"; warn (beforeunload) if the Player tries to close/reload with a pending submission (FR-12, NFR-REL-1).
13. **Rejected score UX** — End screen replaces Best/score update with neutral "Score could not be verified" and keeps previous values; no accusatory language (FR-24).
14. **Mobile / small-viewport support** — Block gameplay on touch devices and viewports <1280×720 with a friendly "Desktop browser required (min 1280×720)" screen; no reduced mobile experience in R1 (NFR-COMP-2).
15. **Onboarding / tutorial** — No forced tutorial; first Run in each mode shows a dismissible 1-screen "How to play" overlay (controls, Power-ups, Checkpoint rule) (FR-8, FR-16).
16. **Sound default and mute** — Audio starts on first user interaction (browser autoplay rules), defaults on at moderate volume; persistent mute toggle (M key) in HUD and menus; music/SFX sliders in Pause; settings stored server-side per Account or session-only (no local storage) (NFR-A11Y-1, FR-23).
17. **Reduced motion** — Respect `prefers-reduced-motion`: tone down screen shake, particle bursts and menu animations; gameplay unaffected (NFR-A11Y-2).
18. **Mode-entry choice UI** — Selecting a tile opens a small chooser: Continue (primary, if available) vs Start from Level 1 (secondary, with note "Your Checkpoint and Banked Score are kept") (FR-6, FR-16).
19. **Mode Select first-time / empty tile** — Unplayed mode tile shows "Not played yet" with Checkpoint 1, scores 0 and only Start (FR-6).
20. **Leaderboard filter control** — Tabs (Overall + 3 modes), keyboard-navigable, remembering last filter within session only (FR-20, NFR-A11Y-1).
21. **Leaderboard empty / loading / error** — Skeleton rows while loading; "No ranked Players yet — be the first!" when empty; "Couldn't load the Leaderboard — Retry" on error (FR-20, FR-21, NFR-PERF-4).
22. **Leaderboard refresh** — Refresh on open and on filter change, plus a manual refresh button; no live push (FR-22).
23. **Leaderboard entry point from Game Over** — Opening Leaderboard from an end screen preselects that mode's filter (FR-18, FR-20).
24. **Verification banner behavior** — Persistent, non-dismissible banner on Mode Select with "Resend email" (cooldown 60 s, rate-limit message) (FR-1, FR-26).
25. **Verification link landing** — Show "Email verified — you're on the Leaderboard" then route to Mode Select (logged in) or Login (FR-1).
26. **Login throttle message** — "Too many attempts. Try again in 15 minutes or reset your password." (FR-2, NFR-SEC-3).
27. **Form validation timing** — Validate on blur and on submit; inline field errors; Display Name availability checked on blur (FR-1, FR-3).
28. **Password field UX** — Show/hide toggle and inline policy hint (≥8 chars, not common) (NFR-SEC-2).
29. **Bot-check placement & failure** — Invisible/managed challenge on submit, falling back to interactive; failure message "Please complete the check and try again" (FR-26).
30. **Account menu & delete flow** — Account menu shows Display Name, Logout, Delete account; delete requires typing the Display Name (or "DELETE") to confirm, then logs out to Login page with confirmation message (FR-23).
31. **Forced rename UX** — Blocking modal after Admin rename: "Your Display Name was changed by a moderator. Choose a new one." with same validation; no dismiss (FR-25).
32. **Session expiry mid-game** — If session expires during a Run, let the Run finish; on submit failure prompt re-login and retry with valid Run ID (FR-2, FR-5, FR-12).
33. **Rate-limit on Run start** — Mode chooser shows "You've started a lot of Runs — try again in a few minutes" (FR-24).
34. **Skin loading state** — Full-screen themed progress indicator with mode name; error state "Couldn't load assets — Retry" (NFR-PERF-3).
35. **Network loss during play** — Keep playing; show small offline indicator in HUD; queue submission per FR-12 retry rule (FR-12, §7).
36. **Focus management / keyboard nav in menus** — Visible focus ring, logical tab order, Enter activates, Esc goes back; initial focus on primary action per screen (NFR-A11Y-1).
37. **Screen reader support** — Menus/forms/Leaderboard semantic and labelled; gameplay canvas announced as "game area" with live region for Level/Game Over events only (NFR-A11Y-1).
38. **Admin UI scope** — Separate internal web tool: Player search by Display Name, Player detail (per-mode Best/Checkpoint/Banked, rejected-submission log), actions (remove Best, reset progress, hide/unhide, force rename) each with mandatory reason field and confirmation, audit log view (FR-25, NFR-SEC-5).
39. **Data export request path** — Privacy Notice and Account menu show the contact address for export requests (FR-23).
40. **Release-phase content message** — "New levels coming soon" note gets no date; optional "We'll unlock Level 31 in a future update" copy (FR-6, FR-13).
41. **Completed-mode replay** — Completed tile keeps a celebratory "Mode complete" badge and offers Start from Level 1 to chase Best Score (FR-6, D-10).
42. **Visibility of Overall Score on Mode Select** — Show the Player's Overall Score and current Overall rank in the Mode Select header to drive mode breadth (SM-2, FR-20).
