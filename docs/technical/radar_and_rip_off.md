# Radar clue and instant rip-off alert (planned, 18 December 2026)

Two additions to the plan. **Neither is measured yet.** The radar is not in `simulation/`, the digital
twin (`demo/`) or rule F2, and no headline number depends on it. The strap loop is new hardware for the
rip-off alert; the twin's existing strap-removal check is unchanged. Gate 1 (one bench build since 18 Dec 2026, `gate1_one_build.md`) builds and tests
both; the details, wiring and tests are in the Gate 1 repo (`SparshaGuard-Gate1`:
`docs/05_stage_b_plan.md` items B9 and B10, tests E15 and E16).

## 1. 60 GHz radar: "someone is very close"

**Idea.** A small radar inside the watch, looking out through a thin non-metal window (plastic, glass or
ceramic, about 1 mm or less), sees that something is within arm's reach and whether it shows the slow
motion of a breathing person rather than a still pole or wall.

**Role in the rules.** A clue in the 2-of-N fusion, never a trigger, and ignored while her wrist is
moving. Its limits:
- It sees one cone, on the watch-face side. Her own body blocks the far side and behind her.
- In crowds (a bus, a queue, a market) someone is always close, so it adds little there.
- It moves with her wrist, so when her arm moves, still objects can look like motion.
- A metal case or metal-coated glass in front of it blocks it.

**Parts.** In a watch: Acconeer A121 (about 5.5 × 5.2 mm, low power) or Infineon BGT60TR13C (more
antennas, more power). For the Gate 1 bench: the SparkFun XM125 board (Acconeer A121 module, I2C, ships
with a presence detector that reports distance, a fast-motion score and a slow-motion score), ₹4,673 at
DigiKey India, seen 18 Dec 2026. Its power draw is not given by SparkFun and is not assumed here; test
E15 measures it, along with range, person vs object, her own movement, crowds and window loss.

**Power plan.** Woken only when the IMU or the microphone sees something unusual, then sleeping again.
Whether that fits the battery is decided by E15's current measurement.

## 2. Instant rip-off alert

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
