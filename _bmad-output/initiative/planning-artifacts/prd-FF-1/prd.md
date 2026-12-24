---
title: Vention Holiday Invaders
status: final
created: 2026-12-14
updated: 2026-12-24
tracker_id: "FF-1"
ticket: "FF-2"
---

# PRD: Vention Holiday Invaders

## 0. Document Purpose

This PRD defines the product requirements for the Initiative **FF-1 "Vention Holiday Invaders"**. It was authored under the PO Flow ticket FF-2. It serves the product owner, QA, UX, and the architects and teams who will receive Epics and User Stories when `vention-decomposition-flow` splits this Initiative.

The source requirements are the FF-1 description, plus the scope decisions confirmed with the product owner on 2026-12-14, 2026-12-15 and 2026-12-18 (§11.1). The Initiative UX design (`design/EXPERIENCE.md`) and the initiative architecture (`architecture/initiative-architecture.md`) build on this PRD. The game repository (`sources/forge-first-project`) is empty, so this is a greenfield product.

**Release framing:** the first release (**Release 1**) is a **local-only MVP**: it runs on one machine with no internet hosting, and the project team, QA, stakeholders and Vention colleagues play it there (D-24, D-25). It ships **Levels 1–30** of every Holiday Mode. A later **Public Release** puts the game on the internet. Further Levels follow in later **Release Phases** up to Level 100. All FRs apply from Release 1, except where an FR names the Public Release. Content counts (Levels, Bosses) are limited to the Available Levels of each Release Phase.

**Status:** decomposition is not blocked. No open question blocks Release 1. Public Release blockers: OQ-15b and OQ-16 (approved AI tools), plus the Release 1 exit criteria (§9.1, §11.2).

How to read it: terms in **§3 Glossary** are used verbatim everywhere else. Features (§4) group globally numbered functional requirements, **FR-1 … FR-N**. Each FR carries testable **Acceptance criteria**. Cross-cutting non-functional requirements are in §5. Anything inferred rather than confirmed is tagged inline as `[ASSUMPTION]` and collected in §11.3.

## 1. Vision

**Vention Holiday Invaders** is a web-based fixed-shooter arcade game in the classic "invaders" genre. The Player controls a **Hero** at the bottom of the screen and fires upward at descending **Formations** of **Enemies**. Each holiday is a separate **Holiday Mode** with its own **Skin**: Hero, Weapons, Enemies, Power-ups, backgrounds and audio.

Three Holiday Modes ship: **Christmas / New Year**, **Saint Valentine's Day** and **Defender of the Fatherland Day**. Each mode is a 100-**Level** campaign with a **Boss Level** every 10th Level, delivered in phases starting with Levels 1–30. Progress and score are saved per mode, so a long campaign can be played across many sessions.

Players compete on a shared **Leaderboard**, ranked per Holiday Mode and overall. That gives a reason to return across holidays and to master all three modes rather than one. The feel is festive and light-hearted, a familiar arcade classic dressed up for each holiday.

## 2. Target User

### 2.1 Jobs To Be Done

- **Functional:** have a quick, familiar arcade session in the browser during a break, with no install.
- **Emotional:** enjoy a festive, light-hearted theme, and feel progress as Levels and Bosses fall.
- **Social:** compare results with colleagues and other players on a Leaderboard, and climb the overall ranking by mastering every mode.
- **Contextual:** pick up where they left off days or weeks later, with their score intact, without replaying earlier Levels.

### 2.2 Non-Users (Release 1)

- People under the minimum age of 16 (FR-23).
- Mobile and tablet players. Desktop browser only (§7).
- Players who want to play anonymously. An **Account** is required to play (D-2).
- Players looking for multiplayer, co-op or real-time PvP.
- Release 1 only: anyone who is not at the demo machine. Release 1 is not reachable from the internet (D-24).

### 2.3 Key User Journeys

- **UJ-1. Olga signs up with Google and starts her first Christmas Run.**
  Olga, a developer at Vention, joins the December team demo. At the demo machine she opens the game in Chrome and lands on the **Login page**. She clicks "Continue with Google" and picks her account. She confirms she is 16 or older, accepts the Terms and Privacy Notice, chooses a Display Name, and arrives at the **Mode Select** screen. She picks Christmas / New Year and plays Level 1 as Santa in his sleigh, shooting party poppers at devils.
  - **Climax:** the first Formation clears and "Level 2" appears with her score.
  - **Resolution:** she loses all three Lives on Level 4. The Game Over screen shows her Run Score and her new Best Score, already visible on the Leaderboard.
  - **Edge case:** if she declines Google consent, she returns to the Login page with a neutral message and can use email registration instead. Her scores then appear on the Leaderboard only after she verifies her email.

- **UJ-2. Pavel resets a forgotten password.**
  Pavel registered with email two weeks ago and can't remember the password. On the Login page he clicks "Forgot password?" and enters his email. He receives a reset email and follows the link. He sets a new password and is logged in.
  - **Edge case:** if the link is older than its validity window or was already used, he sees "link expired" and can request a new one.

- **UJ-3. Olga returns, keeps her score and beats the Level 20 boss.**
  A few days later Olga logs in again at the demo machine and picks Christmas / New Year. Her Checkpoint is Level 11. The tile shows **Continue from Level 11 — 18,400 pts**, which is her **Banked Score**. She continues, and her Run Score starts at 18,400. She later faces the Level 20 **Boss**, a large devil with a health bar and its own attack patterns.
  - **Climax:** the Boss is destroyed, a Boss bonus is added, and her Checkpoint advances to Level 21 with her new Run Score banked.
  - **Resolution:** she loses her last Life on Level 23. Her Best Score updates to the higher Run Score, and the next Continue starts from Level 21 with the newly Banked Score.

- **UJ-4. Marina checks where she stands.**
  Marina has played the Saint Valentine's Day and Defender of the Fatherland Day modes. She opens the **Leaderboard**, which defaults to Overall. Her Overall Score is the sum of her two per-mode Best Scores, which ranks her 143rd. She isn't in the top 100, so her row is pinned at the bottom of the list. She switches the filter to "Saint Valentine's Day" and sees herself at rank 37, highlighted within the list.

## 3. Glossary

