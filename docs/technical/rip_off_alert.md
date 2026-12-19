# Instant rip-off alert (planned, 18 December 2026)

**Not measured yet.** The strap loop is new hardware for the rip-off alert; the twin's existing strap-removal
check is unchanged. Gate 1 (one bench build since 18 Dec 2026, `gate1_one_build.md`) builds and tests it; the
details, wiring and test are in the Gate 1 repo (`SparshaGuard-Gate1`: `docs/05_stage_b_plan.md` item B10,
test E16).

## Behaviour and normal removal

**Behaviour.** While Guard Mode is on, a forced removal sends the alert at once (SMS with location, the
112 call, audio recording), with **no 15 s PIN window**: an attacker who has taken the watch would just
throw it away during a countdown. The twin already does this for strap removal (`demo/firmware.js`:
"Strap removed: electrode lost skin contact", checked from the moment Guard Mode is on).

**Normal removal.** She switches Guard Mode off with her PIN before taking the watch off; while Guard
Mode is off, taking it off does nothing. If she forgets, the alert goes out and she ends it with her
real PIN (contacts are told she is safe). That false alarm is accepted on purpose as the price of no
countdown. The duress PIN still fakes "Guard Mode off" and alerts silently.

**Two sensing paths, either one is enough:**
1. **Strap loop (new hardware).** A wire runs through both straps and closes at the clasp (on the Gate 1
   band, through a pair of press studs). Opening the clasp or cutting a strap opens the loop within
   milliseconds.
2. **Off-the-wrist sweep (existing).** The sweep matches the watch's own off-wrist signature (0.6 s in
   the twin). This catches the watch dragged over her hand with the clasp still closed.

A sharp jerk on the IMU is added to the alert's message when present, but not required, because a strap
cut carefully or a watch slid off slowly has no jerk. If Gate 1 test E16 shows false off-wrist matches
while the watch is worn, the sweep path will also require a jerk; the strap loop path never will.

**In the flagship.** A contact in the clasp (or a small magnet and Hall switch) with a wire moulded into
each strap, read directly by the safety core (nRF5340), so a frozen app processor can't block it.
