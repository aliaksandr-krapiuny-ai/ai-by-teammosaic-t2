---
title: Vention Holiday Invaders — Experience
status: final
created: 2026-12-15
updated: 2026-12-18
tracker_id: "FF-1"
form_factor: desktop-web
sources:
  - ../prd-FF-1/prd.md
  - ../architecture/initiative-architecture.md
  - "FF-1 (tracker; its scope has no separate acceptance criteria and was reconciled into the PRD FRs and written back on 2026-12-15)"
---

# Vention Holiday Invaders — Experience Spine

Behavior spec for Release 1 (Levels 1–30 per Holiday Mode). Terms in capitals are the PRD §3 Glossary terms, used verbatim.

## Foundation

- **Release scope:** Release 1 is a local-only MVP on one demo machine that Players take turns at (PRD D-24, D-25). In Release 1: there is no bot check; the session ends when the browser closes or after 10 minutes without input outside a Run; every end screen offers Log out; "Continue with Google" always shows Google's account picker; and verification and reset emails arrive in a shared test inbox on the demo machine (PRD D-28…D-30). The Public Release adds the bot check and the 30-day session. Rules marked *Public Release* below don't apply to Release 1.
- **Form factor:** desktop web browser only, online-only. Minimum viewport 1280×720; the playfield scales and keeps its aspect ratio. Mobile, tablet and touch are not supported (§ Responsive & Platform).
- **Input:** keyboard only in gameplay and fully keyboard-operable menus. Mouse works in menus and forms as a convenience; it never acts in gameplay.
- **UI system:** none named. Component behavior is specified natively in this file.
- **Visual identity:** out of scope here. Look-and-feel, the per-mode Skin direction, and audio mood live in a later item-level `DESIGN.md`, if written. Where this file says "emphasis", "highlight" or "separated", `DESIGN.md` decides how it looks.
- **Language:** English only; every user-facing string is externalized (no text baked into art).
- **Storage:** browser session only. Pending submissions, audio settings (mute, music and SFX volume), "How to play" seen flags and the last Leaderboard tab live only for the current browser session. They are never saved on the server or on the Account, and nothing beyond the strictly necessary session is kept in browser storage (FR-23). A **page session** lasts until the page is reloaded or closed.

## Information Architecture

### Surfaces

| # | Surface | Shows | Reached from |
|---|---|---|---|
| 1 | Login page | Email + password login, "Continue with Google", "Register", "Forgot password?", links to Privacy Notice and Terms of Use; unsupported-browser banner when applicable | First visit; any authenticated URL without a session (FR-5); Logout; Account deletion; "Log out" from Onboarding |
| 2 | Onboarding step | 16+ confirmation, Terms of Use + Privacy Notice acceptance (links open in a new tab), Display Name, "Log out" | First Google login (FR-3); any later login while onboarding is incomplete. Email registration collects the same items in its form |
| 3 | Mode Select (home) | Header: Display Name, Overall Score, Overall rank, mute; verify-email banner (unverified); unsupported-browser banner when applicable; three Holiday Mode tiles; links to Leaderboard and Account menu | Login, onboarding, registration, end screens, Leaderboard back, Esc from Mode-entry chooser |
| 4 | Game screen | Playfield + HUD; Pause overlay; "How to play" overlay (first Run of each mode per browser session); Level interstitials | Mode-entry chooser → Skin loading |
| 5 | End screens | Game Over / "More levels coming soon" / "Mode complete": summary + Retry, Mode Select, Leaderboard; Log out (Release 1) | Run end state |
| 6 | Leaderboard | Filter tabs (Overall + 3 modes), top 100, own row highlighted or pinned | Mode Select; end screen (mode preselected) |
| 7 | Admin tool | Player search, Player detail, moderation actions, rejected-submission log, audit log | Separate internal URL, Admin role only (NFR-SEC-5) |
| 8 | Registration form | Email, password, Display Name, 16+ confirmation, Terms/Privacy acceptance (links open in a new tab); bot check (*Public Release*) | Login page "Register" |
| 9 | Forgot password | Email; bot check (*Public Release*); uniform confirmation | Login page "Forgot password?"; throttle message; Link expired (reset link) |
| 10 | Set new password | New password field (policy hint, show/hide) | Reset email link |
| 11 | Link expired | "link expired" + next step by link type: reset link → "Send a new link"; verification link → "Log in to resend" (logged out) or Mode Select banner resend (logged in) | Used/expired reset or verification link |
| 12 | Email verification landing | Verification result, then routing | Verification email link |
| 13 | Account menu + Delete-account confirmation | Display Name, data-copy contact, Privacy Notice and Terms of Use links, Log out, Delete account → typed confirmation | Mode Select header |
| 14 | Forced rename | Blocking modal: choose new Display Name | Next screen or Run after an Admin rename (FR-25); until then the Player's Display Name is a neutral placeholder |
| 15 | Unsupported device / viewport notice | "Desktop browser required (min 1280×720)" | Any URL on a phone or tablet, or a viewport below minimum |
| 16 | Mode-entry chooser | "Continue from Level N — X pts" / "Start from Level 1"; controls legend | Selecting a mode tile |
| 17 | Privacy Notice / Terms of Use | Public static pages, content owned by legal; no session needed | Opened in a new tab from Login page, Registration form, Onboarding step and Account menu |
| 18 | Skin loading | Mode name + loading indicator | A choice in the Mode-entry chooser; end-screen Retry |

### Navigation map

```text
Login page ──Register──▶ Registration form ──▶ Mode Select
   │ ├─Continue with Google─▶ (Google) ─▶ Onboarding step (new or incomplete) ─▶ Mode Select
   │ │                                  │                              └─Log out─▶ Login page
   │ │                                  └▶ Mode Select (existing)
   │ └─Forgot password?─▶ Forgot password ─▶ (email) ─▶ Set new password ─▶ Mode Select
   │                                                  └▶ Link expired ─Send a new link─▶ Forgot password
Verification email ─▶ Email verification landing ─▶ Mode Select | Login page
                                                  └▶ Link expired ─┬─ logged in ─▶ Mode Select (resend from banner)
                                                                   └─ logged out ─Log in to resend─▶ Login page ─▶ Mode Select (banner)
Login page | Registration form | Onboarding step | Account menu ─(new tab)─▶ Privacy Notice / Terms of Use
Mode Select ─┬─ tile ─▶ Mode-entry chooser ─▶ Skin loading ─▶ Game screen ⇄ Pause overlay
             │                                                 └▶ End screen ─┬─ Retry ─▶ Skin loading/Game
             │                                                                ├─ Mode Select
             │                                                                └─ Leaderboard (mode preselected)
             ├─ Leaderboard ─Esc/Back─▶ Mode Select
             └─ Account menu ─┬─ Log out ─▶ Login page
                              └─ Delete account ─▶ confirmation ─▶ Login page
Any Player screen ─(renamed by Admin)─▶ Forced rename ─▶ requested screen
Admin tool (separate): Player search ─▶ Player detail ─▶ action + reason ─▶ audit log
```

