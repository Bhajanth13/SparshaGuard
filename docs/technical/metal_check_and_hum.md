# Metal check and 50 Hz hum clue (planned, 16 December 2026)

Two additions to the sensing plan. **Neither is measured or simulated yet**: they are not in
`simulation/`, the digital twin (`demo/`) or rule F2, and no headline number depends on them. Gate 1
(one bench build since 18 Dec 2026, `gate1_one_build.md`) builds and tests them; the details, wiring and tests are in the Gate 1 repo
(`SparshaGuard-Gate1`: `docs/05_stage_b_plan.md` items B7 and B8, tests E13 and E14, `host/hum.py`).

## 1. Metal check: an inductive sensor that tells metal from a hand

**Problem it targets.** The simulation's commonest unwanted wrist holds are the strap on a metal pole,
her own hand on the watch and the wrist on a table (`design_notes.md`). The transmit check already
handles her own hand. A metal railing or table is still a look-alike, and earthed metal can also move
her body voltage.

**What it is.** An inductance-to-digital converter (TI LDC1612/LDC1614) keeps a small coil and capacitor
oscillating and measures the frequency. Metal near the coil carries eddy currents that lower the coil's
inductance, so the frequency rises; skin conducts far too poorly for that. Steel needs a sensor
frequency above 1 MHz so that it reads like other metals (TI application note SNOA957B, *LDC Target
Design*, 2021).

**Datasheet values** (TI SNOSCY9A, LDC1612/LDC1614): 2.7–3.6 V; 2.1 mA typical while converting (chip
only, plus up to 1.5 mA of coil drive); 35 µA sleep, 0.2 µA shutdown; sensor 1 kHz–10 MHz; I2C 0x2A or
0x2B; 4 × 4 mm package.

**Role in the rules.** It only *cancels* a wrist hold that starts together with a metal contact. It
never starts a PIN prompt, and it never cancels the struggle, skin-response or sound paths. Known risk,
to be measured: a stranger's metal ring, bangle or watch pressed on the coil could look like metal and
cancel a real grab.

**Coverage, honestly.** One coil sees metal within about one coil diameter in front of it (the Gate 1
coil is 16 mm). A coil under the watch face sees metal against the face; the clasp side needs a second
coil; the sides of the wrist stay unseen.

**Power (estimate, not measured).** Waking once per 250 ms frame for about 1 ms and shutting down in
between comes to roughly 15 µA, about 0.4 mAh a day.

**In the flagship, if E13 keeps it:** a bare LDC chip (4 × 4 mm) with a printed coil under the case top,
on the safety core's I2C bus, with the threshold E13 measures.

## 2. 50 Hz hum shift: an extra indoor clue

**Idea.** Indoors, her body picks up the 50 Hz field of the building wiring, and the static channel sees
it as a small hum. When another person touches her, the two bodies pick up the field together, so the
size and timing of that hum can jump. This does not need the two people to carry different charges, so
it could help where the static step fails (two people at nearly the same voltage). Using the body as an
antenna for mains noise comes from Cohn, Morris, Patel and Tan, *Your noise is my command: sensing
gestures using the body as an antenna* (CHI 2011) and *Humantenna* (CHI 2012), who also found that the
signal varies a lot between places and changes when lights and appliances switch.

**Role in the rules.** A clue in the 2-of-N fusion, never a trigger. Her own arm near wiring, a fan or
light being switched, or walking into another room change the hum too, and outdoors, in a car or on a
bus away from wiring there is nothing to use. It costs no hardware: the existing static channel already
records the hum.

**Method.** In each valid static window, a 50 Hz sine is fitted to the signal after a one-period moving
average is subtracted (so a contact step does not leak in). A shift is a sudden change in its size or
in its phase, after the grid's slow frequency drift is removed. Starting thresholds (20 %, 20°) are
placeholders; Gate 1 test E14 measures real touches and look-alikes and decides whether the clue is kept.
