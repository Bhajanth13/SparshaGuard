# Gate 1 as one build (planned, 18 December 2026)

Gate 1 used to have two stages: Stage A (the two touch channels) and Stage B (everything else, later).
Since 18 Dec 2026 they are **one bench build**: everything on the table except the band and what has to
touch her wrist or face out from it, built and tested one sensor at a time. The details are in the Gate 1
repo (`SparshaGuard-Gate1`): `docs/06_one_build.md` (pins, buses, bring-up order), `docs/05_stage_b_plan.md`
(items B1–B12, numbers kept), `docs/04_test_protocol.md` (tests E0–E22) and `docs/07_firmware_plan.md`.

**Nothing here is measured, and none of it changes `simulation/`, the digital twin (`demo/`), rule F2
or any headline number.**

## What the bench build adds to the touch core

| Item | Bench part | Role | Gate 1 test |
|---|---|---|---|
| Motion (B1) | BMI270 in the pod | struggle, running, her own arm | E17 |
| Skin response (B2) | two pads, amplifier in the box | fear or startle rise | E18 |
| Transmit check (B4) | the sweep chain at 100 kHz | her own hand vs a stranger | E19 |
| Heart rate (B11, new) | MAX30102 on the strap | a sudden rise as a body clue, ignored during exercise | E20 |
| Sound (B12, new) | INMP441 microphone on a forearm holder | a scream as a clue; her code word starts the PIN prompt | E21 |
| Metal check (B7) | LDC1612 on the pod lid | cancels a wrist hold against metal | E13 |
| 50 Hz hum (B8) | software | an indoor touch clue | E14 |
| Radar (B9) | XM125 on a forearm holder | someone within reach, a clue only | E15 |
| Rip-off alert (B10) | strap loop + the sweep's off-wrist check | alert at once in Guard Mode | E16 |
| All together | — | time to prompt, PIN handling, unwanted prompts per hour | E22 |

## How the bench decides (differs from the twin)

The twin (`demo/firmware.js`) keeps rule F2, with heart rate as confirmation only and the microphone
recording only after a prompt. The bench build tests a wider rule, written in
`firmware/src/guard.cpp` of the Gate 1 repo (43 checks on the PC, not yet run on hardware):

- Rule F2's paths still prompt alone (wrist, anywhere, EDA path, struggle, a step while running), the
  wrist path vetoed while the metal check sees metal. Her code word also prompts alone.
- Otherwise **2 of N**: clues from two different groups within 5 s, at least one strong. Groups: contact
  (person step strong, hum shift weak), body (skin-response rise and heart-rate jump, both strong),
  sound (scream, strong), near (radar, weak).
- Rip-off in Guard Mode alerts at once; the PIN rules (15 s, wrong or no PIN alerts, duress PIN alerts
  silently) are the twin's.

If E13–E22 show that a clue helps, it can then be added to the simulation and the twin with measured
numbers. Until then it stays out.

## Microphone privacy on the bench

The rig sends only loudness and a scream score by default. Raw clips are recorded only in labelled test
sessions, with the consent of everyone who can be heard.