- **Player** — A person using the game through an Account.
- **Admin** — A staff member with permission to moderate the Leaderboard and Display Names, and to handle data requests (FR-25). Not a Player role.
- **Account** — A Player's identity. It is created by email registration or by Google social login (one Account per email address). It holds a unique **Display Name** shown on the Leaderboard. An Account is **Verified** once its email is confirmed: by the verification link (FR-1), by a password reset (FR-4), or by a Google login with a Google-verified email (FR-3). In Release 1, a verification link or password reset proves only access to the shared test inbox on the demo machine, not ownership of the email (D-30).
- **Login page** — The entry screen for registration, login, social login and password reset. All other screens require an authenticated session.
- **Holiday Mode** — One of three independent game campaigns: Christmas / New Year, Saint Valentine's Day, Defender of the Fatherland Day. Each has its own Skin, Levels, Checkpoint, Banked Score and Best Score.
- **Skin** — The full visual and audio theme of a Holiday Mode: Hero, Weapons, Enemies, Bosses, Power-ups, Cover Shields, backgrounds, UI accents, music and SFX.
- **Hero** — The Player-controlled character at the bottom of the screen. It moves horizontally and fires upward.
- **Weapon** — What the Hero fires. Each Holiday Mode has two: the **base shot**, and the **spread-shot weapon** used while the spread-shot Power-up is active (§4.2 table).
- **Projectile** — Any shot in flight: the Hero's Weapon shots going up, and Enemy or Boss shots coming down.
- **Enemy** — A hostile unit in a Formation. Enemy **types** differ in toughness and point value.
- **Formation** — The grid of Enemies in a Level. It moves side to side, steps down at the screen edge, and fires back.
- **Level** — One stage of a Holiday Mode, numbered 1–100. Cleared when every Enemy (or the Boss) is destroyed.
- **Public Release** — The first release hosted on the internet, after the local-only Release 1 (D-24). It adds the bot check (FR-26), availability targets (NFR-REL-2) and the legal and asset-review launch gates (D-26).
- **Release Phase** — A delivery increment that makes a further contiguous block of Levels available in every Holiday Mode. Release 1 ships Levels 1–30.
- **Available Levels** — The Levels shipped so far (Release 1: 1–30). The **Last Available Level** is the highest of them.
- **Boss Level** — Every 10th Level (10, 20 … 100). It features a single **Boss** with a health bar and distinct attack patterns instead of a standard Formation. There are 10 Bosses per Holiday Mode, 3 of them in Release 1.
- **Run** — One continuous play session in a Holiday Mode, identified by a server-issued Run ID (FR-24). It starts at Level 1 or at the Checkpoint with 3 Lives. It ends at Game Over, at Quit, on clearing the Last Available Level, or as **abandoned** when its Run ID expires without a final submission.
- **Checkpoint** — The Level a Continued Run starts from in a Holiday Mode: the Level after the highest Boss the Player has defeated in that mode (Level 1 before any Boss). It never exceeds 100: after the Level 100 Boss, the mode is **completed** (FR-6). Saved per Player per Holiday Mode.
- **Banked Score** — The Run Score saved together with the Checkpoint when its Boss was defeated, or raised when that Boss is defeated again with a higher Run Score (FR-15). A Continued Run starts with it as its Run Score. Never higher than the Best Score. Saved per Player per Holiday Mode.
- **Life** — One of the Hero's remaining attempts. A Run starts with 3. Losing the last Life is Game Over.
- **Cover Shield** — A destructible barrier between the Hero and the Formation or Boss.
- **Power-up** — A temporary or instant bonus dropped by destroyed Enemies (rapid fire, spread shot, temporary shield, extra Life), skinned per Holiday Mode.
- **Bonus Target** — A special unit that occasionally crosses the top of the screen in non-Boss Levels and is worth extra points.
- **Run Score** — The points of one Run, including the Banked Score it started with when Continued.
- **Best Score** — A Player's highest validated Run Score in a given Holiday Mode.
- **Overall Score** — The sum of a Player's Best Scores across the three Holiday Modes. A mode not yet played contributes 0.
- **Leaderboard** — The ranking of Verified Players. **Per-mode view:** by Best Score in the selected Holiday Mode. **Overall view:** by Overall Score.

## 4. Features

### 4.1 Accounts & Login

**Description:** The Login page is the gate to the game. A Player can register with email and password, or use Google social login, which creates the Account on first use. Every new Player confirms the minimum age and accepts the Terms of Use and Privacy Notice. Email-registered Players can play straight away, but appear on the Leaderboard only after verifying their email (D-6). From the Public Release, logged-in Players stay logged in across browser restarts until they log out or the session expires; in Release 1 the session ends when the browser closes (D-29). A Player who forgot their password resets it by email. Realizes UJ-1, UJ-2.

**Functional Requirements:**

#### FR-1: Email registration and verification
A visitor can create an Account with email, password and Display Name, and verify the email. Realizes UJ-1 (edge case).

**Acceptance criteria:**
- Registration requires a valid email, a password meeting the password policy (NFR-SEC-2), a unique Display Name, confirmation of the minimum age, and acceptance of the Terms of Use and Privacy Notice (FR-23). On success, the Player is logged in and taken to Mode Select.
- An email that already belongs to an Account is rejected with "An account with this email already exists — log in or reset your password". [ASSUMPTION: this email-enumeration risk is accepted, and mitigated by rate limits (FR-26, NFR-SEC-3), and from the Public Release also by the bot check.]
- A Display Name that is taken, shorter than 3 or longer than 20 characters, or fails the profanity filter is rejected with a field-level error. [ASSUMPTION: 3–20 characters.]
- A verification email with a single-use link is sent on registration. The link is valid for 24 hours, and the Player can request a new one from Mode Select. [ASSUMPTION: 24 h.]
- Until the Account is Verified, the Player can play and their Checkpoints, Banked Scores and Best Scores are saved, but the Player doesn't appear on the Leaderboard. Mode Select shows a "Verify your email to join the Leaderboard" banner. Once Verified, their existing Best Scores appear on the Leaderboard.

#### FR-2: Email login and logout
A registered Player can log in with email and password, and log out.

**Acceptance criteria:**
- Correct credentials take the Player to Mode Select. Incorrect ones show one generic error that does not reveal which field was wrong.
- After 5 consecutive failed attempts for an email, further attempts are throttled for 15 minutes (NFR-SEC-3). [ASSUMPTION: thresholds.]
- From the Public Release, the session persists across browser restarts for up to 30 days of inactivity. [ASSUMPTION.] In Release 1, where Players share the demo machine, the session ends when the browser closes (D-29).
- Logout ends the session. Any game screen then redirects to the Login page.
- Release 1 shared-machine protections (D-29): the session also ends after 10 minutes without input outside a Run [ASSUMPTION: 10 min]; every end screen offers Log out; the login form asks the browser not to save passwords.

#### FR-3: Google social login (trusted provider)
A visitor can register or log in with a Google account. Google is treated as a trusted identity provider (D-7, D-18). Realizes UJ-1.

**Acceptance criteria:**
- On first Google login, an Account is created from the Google-verified email and is Verified. Before reaching Mode Select, the Player confirms the minimum age, accepts the Terms of Use and Privacy Notice, and chooses a Display Name under the same rules as FR-1 (unique, 3–20 characters, profanity filter).
- A later Google login with the same Google identity opens the same Account.
- In Release 1, "Continue with Google" always shows Google's account picker, so the next Player on the demo machine is never signed in as the previous one (D-29).
- If the Google-verified email matches an existing **Verified** email Account, the Google identity is linked to it automatically. Its password keeps working, and progress and scores are kept.
- If the Google-verified email matches an existing **unverified** email Account, the Google identity is linked and takes over that Account. The existing password is removed, every other session of the Account is ended, and the Account becomes Verified. Progress and scores are kept. The owner can set a password again through password reset (FR-4). This closes the path where someone pre-registers another person's email.
- If the Google account's email is not verified by Google, no Account is created or linked, and the Player is asked to use email registration.
- If the Player cancels or denies consent, they return to the Login page with a neutral message, and no Account is created.
- Other social providers are out of scope for Release 1 (D-1).

#### FR-4: Password reset
A Player can reset a forgotten password, or set one for a Google-created Account. Realizes UJ-2.