- Deep links: unauthenticated → Login page → back to the requested screen after login (FR-5). No guest path.
- Public routes (no session needed): Login page, Registration form, Forgot password, Set new password, Link expired, Email verification landing, Privacy Notice / Terms of Use, and the Unsupported device / viewport notice. Every other Player surface requires a session.
- Mode Select is the only hub.

## Data

### Formats

| Format | Rule | Example |
|---|---|---|
| Score | Integer, thousands separator, no decimals; "pts" suffix only on tiles, chooser and the "Banked Score raised" toast | 18,400 · "18,400 pts" |
| Level | "Level N", N = 1–100 | Level 11 |
| Rank | Integer; tied Players show the same number | 37 |
| Time remaining | Whole seconds, counting down | 7s |
| Date-time (Admin) | Local date + 24 h time with timezone | 2026-12-15 14:02 CET |
| Placeholder Display Name | "Player-" + 4 digits, unique, assigned by the server on force-rename | Player-4821 |

### Mode Select tile

- **Record:** one Holiday Mode's progress for the logged-in Player. Exactly 3 per Player, fixed order: Christmas / New Year, Saint Valentine's Day, Defender of the Fatherland Day.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Mode | mode name | Holiday Mode | text | always present |
| Checkpoint | "Checkpoint" | Checkpoint Level | Level | 1 when unplayed; beyond Last Available Level → locked note; Level 100 and completed → hidden behind "Mode complete" badge |
| Banked Score | "Banked" | Banked Score | Score | 0 when unplayed or never banked |
| Best Score | "Best" | Best Score | Score | 0 when unplayed |
| Status | badge/note | derived tile state | text | "Not played yet" · "New levels coming soon" (locked) · "Mode complete" (completed) · none |
| Continue offer | "Continue from Level N — X pts" | Continue offer (label only, not interactive) | Level + Score | shown when Checkpoint > 1 and Available; shown as unavailable with "New levels coming soon" when locked; hidden when completed or Checkpoint = 1 |

- **Rules:** Banked Score never shows above Best Score. Tiles are always available regardless of date. Values come from the server and are the same on any browser. While a final submission is still retrying in the background, the tile may show the previous values until it lands.

### Mode Select header

- **Record:** one Player's Overall standing.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Display Name | — | Player's Display Name | text | placeholder (e.g. "Player-4821") after an Admin force-rename, until the Player chooses a new one |
| Overall Score | "Overall" | Sum of the three Best Scores (unplayed = 0) | Score | 0 when nothing played |
| Overall rank | "Rank" | Rank in the Overall view | Rank | unverified → "Verify your email to get ranked"; Overall 0 → "Play to get ranked"; hidden by moderation → no rank shown |

### Game screen HUD

- **Record:** the live Run.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Mode | mode name | active Holiday Mode | text | — |
| Level | "Level" | current Level | Level | Boss Levels add Boss health bar |
| Run Score | "Score" | Run Score | Score | starts at 0 (Start) or Banked Score (Continue) |
| Lives | "Lives" | Lives remaining | count 0–5 | 3 at the start of every Run (Start or Continue); emphasis on change; at 5 = full |
| Power-ups | icon per Power-up | active timed Power-ups | Time remaining | none active → empty slot hidden |
| Boss health | bar | Boss remaining health | proportion | Boss Levels only |
| Connection | offline indicator | network state | icon + "Offline" | shown only while offline |
| Save notice | HUD notice | Boss-defeat save not yet confirmed | text | "Couldn't save your Checkpoint yet — retrying." · session-expired notice · hidden when nothing is pending |
| Mute | mute state | audio muted (§ Data › Session preferences) | toggle | on/off; off by default |

### Session preferences

- **Record:** one browser session's preferences, kept per § Foundation › Storage; a new browser session starts from the defaults.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Mute | "Mute" | all audio muted | on/off | default off |
| Music volume | "Music" | music level | slider 0–100% | default moderate |
| SFX volume | "Sound effects" | SFX level | slider 0–100% | default moderate |
| How to play seen | — | "How to play" overlay already shown, one flag per Holiday Mode (3) | yes/no | default no; set on dismiss |
| Leaderboard tab | — | last selected filter tab | tab | default Overall |

### End screen summary

- **Record:** one ended Run.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Title | "Game Over" / "More levels coming soon" / "Mode complete" | end state | text | Quit uses "Game Over" |
| Cause | "Out of Lives" / "The invaders landed" / "You quit" | why the Run ended | text | Game Over and Quit only |
| Run Score | "Run Score" | final Run Score | Score | — |
| Best Score | "Best Score" | Best Score after this Run | Score | "New Best!" flag when the Best Score after this Run is higher than the Best Score at Run start (raises at Boss defeats earlier in this Run count toward the flag); "Saving score…" until confirmed; rejected → previous Best kept, flag suppressed |
| Level reached | "Level reached" | highest Level entered | Level | — |
| Save state | status line | final submission state | text | Saving · "Saved" · Retrying · Session expired · Rejected · "Lost" (§ State Patterns, End screen) |
| Rank | "Rank in <mode>" | per-mode rank after save | Rank | unverified → "Verify your email to get ranked"; not loaded → hidden |

### Leaderboard row

- **Record:** one Verified Player's standing in the selected view. At most 100 rows, plus the Player's own row.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Rank | "Rank" | position in view | Rank | shared on ties |
| Display Name | "Player" | Display Name | text | own row marked "(you)"; placeholder after an Admin force-rename |
| Score | "Best Score" (mode) / "Overall Score" (Overall) | ranking value | Score | > 0 only |
| Per-mode Bests | "Christmas / New Year", "Saint Valentine's Day", "Defender of the Fatherland Day" (full glossary names, also the accessible column headers) | the three Best Scores in the sum | Score each | Overall view only; unplayed = 0 |

- **Rules:** per-mode view sorted by Best Score descending; Overall by Overall Score descending. Ties share rank. Order within a tie: per-mode, the Player who reached that Best Score first ranks first; Overall, the Player whose current Overall Score was reached earlier (time of the last contributing Best Score change) ranks first. Only Verified Players with score > 0 and not hidden by moderation. No paging, no search, all-time only. Own row: highlighted in place if in top 100; otherwise pinned at the bottom, separated, with rank, Display Name, score. Own-row empty states replace the pinned row: "Play this mode to get ranked" (no score > 0 in view), "Verify your email to get ranked" (unverified). Hidden by moderation: no pinned row and no message. Email is never shown.

### Admin — Player search

- **Record:** one Account matching the query.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Display Name | "Display Name" | current Display Name | text | placeholder + "Rename pending" after force-rename |
| Verified | "Verified" | Verified status | Yes/No | — |
| Hidden | "Hidden" | hidden from Leaderboard | Yes/No | — |
| Overall Score | "Overall" | Overall Score | Score | 0 when nothing played |
| Rejected count | "Rejected (90 d)" | rejected submissions in retained log | count | 0 when none |

- **Rules:** search by Display Name, case-insensitive contains match; results sorted alphabetically, first 50 shown with "Refine your search" when more match. Deleted Accounts never appear.

### Admin — Player detail

