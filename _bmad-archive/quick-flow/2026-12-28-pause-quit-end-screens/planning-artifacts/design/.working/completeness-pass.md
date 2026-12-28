Run start: 2026-12-28T13:00:00Z

No Figma, prototype index or component library: state coverage only, against the ticket (FF-22) and EXPERIENCE.md.

K1 (Game — How to play): compared
K2 (Game — Pause overlay, incl. auto-paused): compared
K3 (Game — Quit confirmation): compared
K4 (Game — countdown): compared
K5 (Game — end screen, incl. save states): compared
K6 (Game — HUD, Offline and Lives): compared
K7 (Menu — Your results, user request): compared

Not listed as built states: session expired, Retry busy / Run-start errors, rank, Leaderboard, Log out (outside the ticket); unsupported viewport notice (already in the code).

F1 (medium) K5: EXPERIENCE § End screen summary says Best Score reads "Saving score…" until confirmed, and on rejected keeps the previous Best with "New Best!" suppressed. K5.1 shows "New Best!" unconditionally; K5.2 covers only the status line.
F2 (low) K2: K2.1 names "the hint line" without saying it appears only when auto-paused ("Paused while you were away — press P or Esc to resume."), or what a manual pause shows in its place.
F3 (low) K5: K5.4 does not say what "Your results" shows on the end screen with no result yet; only K7.1 has the empty rule.
F4 (low) K5: K5.1 says "title and cause"; "More levels coming soon" and "Mode complete" have no cause (Game Over and Quit only).

## Settled

F1 fixed in K5.1
F2 fixed in K2.1
F3 fixed in K5.4
F4 fixed in K5.1