**Acceptance criteria:**
- "Forgot password?" accepts an email and always shows the same confirmation, whether or not the Account exists.
- For an existing Account, a reset email with a single-use link is sent. The link is valid for 60 minutes. [ASSUMPTION.]
- A used or expired link shows "link expired" with an option to request a new one.
- Setting a new password that meets the policy logs the Player in, marks the Account Verified (from the Public Release, the link proves ownership of the email; in Release 1 see D-30), and ends all of the Account's other sessions.

#### FR-5: Access control
Only authenticated Players can reach Mode Select, gameplay and the Leaderboard (D-2).

**Acceptance criteria:**
- Opening any game or Leaderboard URL without a session redirects to the Login page, then back to the requested screen after login.
- There is no guest or anonymous play path.

### 4.2 Holiday Modes & Skins

**Description:** After login, the Player picks one of three Holiday Modes on the Mode Select screen. Each mode is a separate campaign with its own Skin. The mechanics, Level count and Boss cadence are the same in every mode. Only presentation, Enemy/Boss designs and tuning differ. Each mode's first Weapon is the base shot, and its second Weapon is the look of the spread-shot Power-up, so no extra controls are needed (D-20).

| Holiday Mode | Hero | Base shot | Spread-shot weapon | Enemies |
|---|---|---|---|---|
| Christmas / New Year | Santa Claus in his sleigh | Party poppers | Fireworks | Devils |
| Saint Valentine's Day | Saint Valentine | Hearts | Heart volley [ASSUMPTION: FF-1 names one weapon] | Bonfires |
| Defender of the Fatherland Day | Starship with a red star on its hull | Missiles | Lasers | Enemy starships |

**Functional Requirements:**

#### FR-6: Mode Select
A Player can choose any of the three Holiday Modes at any time. Realizes UJ-1, UJ-3.

**Acceptance criteria:**
- Mode Select shows all three Holiday Modes. They are always available, regardless of the calendar date (D-5).
- Each tile shows the Player's Checkpoint Level, Banked Score and Best Score in that mode.
- Choosing a mode always offers **Start from Level 1**, and **Continue from Level N (Banked Score)** when the Checkpoint is above Level 1 and is an Available Level.
- If the Checkpoint lies beyond the Last Available Level (for example 31 in Release 1), Continue is shown disabled with a "New levels coming soon" note. Start from Level 1 stays available.
- If the Player has defeated the Level 100 Boss, the tile shows the mode as **completed** ("Mode complete"), Continue is hidden, and Start from Level 1 stays available (D-10).

#### FR-7: Per-mode Skin and look-and-feel
Each Holiday Mode is fully presented in its own Skin, with a festive, classic-arcade feel.

**Acceptance criteria:**
- Hero, Weapons, Enemies, Bosses, Power-ups, Cover Shields, background, HUD accents, music and SFX all come from the active mode's Skin. No asset from another mode appears.
- Each mode's Hero, Weapons and Enemies match the table above. The spread-shot Power-up fires that mode's spread-shot weapon.
- Each mode has a visually distinct Boss for every Boss Level among its Available Levels (3 per mode in Release 1, 10 at Level 100).
- The product owner signs off each mode's Skin against the look-and-feel direction (festive, light-hearted, recognizably classic fixed-shooter) before the mode ships (D-22). The direction itself — references, palette, audio mood — is defined in the UX stage (`bmad-ux` DESIGN.md).
- All art and audio are original to this project, and every asset has a provenance record. From the Public Release, each asset passes the licensing review (NFR-LEG-1, D-13, D-26).
- Release 1 content per mode, at minimum: 4 Enemy types, 1 Bonus Target, 4 Power-up sprites, 3 Bosses, 3 backgrounds (one per block of 10 Levels), 2 music tracks (gameplay and Boss), and a full SFX set. [ASSUMPTION: the final inventory is set in the UX stage (`bmad-ux` DESIGN.md) and sizes the Skin Epics.]

### 4.3 Core Gameplay

**Description:** Classic fixed-shooter rules apply in every mode. The Hero moves left and right along the bottom and fires upward. The Formation moves side to side, steps down on reaching an edge, and fires back. Cover Shields absorb Projectiles from both sides and erode as they're hit. Bonus Targets occasionally cross the top of the screen in non-Boss Levels.

**Functional Requirements:**

#### FR-8: Hero control
A Player controls the Hero with the keyboard.

**Acceptance criteria:**
- Left/Right arrows and A/D move the Hero. Space fires. P or Esc pauses. [ASSUMPTION: key map, with no mouse or gamepad in Release 1.]
- The Hero cannot leave the playfield horizontally.
- The fire rate is capped. Hero Projectiles already on screen limit further shots unless a Power-up changes this. [ASSUMPTION: one or two Hero Projectiles in flight.]

#### FR-9: Formation behavior
The Enemy Formation follows genre-standard movement and attack rules.

**Acceptance criteria:**
- The Formation moves horizontally as a unit, and steps down one row each time it touches a playfield edge.
- Enemies fire Projectiles downward at intervals. An Enemy Projectile that hits the Hero costs one Life.
- If any Enemy reaches the Hero's line, the Run ends immediately (Game Over), regardless of remaining Lives.
- A Level is cleared when all Enemies in its Formation are destroyed.

#### FR-10: Cover Shields
Destructible Cover Shields stand between the Hero and the Formation or Boss, in every Level including Boss Levels (D-21).

**Acceptance criteria:**
- Each Level starts with fresh Cover Shields. [ASSUMPTION: 4 shields; reset every Level.]
- Projectiles from either side, and Enemies that touch a Cover Shield, erode Cover Shields progressively until they are gone.

#### FR-11: Bonus Targets
A Bonus Target occasionally crosses the top of the screen in non-Boss Levels.

**Acceptance criteria:**
- A Bonus Target appears at random intervals in non-Boss Levels and crosses the screen once. Boss Levels have no Bonus Targets (D-21).
- Destroying it awards bonus points (FR-17), shown at its position.

#### FR-12: Pause, Quit and abandoned Runs
A Player can pause and leave a Run. A Run left without Quit is closed safely.