- **Record:** one Account; one progress row per Holiday Mode (3), plus a rejected-submission log.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Display Name | "Display Name" | current Display Name | text | after force-rename: the placeholder (e.g. "Player-4821") with "Rename pending" until the Player chooses |
| Email | "Email" | Account email | text | Admin only, never shown to Players |
| Verified / Hidden | flags | Account flags | Yes/No | — |
| Per mode: Checkpoint | "Checkpoint" | Checkpoint Level | Level | "Mode complete" |
| Per mode: Banked Score | "Banked" | Banked Score | Score | 0 when never banked |
| Per mode: Best Score | "Best" | Best Score | Score | 0 when unplayed |
| Rejected log: time | "When" | submission time | Date-time | — |
| Rejected log: mode, Run ID, type | "Mode", "Run", "Type" | Run and event (Boss-defeat / final) | text | — |
| Rejected log: reported score, failed check | "Reported", "Failed check" | rejected value and failed rule (score ceiling / minimum time / order / expired) | Score, text | — |

- **Rules:** rejected log newest first, all retained entries (90 days), no paging.

### Admin — audit log

- **Record:** one Admin action.

| Field | Label | Meaning | Format | States |
|---|---|---|---|---|
| Time | "When" | action time | Date-time | — |
| Admin | "Admin" | acting Admin | text | — |
| Target | "Player" | target Account (+ mode if any) | text | pseudonymous ID after Account deletion |
| Action | "Action" | remove Best / reset progress / hide / unhide / force rename | text | — |
| Reason | "Reason" | mandatory reason | text | never empty |
| Change | "Before → After" | values changed | text | force rename: old Display Name → placeholder |

- **Rules:** newest first; filterable by Player and by Admin; read-only, no edit or delete; kept 24 months.

## Voice and Tone

- Short, plain sentences. Festive flavor lives in the Skin and in game moments (Level interstitials, "New Best!", "Mode complete"), never in errors, legal or account copy.
- Never blame the Player. Fair-play outcomes are neutral: "could not be verified", never "cheat" or "invalid".
- Security messages reveal nothing: one generic login error, one uniform reset confirmation.
- Every error says what happened and the next step, in that order.
- Use glossary terms exactly: "Banked Score", "Checkpoint", "Run Score", "Best Score", "Leaderboard".
- Light-hearted, cartoon-themed, suitable for 16+; no violent or offensive wording for devils, bonfires or starships.
- Copy about Release Phases (e.g. "New levels coming soon") never promises a date.

### Microcopy

This table is the single inventory of user-facing strings (NFR-EVO-3). Every full-sentence string ends with a period (or its own "?" or "!"); button labels and short labels (titles, badges, toasts, status and empty-state labels) have none. Field labels are the Label column of each § Data table.

| Moment | Message |
|---|---|
| Login page buttons | "Continue with Google" · "Register" · "Forgot password?" |
| Duplicate email (FR-1) | "An account with this email already exists — log in or reset your password." |
| Login failed | "Email or password is incorrect." |
| Login throttled | "Too many attempts. Try again in 15 minutes or reset your password." |
| Google cancelled / denied | "Google sign-in was cancelled. You can try again or register with email." |
| Google email not verified | "Your Google email isn't verified. Please register with email instead." |
| Legal links | "Privacy Notice" · "Terms of Use" |
| Onboarding exit | "Log out" |
| Forgot password confirmation | "If an account exists for this email, we've sent a reset link." |
| Link expired | "This link has expired or was already used." + "Send a new link" (reset link) / "Log in to resend" (verification link, logged out) |
| Verify banner | "Verify your email to join the Leaderboard." + "Resend email" |
| Resend sent / cooldown | "Email sent." / "You can resend in 60s." |
| Resend rate-limited | "Too many requests. Try again later." |
| Verification success | "Email verified — you're on the Leaderboard." (has a score above 0) · "Email verified — play a mode to join the Leaderboard." (no score above 0) · "Email verified." (hidden by moderation) |
| Bot check failed (*Public Release*) | "Please complete the check and try again." |
| Idle logout (Release 1) | "You were logged out after 10 minutes without activity." |
| Email sent (Release 1) | "Email sent to the test inbox on this computer." |
| Password hint | "At least 8 characters. Avoid common passwords." |
| Display Name taken / rule | "That name is taken." / "Use 3–20 characters." / "Please choose a different name." (profanity) |
| Unsupported browser | "This browser isn't fully supported. For the best experience use the latest Chrome, Edge, Firefox or Safari." |
| Mode Select load error | "Couldn't load your progress." + "Retry" |
| Header rank empty | "Play to get ranked" · "Verify your email to get ranked" |
| Continue offer (tile and chooser) | "Continue from Level N — X pts" |
| Start button in chooser | "Start from Level 1" |
| Start note in chooser | "Your Checkpoint and Banked Score are kept." |
| Locked Continue | "New levels coming soon" + "We'll unlock Level N in a future update." (N = the Player's Checkpoint) |
| Unplayed tile | "Not played yet" |
| Completed tile / end screen | "Mode complete" |
| Run-start limit | "You've started a lot of Runs — try again in a few minutes." |
| Run start failed | "Couldn't start the Run." + "Retry" |
| Skin load error | "Couldn't load assets." + "Retry" · "Back to Mode Select" |
| Boss interstitial | "Boss incoming" |
| Pause overlay buttons | "Resume" · "Quit" |
| Quit confirm | "Quit and submit your Run Score?" |
| Paused (tab-away) | "Paused while you were away — press P or Esc to resume." |
| Checkpoint saved | "Checkpoint saved: Level N" |
| Banked Score raised | "Banked Score raised: X pts" |
| Checkpoint save retry | "Couldn't save your Checkpoint yet — retrying." |
| Session expired at Boss defeat | "Your session expired. Log in at the end of this Run to save your Checkpoint." |
| Pickups | "+1 Life" · "Lives full" · "Rapid fire" · "Spread shot" · "Shield" |
| Game Over causes | "Out of Lives" · "The invaders landed" · "You quit" |
| End titles | "Game Over" · "More levels coming soon" · "Mode complete" |
| End screen buttons | "Retry" · "Mode Select" · "Leaderboard" · "Log out" (Release 1) |
| New Best | "New Best!" |
| Saving / retrying | "Saving score…" / "Couldn't save yet — keep this tab open, retrying." |
| Save-state labels | "Saved" · "Lost" |
| Rejected | "Score could not be verified. Your previous scores are kept." |
| Session expired at submit | "Your session expired. Log in to save this Run." |
| Re-login leaves the page | "Logging in will leave this page and lose this Run's unsaved score." |
| Run ID expired | "This Run expired and its score can't be saved." |
| Leaderboard empty / error | "No ranked Players yet — be the first!" / "Couldn't load the Leaderboard." + "Retry" |
| Own row marker / empty | "(you)" · "Play this mode to get ranked" · "Verify your email to get ranked" |
| Accessible names | "your rank" (own Leaderboard row) · "game area" (gameplay canvas) |
| Account menu | "Request a copy of your data" · "Log out" · "Delete account" |
| Forced rename | "Your Display Name was changed by a moderator. Choose a new one." |
| Delete confirm | "Delete your account? Your scores leave the Leaderboard now and your data is erased within 30 days. This can't be undone." |
| Delete typed confirmation | "Type your Display Name or DELETE to confirm." |
| Delete failed | "Couldn't delete your account — try again." |
| Deleted | "Your account has been deleted." |
| Unsupported device | "Desktop browser required (min 1280×720)" |
| Offline (HUD) | "Offline" |
| Admin empty states | "No Players match" · "No rejected submissions" · "No actions yet" · "Refine your search" |
| Admin rename flag | "Rename pending" |
| Admin result / error | "Saved" · "Couldn't save — try again." |
| Admin access denied | "Not found" |

## Component Patterns

Behavioral only; looks live in `DESIGN.md`.

| Component | Used on | Behavioral rules |
|---|---|---|
| Mode tile | Mode Select | One per Holiday Mode, fixed order. Activating it (Enter/click) opens the Mode-entry chooser; this is the tile's only action. Shows the Mode Select tile fields; the Continue offer is a label, not a button. States: unplayed, in progress, locked, completed. Arrow keys move between tiles. |
| Mode-entry chooser | Modal over Mode Select | Continue (primary, initial focus) when available: "Continue from Level N — X pts". "Start from Level 1" (secondary) with note "Your Checkpoint and Banked Score are kept." Locked: Continue disabled with "New levels coming soon" and "We'll unlock Level N in a future update." (N = Checkpoint); focus on Start. Completed / Checkpoint 1: Start only. Static controls legend. Esc closes. On choice: request Run ID → Skin loading → Game screen. Errors: § State Patterns (Mode-entry chooser). |
| Skin loading | Full screen | Mode name + progress indicator. Shown only on the first choice of a mode per browser session; the Skin is cached for the rest of the browser session. Error: "Couldn't load assets." + Retry + "Back to Mode Select". |
| HUD | Game screen | Always shows Mode, Level, Run Score, Lives; timed Power-ups with countdown; Boss health bar on Boss Levels; offline indicator while offline; save notice while a Boss-defeat save is pending; mute state. Updates in the same frame as the event. Never covers the Hero line. |
| HUD notice | Game screen | Persistent, non-blocking line in the HUD for "Couldn't save your Checkpoint yet — retrying." and the session-expired Checkpoint notice. Announced politely once; never takes focus. Cleared by the "Checkpoint saved" / "Banked Score raised" toast, or when the save is resolved after re-login or rejected. |
| Playfield | Game screen | Hero clamped to playfield; Formation steps down at edges; 4 fresh Cover Shields every Level (Boss Levels too), eroding per hit; Bonus Target crosses the top at random (non-Boss Levels), points shown where hit; Power-ups drift down and are lost off-screen. A Boss Level has one Boss with a health bar and two or more attack patterns, plus Cover Shields; no Enemies or Bonus Targets. All assets from the active Skin. |
| Floating label | Playfield | Short text at event position ("+1 Life", "Rapid fire", Bonus Target points, Boss bonus), ~1 s, non-interactive. |
| Level interstitial | Game screen | ~2 s, non-interactive: "Level N", Run Score, Lives. Boss variant: "Boss incoming". Gameplay timers frozen. |
| "How to play" overlay | Game screen, first Run of each mode per browser session | One screen: controls, Power-ups, Checkpoint rule. Dismiss with Enter/Space/Esc; then Run starts. Not shown again for that mode in the same browser session; shown again in a new browser session (§ Foundation › Storage). |
| Pause overlay | Game screen | Resume (initial focus), Quit, mute, music and SFX volume, controls legend. Pause, auto-pause, resume keys and countdown: § Interaction Primitives. Quit opens the Confirm dialog. |
| Confirm dialog | Quit, Delete account, Admin actions | Title states the consequence. Cancel is the default focus; Esc = Cancel. Modals stack one level deep, never two: the dialog replaces its parent overlay (Pause overlay, Account menu) instead of stacking on it, and Cancel returns to the parent. |
| Toast | Game screen, Mode Select, Admin | Non-blocking, auto-hides ~3 s, announced politely. Used for "Checkpoint saved: Level N", "Banked Score raised: X pts", "Email sent.", Admin "Saved". Never takes focus. Persisting states use the HUD notice or the Banner, not a toast. |
| Banner | Login page, Mode Select | Verify-email banner (Mode Select): persistent, non-dismissible, with "Resend email" (60 s cooldown shown as countdown). Removed on next load after verification. Unsupported-browser banner (Login page and Mode Select): non-blocking, dismissible for the rest of the browser session, never blocks login or play. |
| Legal links | Login page, Registration form, Onboarding step, Account menu | "Privacy Notice" and "Terms of Use" open surface 17 (a public route) in a new tab; the current form keeps its input. |
| Forms | Login, Registration, Onboarding, Forgot/Set password, Forced rename, Admin reason | Labels above fields. Validate on blur and on submit; inline field errors; Display Name availability checked on blur. Submit stays enabled; on submit errors, focus moves to the first invalid field. Exception: destructive confirm dialogs (Delete account, Admin actions) keep their confirm disabled until the required input is valid. Password: show/hide toggle + policy hint. Bot check (*Public Release*): runs invisibly (managed) on submit; falls back to an interactive challenge when needed. Submit shows a busy state and blocks double-submit. |
| Tabs (filter) | Leaderboard | Overall, Christmas / New Year, Saint Valentine's Day, Defender of the Fatherland Day. Arrow keys move and select (automatic activation); each selection loads the view. Remembers the last tab for the browser session only. |
| Leaderboard table | Leaderboard | Columns per § Data. Own row highlighted in place or pinned below, separated. Manual refresh control; refreshes on open and on tab change. No paging, no search. |
| End screen | after a Run | Title, cause, summary, save state, "New Best!" flag, rank. Actions: Retry (initial focus), Mode Select, Leaderboard (preselects this mode), and in Release 1 Log out. Retry = Continue when Continue is available, otherwise Start from Level 1; it shows a busy state while requesting a Run ID. Actions stay usable while saving. Save, background-retry and Retry error states: § State Patterns (End screen). |
| Account menu | Mode Select header | Display Name, "Request a copy of your data" contact, Privacy Notice and Terms of Use links, Log out, Delete account. Esc closes. Delete account replaces the menu with the confirmation. |
| Delete-account confirmation | Modal | Player types their Display Name or "DELETE"; Delete enables when the input equals either value, case-insensitive, with leading and trailing spaces ignored. Cancel default. On success → Login page with "Your account has been deleted."; the Account's other open sessions go to the Login page. |
| Forced rename modal | Any Player screen | Blocking, no close, no Esc. Shown while the Display Name is a placeholder. Same Display Name rules. On save, the new name replaces the placeholder everywhere and the Player continues to the requested screen or Run. |
| Admin action with reason | Admin Player detail | Each action opens a confirm with the effect preview and a mandatory Reason field; Confirm disabled until Reason is non-empty. Effects: **remove Best Score** (per mode) → the Best falls back to the next highest validated Run Score or 0, and the Banked Score is lowered to it if above (preview e.g. "Best 52,300 → 41,000; Banked lowered to 41,000"); **reset progress** (per mode) → Checkpoint Level 1, Banked Score 0; **hide** → the Player is absent from all views; **unhide** reverses hide; **force rename** → the Display Name is replaced at once by a server-assigned placeholder (e.g. "Player-4821"), shown on the Leaderboard and to everyone until the Player chooses a new name, and the Forced rename modal appears on the Player's next screen or Run; preview "<old name> → Player-4821". Result: toast + audit row + refreshed detail. |

## State Patterns

| Surface | Loading | Empty | Error / offline | Other states |
|---|---|---|---|---|
| Login page | Interactive ≤3 s | — | Generic login error; throttled message; Google cancel/unverified messages | Busy on submit; unsupported-browser banner |
| Google login, existing email | — | — | — | **Takeover:** a Google login whose email matches an existing Account links Google to that Account automatically — no onboarding, progress kept; the Account's password is removed and its other sessions end (they go to the Login page) |
| Registration | Busy on submit | — | Field errors; duplicate email; bot-check failed (*Public Release*); rate-limited "Too many requests. Try again later." | Success → Mode Select logged in |
| Onboarding step | Busy on submit | — | Field errors | Success → Mode Select. "Log out" → Login page. Incomplete onboarding (tab closed, logged out, or the Player can't confirm 16+) → the Account stays and the step is shown again at the next login; no Mode Select until done |
| Forgot password | Busy | — | Bot-check failed (*Public Release*); rate-limited | Uniform confirmation always |
| Set new password | Busy | — | Policy errors | Reset link valid 60 min, single use; used/expired → Link expired. Success → logged in, Verified, other sessions ended |
| Email verification landing | Brief spinner | — | Used/expired → Link expired | Verification link valid 24 h, single use. Success → Mode Select (logged in) or Login page, with the matching verification-success message |
| Link expired | — | — | — | Reset link → "Send a new link" → Forgot password with the email prefilled. Verification link: logged in → Mode Select, resend from the banner; logged out → "Log in to resend" → Login page → Mode Select with the banner |
| Privacy Notice / Terms of Use | Static page | — | Browser-level failure | No session needed; opens in a new tab |
| Mode Select | Skeleton tiles + header | All unplayed: three "Not played yet" tiles | Load failure: "Couldn't load your progress." + Retry; no tiles actionable until loaded | Unverified banner; unsupported-browser banner; locked; completed; may show previous values while a final submission retries in the background |
| Mode-entry chooser | Busy while requesting Run ID | — | Run-start limit (message inline, chooser stays open); network error "Couldn't start the Run." + Retry | — |
| Skin loading | Progress ≤5 s | — | "Couldn't load assets." + Retry | — |
| Game screen | Level interstitial | — | Offline: keep playing, HUD "Offline"; Boss-defeat save retried with HUD notice | Paused / auto-paused (§ Interaction Primitives). Tab closed or page reloaded mid-Run → the Run is abandoned silently, no end screen; confirmed Boss-defeat saves stand, later points are not counted |
| Boss defeat | — | — | Save failing: HUD notice "Couldn't save your Checkpoint yet — retrying." (non-blocking). Save failing on auth (session expired): HUD notice "Your session expired. Log in at the end of this Run to save your Checkpoint."; the Run continues; the save is held in memory and sent after re-login, in Level order with the same Run ID, before the final submission | After server confirmation: (a) Checkpoint advanced → "Checkpoint saved: Level N"; (b) replay of the Checkpoint Boss with a Run Score higher than the Banked Score → "Banked Score raised: X pts"; (c) nothing changes (a Boss below the Checkpoint Level, or a replay without a Run Score higher than the Banked Score) → no toast, Boss bonus floating label only. Rejected → "Score could not be verified…", Checkpoint/Banked unchanged |
| End screen | "Saving score…" | — | Retrying: "Couldn't save yet — keep this tab open, retrying." The submission keeps retrying in the background for the rest of the page session while the Run ID is valid, including after moving to Mode Select, Leaderboard or a Retry Run (those screens may show previous values until it lands); leaving the page with a pending save triggers the browser leave warning. Session expired → "Your session expired. Log in to save this Run." → re-login, then held Boss-defeat saves and the final submission are retried with the same Run ID. If re-login must leave the page, warn "Logging in will leave this page and lose this Run's unsaved score." first. Retry: busy while requesting a Run ID; Run-start limit or "Couldn't start the Run." + Retry inline | "Saved" (+ "New Best!"); rejected ("Score could not be verified…"); "Lost" if the Run ID expired while the tab stayed open ("This Run expired and its score can't be saved.") |
| Leaderboard | Skeleton rows | "No ranked Players yet — be the first!" | "Couldn't load the Leaderboard." + Retry | Own row highlighted / pinned / own-row empty messages; hidden by moderation → no own row, no message; may show previous values while a final submission retries |
| Account menu / delete | Busy on delete | — | "Couldn't delete your account — try again." | Completed → Login page |
| Forced rename | Busy | — | Field errors | Locked: no other screen until saved; Display Name shows the placeholder until then |
| Admin tool | Skeleton | "No Players match" · "No rejected submissions" · "No actions yet" | "Couldn't save — try again."; action not applied | Reason missing → Confirm disabled. No session at the Admin URL → Admin sign-in (per architecture); Player session at the Admin URL → generic "Not found". Admin functions are never revealed |
| Any authenticated screen | — | — | Release 1: browser closed → the next visit starts at the Login page; 10 minutes without input outside a Run → Login page with "You were logged out after 10 minutes without activity." (a Run in progress, including Pause, keeps the session alive). Session ended (Logout elsewhere, Google sign-in taking over an email Account, password reset, Account deletion in another session) → Login page, then back to the requested screen after login. Exception, Game screen: the Run continues; the session is checked at the next Boss-defeat save or the final submission (see Boss defeat and End screen) | — |

## Interaction Primitives

### Controls map (gameplay)

| Key | Action |
|---|---|
| Left / A | Move Hero left |
| Right / D | Move Hero right |
| Space | Fire (hold = auto-fire at the capped rate; 1–2 Hero Projectiles in flight) |
| P or Esc | Pause / Resume |
| M | Mute / unmute (gameplay and menus, except while focus is in a text input) |

- No rebinding, mouse or gamepad in gameplay in Release 1. The legend is shown in the Mode-entry chooser, the "How to play" overlay and the Pause overlay.
- Spread shot needs no new key: Space fires the mode's spread-shot weapon while active.
- A key press is applied on the next frame.

### Pause, tab-away, countdown

- Pause (P/Esc) freezes gameplay, timers, Power-up countdowns and invulnerability.
- Tab blur, or a viewport below the minimum mid-Run, auto-pauses. On return the game stays paused on the Pause overlay with the hint "Paused while you were away — press P or Esc to resume."
- Only P, Esc, or Enter/Space while Resume has focus resume the game; other keys do nothing, so Quit stays reachable.
- Every resume runs a 3-2-1 countdown before gameplay continues.
- Quit → confirm "Quit and submit your Run Score?" → end screen titled "Game Over", cause "You quit". Checkpoint and Banked Score unchanged.

### Gameplay moments

- **Life loss:** Hero hit animation + SFX, Lives counter decrements with emphasis, Hero blinks during ~2 s invulnerability. No screen-wide flash.
- **Enemy reaches the Hero line:** immediate Game Over, cause "The invaders landed", regardless of Lives.
- **Extra Life:** every 10,000 points (not for milestones already in the Banked Score at Continue), up to 5 Lives; "+1 Life", or "Lives full" when already at 5.
- **Boss defeat:** Boss bonus floating label; the toast after server confirmation follows § State Patterns (Boss defeat).
- **Level clear:** Level interstitial → next Level with Lives and Run Score kept.

### Menus

- Tab / Shift+Tab move focus in logical order; arrow keys move within tile grids, tabs and menus.
- Enter (and Space on buttons) activates. Esc goes back one level or closes the topmost modal; Esc never closes the Forced rename modal.
- Initial focus lands on the primary action of each screen.

## Accessibility Floor

- **Keyboard:** every menu, form, the Login page, Leaderboard, Account menu, dialogs and the Admin tool are fully operable by keyboard. No keyboard traps except the intentional Forced rename block (Save is always reachable).
- **Focus:** always visible; moves into a modal on open and returns to the trigger on close; after a route change, focus goes to the screen heading or primary action.
- **Screen reader:** menus, forms, tabs and the Leaderboard table are semantic and labelled (table headers, row for own position labelled "your rank"). Errors are linked to fields and announced. The gameplay canvas is labelled "game area"; a live region announces only Level start, Boss incoming, Checkpoint saved, Banked Score raised, Game Over and end-screen results. Toasts and the HUD notice announce politely.
- **Contrast:** WCAG 2.1 AA for menus and the Login page (values in `DESIGN.md`).
- **Reduced motion:** honor `prefers-reduced-motion`: tone down screen shake, particle bursts and menu animations; gameplay itself unchanged.
- **Photosensitivity:** no full-screen flashing faster than 3 times per second, including fireworks, lasers and Boss effects; life loss uses no screen flash.
- **Audio:** audio starts on the first user interaction; default on at moderate volume. Mute toggle (M, except while typing in a text input) in HUD and menus; separate music and SFX volume in Pause. Audio settings are session-only (§ Foundation › Storage). Every audio cue has a visual counterpart.
- **Color:** no state is conveyed by color alone (own row also marked "(you)"; disabled Continue also has the note). No color-blind palette in Release 1.

## Key Flows

### Flow 1 — UJ-1. Olga signs up with Google and starts her first Christmas Run (developer at Vention, December team demo, Chrome on the demo machine)

1. At the demo machine Olga opens the game; the Login page is interactive within 3 s.
2. She activates "Continue with Google"; Google always shows its account picker, and she picks her own account (not the previous Player's).
3. New Account → Onboarding step: she confirms 16+, accepts Terms of Use and Privacy Notice (links open in a new tab), types a Display Name (availability checked on blur), submits.
4. Mode Select: three "Not played yet" tiles; header shows Overall 0 and "Play to get ranked".
5. She activates Christmas / New Year; the chooser offers only "Start from Level 1"; she starts.
6. Skin loading shows "Christmas / New Year" with progress; the "How to play" overlay appears (first Run of this mode in this browser session); she dismisses it.
7. Level interstitial "Level 1"; she plays as Santa in his sleigh, holding Space to fire party poppers at devils.
8. **Climax:** the last Enemy of the first Formation falls; the "Level 2" interstitial shows her Run Score and Lives.
9. On Level 4 she loses her third Life; Game Over, cause "Out of Lives".
10. End screen: "Saving score…" → Run Score, Best Score flagged "New Best!", Level reached 4, her Christmas / New Year rank. Leaderboard (Christmas / New Year preselected) shows her within 10 s.

Edges:
- Google consent cancelled → "Google sign-in was cancelled…" → continues as Flow 5. Once registered, she plays immediately; the banner "Verify your email to join the Leaderboard." stays until she verifies; her end screen and own row say "Verify your email to get ranked".
- Google email not verified → "Your Google email isn't verified. Please register with email instead."
- Google email matches an existing Account → takeover (§ State Patterns, Google login, existing email).
- She closes the tab during onboarding → at her next login the Onboarding step shows again; no Mode Select until it is done. "Log out" on the step returns to the Login page.

### Flow 2 — UJ-2. Pavel resets a forgotten password (registered with email two weeks ago)

1. Login page → "Forgot password?".
2. He enters his email and submits (*Public Release*: the bot check runs on submit).
3. Uniform confirmation: "If an account exists for this email, we've sent a reset link."
4. He opens the email link in the test inbox on the demo machine (Release 1) or in his own mailbox (*Public Release*) (validity per § State Patterns, Set new password) → Set new password.
5. He types a new password (show/hide, policy hint, inline errors).
6. **Climax:** he submits and lands on Mode Select, logged in, with his tiles intact.
7. His Account is now Verified; his other sessions end.

Edges:
- Link used or expired → Link expired: "This link has expired or was already used." → "Send a new link" → Forgot password with his email prefilled.
- Bot check fails (*Public Release*) → "Please complete the check and try again."
- Too many requests → "Too many requests. Try again later."

### Flow 3 — UJ-3. Olga returns, keeps her score and beats the Level 20 boss

1. Olga logs in again at the demo machine → Mode Select (*Public Release*: her session is still valid, so she goes straight to Mode Select).
2. Christmas / New Year tile: Checkpoint Level 11, Banked 18,400, Best at or above 18,400.
3. She activates the tile; chooser initial focus is "Continue from Level 11 — 18,400 pts".
4. The Run starts at Level 11 with 3 Lives and Run Score 18,400; the Skin is already cached this browser session or loads with the indicator.
5. She clears Levels 11–19; extra Lives come only from milestones above 18,400.
6. "Boss incoming" interstitial → Level 20, a Boss Level (§ Component Patterns, Playfield): one large devil with a health bar.
7. **Climax:** the Boss is destroyed; the Boss bonus floats over it; after server confirmation the toast "Checkpoint saved: Level 21" appears and the Run Score is banked.
8. She plays on and loses her last Life on Level 23 → Game Over: Run Score, "New Best!", Level reached 23.
9. Back on Mode Select the tile shows Checkpoint 21 and the new Banked Score; the Continue offer now reads "Continue from Level 21 — <Banked Score> pts".

Edges:
- Boss-defeat save fails → HUD notice "Couldn't save your Checkpoint yet — retrying."; play continues; the saved toast clears it when the save lands.
- Session expired before the Boss defeat → HUD notice "Your session expired. Log in at the end of this Run to save your Checkpoint."; play continues; at the end screen she logs in again and the held Boss-defeat save, then the final score, are sent with the same Run ID.
- Boss defeat rejected → "Score could not be verified…"; Checkpoint and Banked Score keep previous values.
- Later she starts from Level 1 and beats the Level 10 Boss → no toast; Checkpoint stays 21. She Continues from 21 and beats the Level 20 Boss again with a higher Run Score than her Banked Score → "Banked Score raised: X pts".
- She quits after the Boss → confirm → end screen "Game Over", cause "You quit"; Checkpoint 21 and Banked Score already saved.
- She clears Level 30 (Last Available Level) → "More levels coming soon" end screen; the Checkpoint is now 31, so the tile and chooser show Continue disabled with "New levels coming soon" and "We'll unlock Level 31 in a future update."
- Tab closed mid-Run → Run abandoned (§ State Patterns, Game screen).

### Flow 4 — UJ-4. Marina checks where she stands (played Saint Valentine's Day and Defender of the Fatherland Day)

1. From Mode Select she opens Leaderboard; Overall tab selected; skeleton rows → top 100.
2. Rows show Rank, Display Name, Overall Score and the three per-mode Bests (Christmas / New Year 0).
3. She is 143rd: her row is pinned below the list, separated, with rank, Display Name and Overall Score.
4. She arrows to "Saint Valentine's Day"; the view reloads.
5. **Climax:** she finds herself at rank 37, highlighted in place and marked "(you)".
6. She presses Esc → Mode Select.

Edges: load error → "Couldn't load the Leaderboard." + Retry; no score in a mode → "Play this mode to get ranked"; tie → same rank, earlier achiever above.

### Flow 5 — Dmitry registers with email after declining Google consent (new visitor, laptop browser)

1. Dmitry cancels the Google consent screen; on the Login page he activates "Register".
2. Registration form: email, password, Display Name, 16+ confirmation, Terms/Privacy acceptance (links open in a new tab); *Public Release*: bot check on submit.
3. Errors inline (duplicate email message per Voice and Tone; Display Name rules; password policy).
4. **Climax:** success → logged in → Mode Select with the verify banner.
5. Verification email, in the test inbox on the demo machine in Release 1 (validity per § State Patterns, Email verification landing). Link → "Email verified — you're on the Leaderboard." (or "Email verified — play a mode to join the Leaderboard." if he has no score above 0 yet) → Mode Select (logged in) or Login page. Existing Best Scores now appear on the Leaderboard.

Edges: expired link → Link expired; logged in → resend from the banner (60 s cooldown, rate-limited); logged out → "Log in to resend" → Login page → Mode Select banner. Same email later used with Google → takeover (§ State Patterns, Google login, existing email).

### Flow 6 — Pavel deletes his account (logged in, leaving the game)

1. Mode Select → Account menu → "Delete account"; the confirmation replaces the menu.
2. Confirmation explains: leaves the Leaderboard now, data erased within 30 days, irreversible. Cancel has focus.
3. Pavel types his Display Name or "DELETE" (case-insensitive, surrounding spaces ignored); Delete enables.
4. **Climax:** Delete → Login page: "Your account has been deleted."; he is gone from every Leaderboard view immediately, and his other open sessions go to the Login page.

Edge: failure → "Couldn't delete your account — try again." inline, nothing deleted. Data copy is not self-service: the Account menu and Privacy Notice show the Admin contact.

### Flow 7 — Admin Irina handles a reported Display Name (internal Admin tool)

1. Irina opens the Admin tool (separate URL and role) → Player search by Display Name.
2. Player detail: per-mode Checkpoint / Banked / Best, flags, rejected-submission log.
3. She picks an action (remove Best Score, reset progress, hide/unhide, force rename).
4. Confirm dialog previews the effect and requires a Reason.
5. **Climax:** Confirm → detail refreshes; audit log row shows Admin, time, target, action, reason and Before → After.
6. The effect on the Player follows § Component Patterns (Admin action with reason); for a force rename, the audit row records old name → placeholder and the Player sees the Forced rename modal on their next screen or Run.

## Responsive & Platform

| Condition | Behavior |
|---|---|
| Phone or tablet (primary input is coarse with no hover, e.g. `pointer: coarse` without `hover`); either this or the viewport rule alone shows the notice | Unsupported notice "Desktop browser required (min 1280×720)" at any URL; no Login, no gameplay. Touch capability alone never triggers it: touch-screen laptops with a fine pointer are supported desktops. |
| Desktop viewport < 1280×720 | Same notice replaces the screen; resizing above the minimum restores it without reload. If it happens mid-Run, the game auto-pauses under the notice. |
| Viewport ≥ 1280×720 | Playfield scales to fit, aspect ratio kept, remaining space empty. |
| Browser outside the supported matrix | Non-blocking unsupported-browser banner on the Login page and Mode Select (§ Component Patterns, Banner). |
| Offline at load | Browser-level failure; no offline mode. |
| Offline mid-Run | Play continues; HUD "Offline"; saves retried. |
| Multiple tabs | Each tab runs its own Run with its own Run ID; no cross-tab sync. |

## Open Questions

- Admin sign-in: Release 1 uses an Admin account created by a script, with its own login separate from Player login (initiative architecture ADR5). This file covers the Admin tool only after sign-in, plus the access-denied rule.
- Data-copy contact address shown in the Account menu and Privacy Notice depends on OQ-15b (DPO); the dev team acts as Admin (PRD D-32, resolves OQ-15a).
- Final Privacy Notice and Terms text depends on legal review (OQ-15b), before the Public Release. Release 1 shows draft texts that say all Release 1 data is deleted when the MVP ends (PRD D-31).
- Mid-Run session expiry: re-login in an overlay without leaving the end screen is preferred; whether it is possible depends on the auth architecture. Until then the fallback (warn, then leave the page and lose the unsaved score) applies.
- Incomplete onboarding: an Account created by Google login that never finishes onboarding (for example, an under-16 visitor) is kept under NFR-PRIV-2; whether it should be purged sooner is a PRD decision (FR-3, FR-23, NFR-PRIV-2).
- Hidden Player's own row: FR-20 excludes hidden Players from the Leaderboard, so a hidden Player sees no own row; FR-21 says the logged-in Player always sees their own standing. The PRD owner is to confirm that FR-20 wins (a PRD clarification, not a UX change).

## Requirement coverage

NFR rows quote the first sentence of each PRD NFR in full.

| Requirement | Covered in | Note |
|---|---|---|
| UJ-1. Olga signs up with Google and starts her first Christmas Run. | § Key Flows, Flow 1 | |
| UJ-2. Pavel resets a forgotten password. | § Key Flows, Flow 2 | |
| UJ-3. Olga returns, keeps her score and beats the Level 20 boss. | § Key Flows, Flow 3 | |
| UJ-4. Marina checks where she stands. | § Key Flows, Flow 4 | |
| FR-1: Email registration and verification | § Key Flows, Flow 5; § Component Patterns (Forms, Banner) | |
| FR-2: Email login and logout | § Voice and Tone; § State Patterns (Any authenticated screen); § Component Patterns (Account menu, End screen); § Foundation (Release scope) | |
| FR-3: Google social login (trusted provider) | § Key Flows, Flow 1; § State Patterns (Onboarding step) | |
| FR-4: Password reset | § Key Flows, Flow 2 | |
| FR-5: Access control | § Information Architecture; § State Patterns (Any authenticated screen) | |
| FR-6: Mode Select | § Data (Mode Select tile); § Component Patterns (Mode tile, Mode-entry chooser) | |
| FR-7: Per-mode Skin and look-and-feel | § Component Patterns (Skin loading, Playfield) | partial: look-and-feel and asset inventory in item-level DESIGN.md |
| FR-8: Hero control | § Interaction Primitives | |
| FR-9: Formation behavior | § Component Patterns (Playfield); § Interaction Primitives | |
| FR-10: Cover Shields | § Component Patterns (Playfield) | |
| FR-11: Bonus Targets | § Component Patterns (Playfield, Floating label) | |
| FR-12: Pause, Quit and abandoned Runs | § Interaction Primitives; § State Patterns; § Component Patterns (End screen) | |
| FR-13: Levels and Release Phases | § Component Patterns (Level interstitial, End screen, HUD); § Data | |
| FR-14: Difficulty curve | not UI | |
| FR-15: Boss Levels | § Key Flows, Flow 3; § State Patterns (Boss defeat); § Interaction Primitives (Gameplay moments) | |
| FR-16: Checkpoint resume with Banked Score | § Component Patterns (Mode-entry chooser); § Key Flows, Flow 3 | |
| FR-17: Scoring | § Data (End screen summary); § Interaction Primitives | |
| FR-18: Lives and end screens | § Interaction Primitives; § Data (End screen summary) | |
| FR-19: Power-ups | § Data (HUD); § Component Patterns (Floating label) | |
| FR-20: Leaderboard views and filters | § Data (Leaderboard row); § Component Patterns (Tabs) | |
| FR-21: Top 100 and own position | § Data (Leaderboard row); § Key Flows, Flow 4 | |
| FR-22: Freshness | § Component Patterns (Leaderboard table) | partial: the 10 s target is backend; UI refreshes on open, tab change and manually |
| FR-23: Privacy, Terms, age and data rights | § Information Architecture (surface 17); § Component Patterns (Legal links, Account menu, Delete-account confirmation); § Foundation (Storage); § Key Flows, Flow 5, Flow 6 | partial: Privacy Notice and Terms content by legal (OQ-15) |
| FR-24: Server-side Run validation | § State Patterns; § Voice and Tone | |
| FR-25: Moderation | § Key Flows, Flow 7; § Data (Admin); § Component Patterns (Admin action with reason, Forced rename modal) | partial: Admin sign-in decided in architecture |
| FR-26: Abuse controls | § Component Patterns (Forms); § State Patterns | Bot check from the Public Release only |
| NFR-PERF-1: Gameplay renders at a steady 60 FPS on a mid-range laptop (integrated graphics, 8 GB RAM) in a supported browser, including Boss Levels with heavy effects. | not UI | |
| NFR-PERF-2: A key press is applied on the next rendered frame (Hero movement or shot), measured with an in-game input-to-frame timestamp log on the reference device. | § Interaction Primitives (Controls map) | partial: measurement is not UI |
| NFR-PERF-3: First load to an interactive Login page takes no more than 3 s on a 20 Mbps connection. | § State Patterns (Login page "Interactive ≤3 s"); § Key Flows, Flow 1 step 1 | |
| NFR-PERF-4: Leaderboard, Run-start, Boss-defeat, score-submit and Checkpoint-save API calls respond in no more than 500 ms (p95). | § State Patterns | partial: latency target is backend; UI covers loading and error states |
| NFR-SEC-1: All traffic over a network uses HTTPS. | not UI | |
| NFR-SEC-2: Password policy: at least 8 characters, and checked against a common-password list. | § Component Patterns (Forms); § Voice and Tone | |
| NFR-SEC-3: Login, registration, verification-email, password-reset and Run endpoints are rate-limited (FR-2, FR-24, FR-26). | § State Patterns; § Voice and Tone | |
| NFR-SEC-4: Score, Banked Score and Checkpoint integrity is enforced server-side as in FR-24. | not UI | |
| NFR-SEC-5: Admin functions (FR-25) require a separate Admin role, are not reachable from Player Accounts, and are audited. | § Information Architecture; § State Patterns (Admin tool); § Key Flows, Flow 7 | |
| NFR-PRIV-1: GDPR-compliant handling from Release 1, which stores real testers' data; the Public Release is open to EU residents. | § Data (Leaderboard row, Admin, Session preferences); § Foundation (Storage) | |
| NFR-PRIV-2: Retention: Run records and rejected-submission logs are kept 90 days. | § Data (Admin) | partial: only retention labels are UI |
| NFR-PRIV-3: Product analytics (§10) use first-party events only, sent from the game to the product's own servers, with no third-party analytics SDKs or trackers. | not UI | |
| NFR-COMP-1: Supported on the latest two major versions of Chrome, Edge and Firefox on Windows and macOS, and Safari on macOS. | § Responsive & Platform | partial: only the unsupported-browser banner is UI |
| NFR-COMP-2: Minimum viewport 1280×720. | § Responsive & Platform | |
| NFR-REL-1: Checkpoint, Banked Score and Best Score writes are durable. | § State Patterns | |
| NFR-REL-2: From the Public Release, target availability is 99.5% monthly for the login, Leaderboard and save APIs. | not UI | |
| NFR-A11Y-1: Menus and the Login page are fully keyboard-operable and meet WCAG 2.1 AA contrast. | § Accessibility Floor | |
| NFR-A11Y-2: No full-screen flashing faster than 3 times per second (photosensitivity guideline), including fireworks and laser effects. | § Accessibility Floor | |
| NFR-LEG-1: All characters, art, music and SFX are original to this project. | not UI | |
| NFR-LEG-2: Holiday themes stay light-hearted and non-offensive (for example, "devils" and "bonfires" are cartoon-style), suitable for a general audience of 16+. | § Voice and Tone | partial: visual tone in item-level DESIGN.md |
| NFR-LEG-3 (before the Public Release): Legal confirms that AI-assisted assets meet "original to this project" for a public release. | not UI | |
| NFR-MNT-1: Level, difficulty, scoring, Power-up and Boss parameters, and the set of Available Levels, are data-driven. | not UI | |
| NFR-MNT-2: Adding a new Holiday Mode means supplying a new Skin and data set, with no change to core gameplay code. | not UI | |
| NFR-EVO-1 (provider-ready): More social login providers can be added later without changing the Account model. | not UI | |
| NFR-EVO-2 (monetization-ready): Release 1 has no monetization (D-12). | not UI | |
| NFR-EVO-3 (localization-ready): UI is English only in Release 1 (D-15). | § Foundation; § Voice and Tone (Microcopy) | |

## Change log

| date | ticket | changed screens |
|---|---|---|
| 2026-12-18 | FF-1 | Release 1 becomes a local-only MVP on a shared demo machine (PRD D-24…D-31): Foundation (Release scope); Registration form and Forgot password (bot check from the Public Release only); End screens (Log out); Login page (Google account picker); Any authenticated screen (session ends on browser close, 10-minute idle logout); Key Flows 1, 2, 3 and 5; Open Questions; Requirement coverage. |
| 2026-12-18 | FF-1 | Open Questions: the dev team acts as Admin (PRD D-32, resolves OQ-15a). No screen changes. |