**Acceptance criteria:**
- Pause freezes all gameplay and timers, and offers Resume and Quit.
- The game pauses automatically when the browser tab loses focus. [ASSUMPTION.]
- Quit ends the Run and submits its Run Score (FR-17). The Checkpoint and Banked Score keep their values.
- A Run that reached an end state (Game Over, Quit, or clearing the Last Available Level) but whose final submission failed is retried by the client while the game stays open and the Run ID is valid (NFR-REL-1). The pending submission is not stored across a page reload. [ASSUMPTION: no local storage, which keeps FR-23's strictly-necessary rule.]
- A Run interrupted mid-play (tab closed, connection lost, or a failed submission whose Run ID expires) is closed as abandoned. Checkpoint and Banked Score changes already saved at Boss defeats stand, but the Run's later points are not counted.

### 4.4 Levels, Difficulty & Bosses

**Description:** Each Holiday Mode is designed for 100 Levels, delivered in Release Phases (Release 1: Levels 1–30, D-9). Difficulty rises inside a Level as the Formation thins, and from Level to Level by raising Enemy speed and fire rate in turn (D-19). Every 10th Level is a Boss Level. Defeating a Boss saves the Checkpoint and Banked Score, so later Runs resume after it with the score intact (D-3, D-8). Realizes UJ-3.

**Functional Requirements:**

#### FR-13: Levels and Release Phases
Each Holiday Mode contains Levels 1–100, played in order within a Run. Only the Available Levels are playable.

**Acceptance criteria:**
- Release 1 makes Levels 1–30 available in every Holiday Mode: 27 standard Levels and 3 Boss Levels per mode.
- Clearing Level N, where N is below the Last Available Level, advances the Run to Level N+1 with the current Lives and Run Score kept.
- Clearing the Last Available Level ends the Run. If the Last Available Level is below 100, the end screen says "More levels coming soon". If it is Level 100, the end screen says "Mode complete". There is nothing after Level 100: no endless mode and no loop (D-10).
- A later Release Phase adds Levels by shipping content and data only (NFR-MNT-1). Saved Checkpoints and Banked Scores stay valid, so a Player whose Checkpoint was waiting (for example at 31) can Continue as soon as that Level ships.
- The HUD always shows the Holiday Mode, Level number, Run Score and Lives remaining.

#### FR-14: Difficulty curve
Difficulty increases within a Level, and from Level to Level one parameter at a time (D-19).

**Acceptance criteria:**
- Within a Level, Formation movement speed and fire rate increase as Enemies are destroyed.
- From one standard Level to the next, exactly one of two parameters rises, alternating: Formation movement speed first, then Enemy fire rate on the following Level, then speed again, and so on (Level 2: speed up; Level 3: fire rate up; Level 4: speed up; …). The other parameter is carried over unchanged.
- Boss Levels don't take part in the alternation. The standard Level after a Boss Level continues the alternation where it stopped.
- Bosses get stronger every 10 Levels: each successive Boss has more health and/or more complex attack patterns than the previous Boss in the same mode.
- Step sizes and Boss parameters live in data (tunable per Level and per mode) rather than being hard-coded (NFR-MNT-1).

#### FR-15: Boss Levels
Every 10th Level (10, 20 … 100) is a Boss Level.

**Acceptance criteria:**
- A Boss Level features one Boss with a visible health bar and at least two distinct attack patterns [ASSUMPTION], instead of a standard Formation. Cover Shields are present. There are no regular Enemies and no Bonus Targets (D-21). [ASSUMPTION: no regular Enemies alongside the Boss.]
- Destroying the Boss clears the Level and awards the Boss bonus (FR-17).
- The Boss-defeat event is validated by the server (FR-24) before it changes anything.
- When a Player defeats the Boss of Level 10·k, and Level 10·k+1 is higher than their current Checkpoint, the Checkpoint becomes Level 10·k+1 (for the Level 100 Boss, the mode becomes completed instead, and the Checkpoint stays 100). At the same time, the Banked Score becomes the validated Run Score at that moment (including the Boss bonus). Both are saved on the server immediately, so a crash or Quit afterwards doesn't lose them.
- When the defeated Boss is the one that set the current Checkpoint (a replay), the Banked Score becomes the higher of the saved Banked Score and the current validated Run Score.
- Whenever a Boss defeat changes the Banked Score (either rule above) and the new Banked Score exceeds the Player's Best Score in the mode, the Best Score is raised to it at the same time.
- Defeating a lower Boss changes neither the Checkpoint nor the Banked Score. The Checkpoint never moves backwards.

#### FR-16: Checkpoint resume with Banked Score
A Player resumes a Holiday Mode from their Checkpoint, keeping the score earned before it (D-8). Realizes UJ-3.

**Acceptance criteria:**
- **Continue** starts a new Run at the Checkpoint Level with 3 Lives and a Run Score equal to the Banked Score.
- **Start from Level 1** starts a Run with a Run Score of 0, and does not reset the Checkpoint or the Banked Score.
- Checkpoint and Banked Score are stored per Account and per mode on the server, and are the same on any desktop browser the Player logs in from.
- The Best Score is never lower than the Banked Score (FR-15 raises it at the Boss defeat), so a Continued Run that scores nothing more leaves the Best Score unchanged, even if the Run is abandoned.

### 4.5 Scoring, Lives & Power-ups

**Description:** Points come from destroyed Enemies (tougher types are worth more), Bonus Targets, defeated Bosses and cleared Levels. Extra Lives are awarded at score milestones and by a Power-up. Power-ups drop occasionally and are themed per Skin.

**Functional Requirements:**

#### FR-17: Scoring
The Run Score accumulates according to a defined point table.

**Acceptance criteria:**
- Each Enemy type has a fixed point value, and tougher types are worth more.
- Bonus Targets, Boss defeats and Level clears award bonuses. A Boss bonus exceeds any single Level-clear bonus.
- Point values are defined in data and are the same across Holiday Modes, so per-mode Leaderboards are comparable. [ASSUMPTION.]
- At the end of a Run (Game Over, Quit, or clearing the Last Available Level), the Run Score is submitted and validated (FR-24). If it exceeds the Player's Best Score for that mode, the Best Score is updated.

#### FR-18: Lives and end screens
Each Run starts with 3 Lives.

**Acceptance criteria:**
- Being hit by an Enemy Projectile or a Boss attack costs one Life. The Hero respawns after a short invulnerability period. [ASSUMPTION: about 2 s.]
- An extra Life is awarded each time the Run Score crosses a milestone. [ASSUMPTION: every 10,000 points.] Milestones already passed by the Banked Score at Continue don't award Lives. Lives are capped. [ASSUMPTION: max 5.]
- Losing the last Life, or an Enemy reaching the Hero's line (FR-9), triggers Game Over.
- Every end screen (Game Over, "More levels coming soon", "Mode complete") shows the Run Score, the Best Score and the Level reached. It offers **Retry**, Mode Select and Leaderboard. Retry is Continue when Continue is available (FR-6), and Start from Level 1 otherwise.

#### FR-19: Power-ups
Destroyed Enemies occasionally drop Power-ups that the Hero collects by touching them.

**Acceptance criteria:**
- The Release 1 set is three timed Power-ups (rapid fire, spread shot, temporary shield) and one instant Power-up (extra Life, subject to the cap).
- Each Power-up is drawn in the active mode's Skin. Spread shot fires the mode's spread-shot weapon (§4.2). The HUD shows active timed Power-ups with time remaining.
- A Power-up not collected before it leaves the screen is lost.
- Drop probability is defined in data. [ASSUMPTION: low single-digit percent per Enemy.]

### 4.6 Leaderboard

**Description:** The Leaderboard ranks Verified Players all-time in two views: per Holiday Mode by Best Score, and Overall by Overall Score (D-4). It shows the top 100, plus the Player's own position (D-11). Realizes UJ-4.

**Functional Requirements:**

#### FR-20: Leaderboard views and filters
A Player can view the Leaderboard filtered by Holiday Mode or Overall.

**Acceptance criteria:**
- Filter options: **Overall** (default), **Christmas / New Year**, **Saint Valentine's Day**, **Defender of the Fatherland Day**.
- Per-mode view: rows ordered by Best Score in that mode, descending. Overall view: rows ordered by Overall Score (the sum of the three per-mode Best Scores, where an unplayed mode counts 0), descending.
- Each row shows Rank, Display Name and score. The Overall view also shows the per-mode Best Scores that make up the total. [ASSUMPTION.]
- Ties share the rank, and the Player who reached the score first is listed first. [ASSUMPTION.]
- Only Verified Players with a score above 0 in the selected view appear. Players hidden by moderation (FR-25) don't appear.

#### FR-21: Top 100 and own position
The Leaderboard shows the top 100, and the logged-in Player always sees their own standing (D-11).

**Acceptance criteria:**
- At most the top 100 rows of the selected view are shown. There is no paging or search.
- If the Player is in the top 100, their row is highlighted in place.
- If the Player is outside the top 100, their row (rank, Display Name, score) is pinned at the bottom of the list, visually separated from it.
- A Player with no score above 0 in the selected view sees "Play this mode to get ranked" in place of the pinned row. An unverified Player sees "Verify your email to get ranked".

#### FR-22: Freshness
The Leaderboard reflects new Best Scores promptly.

**Acceptance criteria:**
- A new Best Score appears in both the per-mode and Overall views within 10 seconds of the Best Score changing (at a Boss defeat or at the end of a Run). [ASSUMPTION.]

### 4.7 Privacy & Legal

**Description:** Release 1 stores real testers' Accounts, so the privacy features ship with it (D-16, D-26). The legal review of the Privacy Notice and Terms is a Public Release gate.

**Functional Requirements:**

#### FR-23: Privacy, Terms, age and data rights
Players are informed how their data is used, agree to the terms, meet the minimum age, and can exercise their data rights.

**Acceptance criteria:**
- The Login page and the registration screen link to a **Privacy Notice** and **Terms of Use**, both reviewed by legal before the Public Release (OQ-15, D-26). Release 1 uses draft texts. The Release 1 Privacy Notice states that all Release 1 data is deleted when the MVP ends (D-31). The Privacy Notice states what is collected (email, Display Name, Google account identifier, password hash, age and Terms acceptance records, Checkpoints, scores, Run records, rejected-submission logs, moderation flags, Admin audit entries naming the Player, IP addresses used for rate limits, first-party usage events), why, how long it is kept (NFR-PRIV-2), the legal basis, and how to contact the Admin.
- For every new Account, email or Google, the Player must confirm they are **16 or older** and accept the Terms of Use and Privacy Notice before reaching Mode Select. The acceptance and its version are recorded with a timestamp. [ASSUMPTION: self-declared age, 16+ as the EU-wide safe default.]
- A logged-in Player can delete their Account from an Account menu, after a confirmation step. The Account leaves the Leaderboard immediately, and its personal data is erased within 30 days [ASSUMPTION]. Run records and rejected-submission logs of the Account are deleted, and Admin audit entries keep only a pseudonymous ID for it.
- A Player can request a copy of their data via the contact in the Privacy Notice. The Admin delivers it in a machine-readable format within 30 days [ASSUMPTION]. There is no self-service export in Release 1.
- Only strictly necessary cookies or storage (the session) are used, with no third-party analytics or advertising trackers, so no cookie-consent banner is required. [ASSUMPTION — confirm with legal, OQ-15.]

### 4.8 Fair Play, Moderation & Abuse Controls

**Description:** The Leaderboard needs score integrity and moderation from Release 1 (D-17). Protection against bots is completed by the bot check at the Public Release (D-28). Server-authoritative anti-cheat is deferred (§9.3).

**Functional Requirements:**

#### FR-24: Server-side Run validation
The server accepts Checkpoints, Banked Scores and scores only from validated Runs.

**Acceptance criteria:**
- Starting a Run obtains a server-issued Run ID bound to the Account, Holiday Mode, start Level and starting Run Score (0 or the Banked Score). Run IDs expire after 24 hours. [ASSUMPTION.]
- A Run ID accepts exactly one final score submission.
- A Run ID accepts one Boss-defeat event per Boss Level, starting from the first Boss Level at or after the Run's start Level. Events must arrive in Level order (for a Run starting at Level 11: Level 20, then Level 30).
- **Every** submission, both Boss-defeat events and the final score, is rejected and logged when the reported Run Score exceeds the starting Run Score plus the data-defined maximum points of the Levels cleared so far. It is also rejected when the elapsed time since Run start is below the data-defined minimum for those Levels.
- Run starts and submissions are rate-limited per Account. [ASSUMPTION: for example, 60 Run starts per hour.]
- A rejected submission shows the Player a neutral "score could not be verified" message. Their previous Best Score, Checkpoint and Banked Score are kept.
- Server-authoritative gameplay simulation or replay verification is out of scope for Release 1 (§9.3).

#### FR-25: Moderation
An Admin can correct the Leaderboard and moderate Display Names.

**Acceptance criteria:**
- An Admin can remove a specific Best Score. The Best Score then falls back to the highest remaining validated Run Score kept in Run records (NFR-PRIV-2) for that mode, or 0. If the Banked Score in that mode is now higher than the Best Score, it is lowered to the Best Score.
- An Admin can reset a Player's Checkpoint and Banked Score in a mode, and hide or unhide a Player from all Leaderboard views.
- An Admin can force-rename an offensive Display Name. The Player must choose a new one before their next screen or Run.
- Every Admin action is recorded with the Admin, time, target and reason.
- An Admin can see the log of rejected submissions (FR-24) per Player.
- An internal admin tool with minimal UI is acceptable in Release 1. [ASSUMPTION.]

#### FR-26: Abuse controls
Entry points are protected against mass sign-ups, and from the Public Release also against bots.

**Acceptance criteria:**
- From the Public Release, registration and password reset require passing a bot check (a CAPTCHA or an equivalent challenge). Release 1 has no bot check (D-28). [ASSUMPTION: the provider is chosen in architecture for the Public Release.]
- Registrations, verification-email resends and reset requests are rate-limited per email and per Account (NFR-SEC-3). From the Public Release they are also rate-limited per IP. Release 1 has no per-IP limits, because every Player uses the same machine. [ASSUMPTION: limit values are set in architecture.]
- Display Names pass a profanity filter at email registration (FR-1), at Google onboarding (FR-3) and on rename (FR-25).

## 5. Cross-Cutting Non-Functional Requirements

### 5.1 Performance

- **NFR-PERF-1:** Gameplay renders at a steady 60 FPS on a mid-range laptop (integrated graphics, 8 GB RAM) in a supported browser, including Boss Levels with heavy effects. [ASSUMPTION: reference device.]
- **NFR-PERF-2:** A key press is applied on the next rendered frame (Hero movement or shot), measured with an in-game input-to-frame timestamp log on the reference device. [ASSUMPTION.]
- **NFR-PERF-3:** First load to an interactive Login page takes no more than 3 s on a 20 Mbps connection. Each Holiday Mode's Skin assets load on demand when the mode is first chosen, with a loading indicator, in no more than 5 s. [ASSUMPTION: targets.]
- **NFR-PERF-4:** Leaderboard, Run-start, Boss-defeat, score-submit and Checkpoint-save API calls respond in no more than 500 ms (p95). [ASSUMPTION.]

### 5.2 Security

- **NFR-SEC-1:** All traffic over a network uses HTTPS. Release 1 on `localhost` is exempt. Passwords are stored only as salted hashes with a modern adaptive algorithm.
- **NFR-SEC-2:** Password policy: at least 8 characters, and checked against a common-password list. [ASSUMPTION.]
- **NFR-SEC-3:** Login, registration, verification-email, password-reset and Run endpoints are rate-limited (FR-2, FR-24, FR-26).
- **NFR-SEC-4:** Score, Banked Score and Checkpoint integrity is enforced server-side as in FR-24. The client is never trusted as the sole source of a score.
- **NFR-SEC-5:** Admin functions (FR-25) require a separate Admin role, are not reachable from Player Accounts, and are audited. How Admin accounts are provisioned and sign in is decided in architecture.

### 5.3 Privacy

- **NFR-PRIV-1:** GDPR-compliant handling from Release 1, which stores real testers' data; the Public Release is open to EU residents. Data minimization: only the data listed in FR-23 AC1 is stored. Email is never shown to other Players. Only the Display Name appears on the Leaderboard, which is visible only to logged-in Players.
- **NFR-PRIV-2:** Retention: Run records and rejected-submission logs are kept 90 days. IP addresses used for rate limits are kept only for the rate-limit window (at most 24 hours). Age and Terms acceptance records and moderation flags live as long as the Account. Admin audit entries are kept 24 months, with the Player pseudonymised after Account deletion. Account data is kept until the Account is deleted or has been inactive for 24 months, whichever comes first. [ASSUMPTION.]
- **NFR-PRIV-3:** Product analytics (§10) use first-party events only, sent from the game to the product's own servers, with no third-party analytics SDKs or trackers. [ASSUMPTION — legal to confirm the legal basis, OQ-15.]

### 5.4 Compatibility & Platform

- **NFR-COMP-1:** Supported on the latest two major versions of Chrome, Edge and Firefox on Windows and macOS, and Safari on macOS. [ASSUMPTION.]
- **NFR-COMP-2:** Minimum viewport 1280×720. The playfield scales to keep its aspect ratio. Mobile and tablet are not supported, and a notice says so.

### 5.5 Reliability

- **NFR-REL-1:** Checkpoint, Banked Score and Best Score writes are durable. A browser crash or network loss after a Boss defeat or at Run end must not lose a saved Checkpoint. A failed final submission is retried as FR-12 says. [ASSUMPTION.]
- **NFR-REL-2:** From the Public Release, target availability is 99.5% monthly for the login, Leaderboard and save APIs. [ASSUMPTION.]

### 5.6 Accessibility & Comfort

- **NFR-A11Y-1:** Menus and the Login page are fully keyboard-operable and meet WCAG 2.1 AA contrast. Gameplay offers a mute control and separate music and SFX volume controls. [ASSUMPTION: no color-blind palette in Release 1.]
- **NFR-A11Y-2:** No full-screen flashing faster than 3 times per second (photosensitivity guideline), including fireworks and laser effects.

### 5.7 Legal & Content

- **NFR-LEG-1:** All characters, art, music and SFX are original to this project. No third-party IP and no copied sprites, sounds or names from existing games. Assets are AI-assisted with a licensing review (D-13). Each asset has a provenance record: generating tool and model, prompt or source, the tool's license and commercial-use terms, any human edits, and the reviewer's approval. Every asset in Release 1 has a record. From the Public Release, no asset ships without an approved record (D-26).
- **NFR-LEG-2:** Holiday themes stay light-hearted and non-offensive (for example, "devils" and "bonfires" are cartoon-style), suitable for a general audience of 16+.
- **NFR-LEG-3 (before the Public Release):** Legal confirms that AI-assisted assets meet "original to this project" for a public release. A cultural-sensitivity review covers all three Skins, in particular the Defender of the Fatherland Day mode and its red-star imagery for an international audience (D-23).

### 5.8 Maintainability & Evolution

- **NFR-MNT-1:** Level, difficulty, scoring, Power-up and Boss parameters, and the set of Available Levels, are data-driven. Release Phases and tuning need no engine change.
- **NFR-MNT-2:** Adding a new Holiday Mode means supplying a new Skin and data set, with no change to core gameplay code. [ASSUMPTION — future holidays expected.]
- **NFR-EVO-1 (provider-ready):** More social login providers can be added later without changing the Account model.
- **NFR-EVO-2 (monetization-ready):** Release 1 has no monetization (D-12). The Account and Skin model should not rule out later entitlements, such as premium Skins.
- **NFR-EVO-3 (localization-ready):** UI is English only in Release 1 (D-15). All user-facing text is externalized so other languages can be added later.

## 6. Information Architecture

- **Login page:** login (email/password), "Continue with Google", Register, Forgot password, links to the Privacy Notice and Terms of Use.
- **Onboarding step (new Accounts):** age confirmation, Terms and Privacy acceptance, Display Name.
- **Mode Select (home after login):** three Holiday Mode tiles, each with Checkpoint, Banked Score and Best Score; a verify-email banner for unverified Accounts; links to the Leaderboard and the Account menu (Logout, Delete account).
- **Game screen:** playfield and HUD (mode, Level, Run Score, Lives, active Power-ups); Pause overlay.
- **End screens:** Game Over, "More levels coming soon", "Mode complete". Each shows Run Score, Best Score and Level reached, with Retry, Mode Select and Leaderboard.
- **Leaderboard:** filter (Overall + 3 modes), top 100, own row highlighted or pinned at the bottom.
- **Admin tool (Admin only):** moderation, Display Name renames, rejected-submission log (FR-25).

## 7. Platform

Desktop web browser only (FF-1), keyboard input. Release 1 runs locally on one machine, with no internet hosting (D-24). That machine needs internet access only for Google sign-in (FR-3). The Public Release is hosted on the internet. [ASSUMPTION: online-only; the game needs its server.] In Release 1, verification and password-reset emails (FR-1, FR-4) arrive in a test inbox on the demo machine, not in Players' own mailboxes. Everyone at the demo machine can open that inbox, so anyone present can verify an address or reset any email Account's password. This risk is accepted for Release 1 (D-30). Accounts, Checkpoints, Banked Scores and scores live on the server. There is no offline play.

## 8. Non-Goals (Explicit)

- No mobile, tablet or touch support, and no native or desktop app.
- No multiplayer, co-op, chat, friends lists or social sharing.
- No guest or anonymous play.
- No time-windowed Leaderboards (daily, weekly or seasonal). All-time only. No Leaderboard paging or search.
- No content after Level 100: no endless mode, no loop.
- No user-generated content and no level editor.

## 9. MVP Scope

### 9.1 In Scope — Release 1 (local MVP)

- **Accounts:** email registration with verification, Google login as a trusted provider, password reset, logout, session that ends when the browser closes (D-29), shared-machine protections (FR-2), age and Terms acceptance (FR-1…FR-5, FR-23).
- **Content:** all three Holiday Modes with complete Skins for **Levels 1–30**: per mode, 27 standard Levels and 3 Bosses; 81 standard Levels and 9 Bosses in total (FR-6, FR-7, FR-13…FR-15).
- **Gameplay:** core gameplay, Lives, scoring, Power-ups, Bonus Targets, and Checkpoint resume with Banked Score (FR-8…FR-12, FR-16…FR-19).
- **Leaderboard:** Overall and per-mode filters, top 100, and own position (FR-20…FR-22).
- **Privacy and fair play:** Privacy Notice and Terms (draft texts), age confirmation, Account deletion, manual data export, server-side Run validation, moderation, rate limits and the profanity filter (FR-23…FR-26). No bot check (D-28).
- **Platform:** local-only, on one machine (D-24).

**Release 1 goal and exit criteria** [ASSUMPTION: drafted 2026-12-18 for product owner review]

- **Goal:** prove the full game loop, the progress model and the Leaderboard with real players before investing in hosting, and collect feedback on difficulty and fun.
- **Exit criteria** (all must hold before the Public Release starts):
  - every FR applicable to Release 1 passes QA on the demo machine, with no open critical or high bugs;
  - at least 15 colleagues complete at least one Run, and every Holiday Mode has Runs from at least 5 Players;
  - at least one Player defeats the Level 10 Boss in each Holiday Mode;
  - the product owner signs off every mode's Skin (D-22);
  - the feedback collected at the demo is reviewed and its changes are planned.

### 9.2 Out of Scope for Release 1

- Everything in §8 Non-Goals (permanent).
- Everything that moves to the Public Release (D-24): internet hosting, the bot check (FR-26), the availability target (NFR-REL-2), the success-metric targets (§10), and the launch gates: legal review of the Privacy Notice, Terms and the cookie and analytics basis, AI-asset originality confirmation and the cultural-sensitivity review (NFR-LEG-3).
- No monetization, such as ads, purchases or premium Skins. Possible in the future (D-12, NFR-EVO-2).
- No social providers other than Google (D-1).
- No localization beyond English (D-15).
- Levels 31–100: 63 standard Levels and 7 Bosses per mode (21 Bosses in total). They are delivered in later Release Phases (§9.3).
- Display Name change by the Player, and self-service data export.
- Server-authoritative anti-cheat (replay or simulation verification).
- Achievements, statistics pages, replays.

### 9.3 Release Phases (roadmap)

- **Release 1 (local MVP):** see §9.1.
- **Public Release:** hosts the game on the internet and adds what §9.2 moves to it. It starts with an empty database: no Release 1 Account, score or acceptance is carried over (D-31). Its gates are its launch gates (D-26), OQ-15b, OQ-16 and OQ-18, and QA of the features it contains with no open critical or high bugs; it does not wait for the whole of Release 1 (D-36).
- **Later Release Phases:** add further Levels in contiguous blocks until Level 100, each a content and data release (NFR-MNT-1). Block size and cadence are to be decided (OQ-13).
- **Later hardening, reviewed after the Public Release based on usage:**
  - server-authoritative anti-cheat for top-100 scores;
  - self-service data export;
  - more social providers;
  - stronger age assurance if required.

## 10. Success Metrics

*Public Release targets (D-27). Release 1 records the same first-party events (NFR-PRIV-3), but no targets apply to it. [ASSUMPTION: target values are first estimates, to be recalibrated after the Public Release.]*

**Primary**
- **SM-1: Return rate.** At least 40% of Players who complete a Run play again on another day within 14 days. Validates FR-16, FR-13.
- **SM-2: Mode breadth.** At least 30% of active Players have a Best Score in 2 or more Holiday Modes. Validates FR-6, FR-20 (Overall view).

**Secondary**
- **SM-3: Sign-up completion.** At least 85% of visitors who open registration (email or Google) reach Mode Select. Validates FR-1, FR-3, FR-23.
- **SM-4: Boss progression.** At least 50% of Players who start a mode defeat the Level 10 Boss. Validates FR-14, FR-15 (difficulty is approachable).
- **SM-5: Stability.** At most 0.5% of Runs end with a client error or a failed submission. Validates NFR-REL-1.
- **SM-6: Verification rate.** At least 70% of email-registered Accounts are Verified within 7 days. Validates FR-1.

**Counter-metrics (do not optimize)**
- **SM-C1: Last-Available-Level completion rate** should stay low (rare and prestigious). Don't tune difficulty down to raise SM-4 at the cost of late-game challenge. Counterbalances SM-4.
- **SM-C2: Session length** is not a goal. The game targets short break sessions, and longer sessions are not "better". Counterbalances SM-1.
- **SM-C3: Rejected-submission rate** (FR-24) should stay near 0 for honest Players. Don't make validation so strict that it rejects legitimate high scores. Counterbalances SM-5.
- **SM-C4: Bot-check friction.** Don't tighten FR-26 so far that SM-3 drops. Counterbalances SM-3.

## 11. Decisions, Open Questions & Assumptions

### 11.1 Confirmed Decisions (product owner)

| ID | Decision | Date | Resolves |
|---|---|---|---|
| D-1 | Social login in Release 1 is Google only. | 2026-12-14 | — |
| D-2 | An Account is required to play. There is no guest play. | 2026-12-14 | — |
| D-3 | Progress is saved per mode. Continued Runs start at the Checkpoint after the highest defeated Boss, with 3 Lives. | 2026-12-14 | — |
| D-4 | Per-mode Leaderboard score = Best Score (best single Run). Overall Score = sum of per-mode Best Scores. All-time only. | 2026-12-14 | — |
| D-5 | All Holiday Modes are always available, with no seasonality. | 2026-12-15 | OQ-1 |
| D-6 | *(revised 2026-12-15)* Email-registered Players can play straight away, but must verify their email before appearing on the Leaderboard. | 2026-12-15 | OQ-3 |
| D-7 | A Google login auto-links to an existing email Account with the same email. | 2026-12-15 | OQ-4 |
| D-8 | A Continued Run carries over the score earned before the Checkpoint (Banked Score). | 2026-12-15 | OQ-2 |
| D-9 | Content is released in phases: Levels 1–30 first, further Levels phase by phase up to 100. | 2026-12-15 | Content cost |
| D-10 | After Level 100 there is an end screen only. | 2026-12-15 | OQ-6 |
| D-11 | Leaderboard shows the top 100 rows, with the Player's own position pinned at the bottom when outside them. | 2026-12-15 | OQ-7 |
| D-12 | No monetization in the first release. It is possible in the future. | 2026-12-15 | OQ-9 |
| D-13 | Art and audio are AI-assisted, with a licensing review. | 2026-12-15 | OQ-11 |
| D-14 | *(revised 2026-12-15; superseded by D-24 on 2026-12-18)* Release 1 is public on the internet. This supersedes "internal first". | 2026-12-15 | OQ-12, OQ-14 |
| D-15 | UI is English only in Release 1. | 2026-12-15 | OQ-10 |
| D-16 | Privacy baseline: GDPR-compliant, self-service Account deletion, manual data export, no third-party trackers (FR-23, NFR-PRIV-1…3). | 2026-12-15 | OQ-5 |
| D-17 | Anti-cheat baseline: server-issued Run IDs, plausibility checks on every submission including Boss-defeat events, rate limits, Admin moderation (FR-24, FR-25). Server-authoritative validation is deferred. | 2026-12-15 | OQ-8 |
| D-18 | Google linking follows the trusted-provider model: a Google login takes over a matching unverified email Account, removing its password and ending its sessions (FR-3). | 2026-12-15 | Review: hijack path |
| D-19 | Level-to-level difficulty rises one parameter at a time: Enemy speed, then fire rate on the next Level, alternating (FR-14). | 2026-12-15 | Review: FF-1 difficulty rule |
| D-20 | Each mode's first Weapon is the base shot. The second is the spread-shot Power-up's look, with no extra controls. | 2026-12-15 | Review: two weapons |
| D-21 | Boss Levels have no Bonus Targets and keep Cover Shields. | 2026-12-15 | Review: Boss Level rules |
| D-22 | The product owner signs off each mode's look-and-feel, with the direction defined in the UX stage. | 2026-12-15 | Review: festive feel |
| D-23 | *(partly superseded by D-24…D-28 on 2026-12-18: the public-launch items move to the Public Release)* Because Release 1 is public, it includes: GDPR and legal (Privacy Notice, Terms, 16+ age, data export), abuse controls (bot check, rate limits, Display Name moderation), email verification, and the AI-asset originality and cultural-sensitivity reviews. | 2026-12-15 | Public launch |
| D-24 | Release 1 is a local-only MVP on one machine, with no internet hosting. A later Public Release brings back internet hosting, the bot check, availability targets and the legal and asset-review launch gates. | 2026-12-18 | Initiative architecture (ADR3) |
| D-25 | Release 1 is played by the project team, QA, stakeholders and Vention colleagues on the demo machine. Their scores fill the Leaderboard. | 2026-12-18 | Release 1 audience |
| D-26 | Release 1 keeps the privacy features (16+ confirmation, Terms and Privacy acceptance, Account deletion, manual data requests) and asset provenance records. The legal review of texts, AI-originality confirmation and cultural-sensitivity review move to the Public Release. | 2026-12-18 | OQ-15, OQ-16 timing |
| D-27 | Success-metric targets apply from the Public Release. Release 1 records first-party events with no targets. | 2026-12-18 | §10 |
| D-28 | No bot check in Release 1. Rate limits and the profanity filter stay. | 2026-12-18 | Initiative architecture (ADR9) |
| D-29 | In Release 1 the session ends when the browser closes, because Players share the demo machine. The 30-day persistent session applies from the Public Release. Release 1 adds an idle timeout, Log out on end screens, Google's account picker and no saved passwords (FR-2, FR-3). | 2026-12-18 | Shared demo machine |
| D-30 | In Release 1, email verification and password reset prove only access to the shared test inbox on the demo machine. The Account-takeover risk this opens is accepted for Release 1. | 2026-12-18 | Review: shared test inbox |
| D-31 | The Public Release starts with an empty database. Release 1 data is not migrated and is deleted when the MVP ends. | 2026-12-18 | Review: Release 1 data |
| D-32 | The dev team acts as Admin for moderation, Account deletion and data requests. | 2026-12-18 | OQ-15a |
| D-33 | The dev team performs the AI-asset licensing and cultural-sensitivity reviews (NFR-LEG-1, NFR-LEG-3). | 2026-12-18 | OQ-16 (who reviews) |
| D-34 | The dev team creates and owns the Google Cloud project and the OAuth client for Google sign-in (FR-3). | 2026-12-18 | OQ-17 |
| D-35 | Release 1 runs without Docker: Node.js, PostgreSQL and the mail catcher are installed directly on the machine. Installation part replaced by D-37. | 2026-12-24 | Change proposal 2026-12-24 |
| D-36 | The Public Release runs on free-tier hosting, is open to anyone, and may follow the first playable version without waiting for all of Release 1. All its launch gates still apply before it opens. | 2026-12-24 | Change proposal 2026-12-24 |
| D-37 | Release 1 is a lightweight version and needs only Node.js on the machine. The database is embedded in the application (PGlite) instead of an installed PostgreSQL server, and emails are saved to a folder instead of going to a mail catcher; that folder is the test inbox. A PostgreSQL server and real email delivery come with the Public Release. Replaces the installation part of D-35; Release 1 still runs without Docker. | 2026-12-24 | Product owner |

### 11.2 Open Questions

- **OQ-13 (Release Phases):** What is the block size and cadence of the Release Phases after Release 1 (for example +10 Levels per phase, or +35 twice)? This drives Epic planning for content. *Not blocking for Release 1.*
- **OQ-15 (legal):**
  - **OQ-15b (legal):** Who is the legal/DPO contact for the Privacy Notice, Terms and the analytics and cookie basis? *Blocks the Public Release, not Release 1 or decomposition.*
- **OQ-16 (approved AI tools):** Which AI tools are approved for commercial-use assets? The reviewer is decided (D-33). *Blocks the Public Release, not Release 1 or decomposition.*
- **OQ-18 (free hosting):** Free tiers sleep when idle and stop at their limits. Which values replace NFR-REL-2 (99.5%) and the response-time targets while hosting is free? Does Vention allow personal data of players on a free third-party service, in an EU region? *Blocks the Public Release, not Release 1.*

*Resolved, with the decision in the "Resolves" column of §11.1:* OQ-1 seasonality of modes · OQ-2 score on a resumed Run · OQ-3 email verification · OQ-4 Google linking to email Accounts · OQ-5 privacy regime and data rights · OQ-6 content after Level 100 · OQ-7 Leaderboard size · OQ-8 anti-cheat depth · OQ-9 monetization · OQ-10 UI languages · OQ-11 who produces art and audio · OQ-12 audience and hosting · OQ-14 how to restrict an internal release · OQ-15a who acts as Admin · OQ-17 Google OAuth client owner.

### 11.3 Assumptions Index

- §4.1 FR-1: registration reveals that an email is already registered (accepted risk); Display Name 3–20 characters; 24 h verification link.
- §4.1 FR-2: 5 failed attempts then a 15-minute throttle; 30-day session from the Public Release; 10-minute idle timeout in Release 1.
- §4.8 FR-26: no per-IP limits in Release 1; limit values set in architecture.
- §9.1: Release 1 goal and exit criteria (draft for product owner review).
- §4.1 FR-4: 60-minute single-use reset link.
- §4.2 table: Valentine's spread-shot weapon is a "heart volley".
- §4.2 FR-7: minimum Release 1 content inventory per mode.
- §4.3 FR-8: key map Arrows/A-D, Space, P/Esc; no mouse or gamepad; one or two Hero Projectiles in flight.
- §4.3 FR-10: 4 Cover Shields, reset every Level.
- §4.3 FR-12: auto-pause on tab blur; no local storage for pending submissions.
- §4.4 FR-15: Boss Levels have no regular Enemies; at least two Boss attack patterns.
- §4.5 FR-17: same point table across modes.
- §4.5 FR-18: about 2 s respawn invulnerability; extra Life every 10,000 points; max 5 Lives.
- §4.5 FR-19: low drop rate, defined in data.
- §4.6 FR-20: Overall row shows the per-mode breakdown; ties broken by earliest achievement.
- §4.6 FR-22: Leaderboard freshness within 10 s.
- §4.7 FR-23: self-declared age 16+; 30-day erasure and export windows; no cookie banner needed (legal to confirm).
- §4.8 FR-24: 24 h Run ID expiry; Run-start rate limit.
- §4.8 FR-25: minimal internal admin tool.
- §4.8 FR-26: bot-check provider chosen in architecture for the Public Release.
- §5 NFR-PERF-1…4: reference device and performance targets.
- §5 NFR-SEC-2: password policy.
- §5 NFR-PRIV-2: retention periods for Run records, logs, IP addresses, audit entries and Account data.
- §5 NFR-PRIV-3: first-party analytics legal basis.
- §5 NFR-REL-1: retry of failed final submissions.
- §5 NFR-COMP-1: browser matrix.
- §5 NFR-REL-2: 99.5% availability.
- §5 NFR-A11Y-1: no color-blind palette.
- §5 NFR-MNT-2: new modes added by data and Skin only.
- §7: online-only; the game needs its server.
- §10: success-metric target values.
