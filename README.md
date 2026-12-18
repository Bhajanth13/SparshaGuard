# SparshaGuard

**A smartwatch for women's safety that raises the alarm when someone else grabs her.**
Team: Bhajanth V, Sukruth A Chinnur · RV University.

> **Final plan (18 Dec 2026):** the Gate 1 idea proposal (not public; the website's front page summarises it) and the
> [complete wiring diagram](docs/final/SparshaGuard_Gate1_Wiring_Diagram.pdf). Gate 1 is a battery-powered bench prototype
> (a table box with an ESP32, wired to a 3D-printed wrist band) that senses ten parameters and is built in fourteen additive
> steps, each proven by its own test (E0–E22). Nothing has been built or measured yet. The website's front page presents this
> plan; the simulation study below (v0.3) is the exploration that came before it. Earlier material the final plan does not use
> (pitch decks, videos, older model versions) is in [`preliminary-brainstorming/`](preliminary-brainstorming/README.md).

Most safety apps need her to find her phone and press SOS. SparshaGuard flips the default: once
Guard Mode is on, another person's hand held at the watch for 2 seconds starts a 15-second PIN
countdown. No PIN or a wrong PIN sends her live location to her contacts, calls 112 and records
audio. A duress PIN shows "Cancelled" but alerts silently. Pulling the watch off alerts at once.
The same electrode also reads her body's static charge, so a stranger who grabs her anywhere and
pulls her is caught too, while her own hand, metal, a phone or a brush in a crowd are ignored.

## Try the demo

**Online:** https://bhajanth13.github.io/SparshaGuard/ (front page), with the
[digital twin](https://bhajanth13.github.io/SparshaGuard/demo/) and the
[physics explorer](https://bhajanth13.github.io/SparshaGuard/explorer/).
The site is published by GitHub Pages from the `main` branch (Settings → Pages → Deploy from a
branch → `main`, folder `/ (root)`); `index.html` is the front page and `.nojekyll` makes GitHub
serve the files as they are.


Open **`demo/sparshaguard_demo.html`** in any browser (download it and double-click; it works
offline). Press **Play all** for the guided story (about 2 minutes), or switch to **Try it yourself**
and touch her. The watch's own decision logic runs on a simulated sensor built from the physics
below; nothing is scripted to succeed.

## Where things are

```
SparshaGuard/
├── index.html          front page of the website: the final Gate 1 plan (GitHub Pages serves the repo root)
├── assets/figures/     the proposal's flowcharts and wiring figures, shown on the front page
├── demo/               the digital twin web page + its sensor, firmware and tests
├── explorer/           the physics explorer web page + its model
├── simulation/         all Python: the model, every study, the 3D (fem/) and SPICE (ltspice/) checks
├── results/            what the simulation produces: data/, figures/, classifier/
├── docs/
│   ├── technical/      design notes and the write-up of each study
│   ├── sources/        every parameter value and the paper it comes from
│   └── final/          the final plan's complete wiring diagram (PDF)
├── tools/              build the web pages, check the numbers agree, update the deck
├── preliminary-brainstorming/  decks, videos, screenshots and the v0.1 / v0.2 models, kept for reference
├── NOTES.md            how the team works on this repo
└── requirements.txt    Python versions the results were made with
```

Each folder has its own short `README.md`. Run every script from anywhere: paths are resolved
from the script's own location.

## Results at a glance

| | Result | How we know |
|---|---|---|
| Wrist grab, signal change | ~16 % of full scale (noise ~0.1 %) | circuit model; 72 published sources logged in total |
| Wrist grabs caught | 97 % (demo), 68–74 % (study, incl. his palm over her watch face) | 120 random trials; hours of simulated daily life |
| Grabs anywhere on her body | 70–77 % averaged over 7 places (study, bodies at 1–100 V), 90 % (demo, ~10 V); first design 13 %, wrist only | `simulation/passive_stream.py`, demo check |
| A grab that only holds her (she freezes) | 65–67 % caught through her skin response (fused rule of 14 Oct: 0 %) | demo check |
| Watch pulled off | 100 % caught, no false alarms | demo headless check |
| Unwanted PIN prompts | 2 in 9 simulated hours (demo); 0.06–0.17 per hour from strangers (study). First design: ~4–5 per hour | same simulations |
| Guard Mode rules (PIN to switch off, duress, "I'm safe") | 14 of 14 tests pass | `node demo/test_firmware.js` |
| Model correctness | Python solver = SPICE to 0.0001 %; 3D solver = MIT FastCap within 1 % | `simulation/ltspice/`, `simulation/fem/` |

All headline numbers are generated into `results/data/headline_numbers.json` by
`python tools/check_consistency.py`, which also fails if any file still quotes an older number.
The demo and study differ because the demo draws fewer, typical grabs at ~10 V while the study
sweeps body voltage, context and grab type; quote the study range when in doubt.

**How the fused watch decides.** A PIN prompt needs *another body*. When another person touches
her, the two bodies share static charge and her voltage jumps in under a millisecond; her own
footsteps and movements are slower, metal holds her at 0 V, and a phone pulls her only a few %.
Her own hand on the glass can still shift the reading, so a small 100 kHz current sent from the
steel back checks for it: that current jumps only when her own hand covers the watch. So the watch
prompts when (wrist) the sweep sees a hand held 2 s *and* another body touched her, or (anywhere)
another body touched her *and* either the accelerometer feels her arm being pulled or her skin
conductance rises 1–4 s later, the fear response that still comes when she freezes. Two
things are still estimates until Gate 1: how charged people are on Indian floors (results hold
from about 1 V to 100 V with the bootstrapped input, the best measured shield and an ADS1115),
how often a grab pulls her
arm (70 % assumed), and how strongly her wrist skin responds to fear. See
`docs/technical/whole_body_fusion.md` and `docs/technical/new_channels.md`.

**Second ground (7 Nov 2026, simulated):** a second receiver with its own battery and floating ground
(in the strap clasp, a pendant or an anklet) sees a touch anywhere whatever the static charge: 0.9 %
in the clasp, 7 % on a pendant, 25 % on an anklet, against 0.16 % for the watch alone. But the two
grounds must barely couple (under ~0.01 pF for a clean signal), so the clasp version is marginal and
lost while she moves; and holding a railing or sitting down change it as much as a person does. It is
an extra clue, not a clear sign on its own. See `docs/technical/second_ground.md` (fig20–fig21).

**Signs of assault from her own movement** (digital twin; thresholds are estimates, because no
published wrist data for assaults was found):
- *Struggling to get free* (accelerometer + gyroscope): 5 or more irregular jerks over 2 g in 4 s
  with the wrist turning faster than 400°/s asks for the PIN even when no touch was felt.
- *Running*: not an alarm by itself (people run for buses), but while she runs any touch asks for
  the PIN at once.
- *Microphone*: turns on when the PIN prompt starts; the correct PIN deletes the recording, and no
  PIN, a wrong PIN or the duress PIN sends it with SMS + GPS.
- *Heart rate*: confirmation only (it rises too slowly to start an alarm); the alert reports it.

**Planned for Gate 1 (16 Dec 2026), not yet measured or in the digital twin:**
- *Metal check*: a small inductive sensor (TI LDC1612) that tells a metal pole or table from a hand.
  It only cancels a wrist hold against metal; it never starts a prompt.
- *50 Hz hum clue*: a sudden change in the mains hum her body picks up indoors, as one more clue for
  the fused rules (never a trigger; useless outdoors). No extra part.

See `docs/technical/metal_check_and_hum.md`.

**Planned for Gate 1 (18 Dec 2026), not yet measured:**
- *60 GHz radar*: a small radar looking out from the watch face that sees someone within arm's reach
  and breathing like a person. One clue for the fused rules, never a trigger; blind on her far side and
  of little use in crowds. Not in the digital twin.
- *Instant rip-off alert*: in Guard Mode, a strap opened or cut (a new wire loop through the strap) or
  the watch pulled off the wrist (the twin's existing strap-removal check) alerts at once, with no PIN
  countdown. She switches Guard Mode off with her PIN before taking the watch off normally.

See `docs/technical/radar_and_rip_off.md`.

**Gate 1 is now one bench build (18 Dec 2026), not yet measured:** the touch channels plus every
added sensor on one table rig, built one at a time, including a heart-rate jump and a scream as clues
and a spoken code word that starts the PIN prompt, combined by a 2-of-N rule. The twin and the numbers
above don't use any of it. See `docs/technical/gate1_one_build.md`.

**Honest status:** this is a simulation study. Every value comes from a published paper or from
geometry, and the remaining estimates are marked. The next stage, **Gate 1**, is a
battery-powered prototype whose measurements replace those estimates before any number is
quoted as a device result. A map of the whole project is in `docs/technical/project_map.svg`.

## The science, in detail

Simulation study v0.3. It models what a battery-powered wrist sensor actually measures when
another person touches the wearer, generates a labelled synthetic dataset, trains contact
classifiers, and runs the full detection pipeline through simulated hours of daily life.

> **Status: sourced, not yet calibrated.** v0.3 takes its values from the proposal's Touché
> references and 14 further published sources (body capacitance with footwear, skin under a
> metal electrode, fabric, the watch's return path, body-to-body coupling, hand area, shield
> performance, ADC noise). Every value and its source is in `docs/sources/parameter_sources.md` and
> `docs/sources/SparshaGuard_paper_values.xlsx`. The values still estimated are marked [E]; Gate 1
> measurements on the real board should replace them before any number is quoted as a device result.

## How to run

```bash
pip install -r requirements.txt
python simulation/make_figures.py      # physics figures, fig0-fig4               (~40 s)
python simulation/make_dataset.py      # synthetic dataset, 18,000 events         (~15 s)
python simulation/train_classifier.py  # classifiers, fig5-fig7                   (~40 s)
python simulation/event_stream.py      # pipeline over simulated hours, fig8-fig9  (~3 min on 2 cores)
python simulation/event_stream.py --figs-only   # redraw fig8-fig9 from saved results
python tools/build_explorer.py    # rebuild the interactive page after editing its sources
python simulation/rebuild_csv.py       # write the CSV from the .npz (numpy + pandas only)
python simulation/fem/hand_near_strap.py   # 3D field calculation: his hand near the strap (~2 min)
python simulation/whole_body.py        # whole-body touch study, fig10-fig12      (~5 s)
python simulation/second_ground.py     # second, separately grounded node, fig20-fig21 (~1 min)
python simulation/ltspice/spice_crosscheck.py  # check the circuit solver against SPICE, fig13 (~5 s, needs ngspice)
FASTCAP=/path/to/fastcap python simulation/fem/fastcap_crosscheck.py  # check the 3D result against FastCap, fig14 (~2 min)
python simulation/fusion_study.py      # static channel on paper: rules vs body voltage, fig15-fig16 (~10 s)
python simulation/passive_stream.py    # time-domain static channel + fused alarm rules, fig17-fig18 (~2.5 min)
node demo/check_demo.js     # check the demo's sensor + firmware headless (~4 min)
node demo/test_firmware.js  # Guard Mode state-machine tests (~1 s)
python tools/build_demo.py        # rebuild the digital-twin demo page (quotes demo/demo_check.json)
python tools/check_consistency.py   # headline numbers + stale-claim scan (run last)
```

Open `explorer/sparshaguard_explorer.html` in any browser for the interactive explorer, and
`demo/sparshaguard_demo.html` for the digital-twin demo (both work offline except for web fonts).

## Files

**`simulation/`** (Python)

| File | What it is |
|---|---|
| `sg_model.py` | The electrical model. Every parameter is tagged with its source |
| `sg_passive.py` | Passive static channel in time: her body voltage at 500 Hz, wrist accelerometer, and the firmware's contact-step detector |
| `sg_newch.py` | Her own hand on the glass, skin-stretch noise, the 100 kHz transmit check (shunt mode rejected, fig19) and skin response (EDA); rule F2 |
| `sg_features.py`, `plotstyle.py`, `paths.py` | Classifier features; shared figure style; where results are written |
| `make_figures.py` | Equivalent circuit and physics figures (fig0–fig4) |
| `make_dataset.py`, `rebuild_csv.py` | Monte Carlo dataset generator; rebuild the CSV from the `.npz` |
| `train_classifier.py` | SVM and random-forest classifiers, evaluation (fig5–fig7) |
| `event_stream.py` | Time-domain pipeline: baseline tracking, hysteresis, sustain rule, prompts per hour (fig8–fig9) |
| `whole_body.py` | Can it detect a touch anywhere on her body? Active-sweep limit, passive channel (fig10–fig12) |
| `second_ground.py` | A second receiver with its own ground (clasp, pendant, anklet): touches anywhere vs look-alikes (fig20–fig21) |
| `fusion_study.py`, `passive_stream.py` | Fused alarm rules (sweep + static + motion) over body places and body voltages (fig15–fig18) |
| `fem/` | Boundary-element 3D solver, the hand-near-strap calculation, and the FastCap cross-check (fig14) |
| `ltspice/` | The circuit as SPICE netlists and the ngspice cross-check (fig13) |

**`results/`**

| File | What it is |
|---|---|
| `data/*.json` | Numeric results behind every figure; `headline_numbers.json` is the one to quote |
| `data/sparshaguard_synthetic_v0_3.npz` | The dataset; `..._phase.npz` and `..._baseline.npz` add phase and baseline amplitude. The CSV copy (40 MB) is not stored: run `python simulation/rebuild_csv.py` |
| `figures/` | All figures, fig0–fig21, 200 dpi PNG |
| `classifier/svm_dual_shield.joblib` | Trained SVM for the recommended hardware design |

**`demo/` and `explorer/`** (the website)

| File | What it is |
|---|---|
| `demo/sparshaguard_demo.html` | Digital twin: the watch firmware running on a simulated sensor (built by `tools/build_demo.py` from `page_src.html`, `sensor.js`, `firmware.js` and `explorer/model.js`) |
| `demo/firmware.js` | Guard Mode logic of the safety core: detection rules and the PIN state machine |
| `demo/check_demo.js`, `demo/demo_check.json` | Headless check of the twin against the study's rates |
| `demo/test_firmware.js` | Tests of the Guard Mode rules: PIN, duress, switching off, "I'm safe", strap removal |
| `explorer/sparshaguard_explorer.html` | Physics explorer (built by `tools/build_explorer.py` from `page_src.html` + `model.js`) |

**`docs/`**

| File | What it is |
|---|---|
| `technical/design_notes.md` | Hardware (flagship architecture), sensing physics, false-trigger strategy, Gate 1 test rules |
| `technical/whole_body_detection.md`, `whole_body_fusion.md`, `new_channels.md`, `second_ground.md` | Write-ups of the whole-body, fusion, new-channel and second-ground studies |
| `technical/findings_integrated_v0_3.md` | What changed from v0.2 to v0.3 and why |
| `technical/consistency_pass_2026-11-06.md` | What the 6 Nov 2026 consistency pass changed, and why |
| `technical/project_map.svg` (`.mmd`) | One-page map of the whole project |
| `sources/parameter_sources.md` | Every value, where it comes from, and what Gate 1 should measure |
| `sources/*.xlsx` | Every value found in the papers, with full references (built by `tools/`) |
| `final/` | The final plan's complete wiring diagram (PDF), 18 Dec 2026. The idea proposal itself is not public; the front page summarises it |

**`tools/`, `preliminary-brainstorming/`**

| File | What it is |
|---|---|
| `tools/build_demo.py`, `tools/build_explorer.py` | Rebuild the two web pages after editing their sources |
| `tools/check_consistency.py` | Builds `results/data/headline_numbers.json` and fails if any file quotes a stale number |
| `tools/build_sources_xlsx.py`, `tools/build_paper_values_xlsx.py` | Build the source workbooks in `docs/sources/` |
| `preliminary-brainstorming/` | Material the final plan does not use, kept for reference: pitch decks and scripts, videos and screenshots, the v0.1 and v0.2 models. See its README |

### Dataset columns

`design` (single / dual / dual_shield), `environment` (street_shoes / sandals / barefoot_tile / car_seat),
`label` (no_contact / object / self / other_person), `subtype` (e.g. wrist, shoulder, bystander,
railing_wrist), `near_watch`, `score_pct` (RMS amplitude change, % of full scale), then
`da_000`–`da_199`: amplitude change at each of Touché's 200 sweep frequencies (1 kHz to 3.48 MHz
in 17.5 kHz steps), as a fraction of full scale. Frequencies are in `results/data/sweep_frequencies.csv`.

## The model in one paragraph

The open-source Arduino Touché circuit (10 kΩ, 10 mH, 100 pF tank) sweeps 200 frequencies from
1 kHz to 3.5 MHz, as Touché did, and an envelope detector reads the amplitude at the sense node.
The sense node touches the skin through a dry stainless-steel electrode (Goyal et al.). The watch
ground **floats** on the battery: it couples back to the surroundings through only about
0.4–1.5 pF (Datta et al., Maity et al.) and to the wrist through a few pF (geometry). The wearer
couples to the surroundings through 110–250 pF depending on footwear (Jonassen). A second person
couples to her through skin, fabric (Ng & Reaz) or just proximity (Nath et al.), and to the watch
through his hand on the outer electrode or through proximity. Three hardware designs are
compared: single electrode, inner + outer electrode, and inner + outer + driven shield (TI).

## Main findings (v0.3)

1. **Shoes and clothing are not the problem.** Footwear barely changes the wrist-grab signal
   (fig 3), and with measured skin and fabric values a hand through a shirt still couples strongly.
2. **Location is the problem.** With the recommended design, a wrist grab with his palm on the
   outer electrode changes the sweep by a median ~16% of full scale. Every other grab, the
   forearm included, changes it by ~0.11–0.12%, the same as the measurement noise (forearm uses
   the 3D field calculation since 12 Oct 2026; see "Checked against independent solvers"). The
   capacitive sensor alone can't see those grabs; they need the motion and audio paths (fig 2).
3. **The outer electrode is what makes wrist grabs visible.** Median wrist-grab change: single
   electrode ~0.25%, + outer electrode ~13%, + driven shield ~16%. A real driven shield only
   removes half to three-quarters of the strap's coupling to the wrist (TI), so its benefit is
   smaller than v0.2 assumed, but still positive.
4. **Bench tests mislead.** Earthing the circuit (USB to a charging laptop) makes a shoulder grab
   look about 20x bigger than on battery (fig 4). Gate 1 must run on battery.
5. **The sensor sees "a hand at the watch", but can't reliably tell whose.** His palm on the
   outer electrode and her own palm on it change the sweep almost identically (16.4% vs 16.2%
   with typical values). The classifier recognises her own hand as a hand 95–99% of the time and
   calls it "other person" only 3–6% of the time, but it calls a stranger's wrist grab "other
   person" only ~40% of the time and "a hand at the watch" 61–73% (fig 6). So the design should
   prompt for the PIN on any hand at the watch and let the PIN decide, not rely on the classifier
   to tell hers from his. The strap pressed on a metal pole is the main object that looks like a
   hand.
6. **Pipeline result (fig 9, sweep only):** with a 0.3%-of-full-scale threshold and 2 s sustain,
   it caught 88% of wrist grabs and none of the forearm or shoulder grabs, with about 4 unwanted
   PIN prompts per hour (2 walking, 6 commuting, 4.5 at a desk; `results/data/event_stream_results.json`).
   The main causes are the wrist on a table, the phone, the strap pressed on a metal pole and her
   hand on the watch. Adding the classifier as a gate cuts prompts to about 2.7 per hour but also
   drops wrist detection to 57%, so it is not recommended. (The fused watch below removes most of
   these prompts.)
7. **Accuracy is in line with Touché's own on-body result.** Random forest: 77% across four
   classes and 97% for "some hand is at the watch", measured on the events the sensor can see
   (wrist grabs, her hand, objects, no touch); grabs elsewhere are counted separately as missed. Touché measured 84% for on-body gestures with
   per-user training and 53% walk-up. The 99% in the proposal is for grounded lab setups.

## What changed between versions

| | v0.1 (guesses) | v0.2 (first sources) | v0.3 (all findings) |
|---|---|---|---|
| Circuit and sweep | 1 kΩ, 1 mH, 47 pF; 64 points | Arduino Touché; Touché's 200 points | same |
| Skin | Cole model, guessed | Palm stratum corneum (Martinsen) × guessed factor | Dry steel electrode, dry ↔ hydrated (Goyal) |
| Watch return path | 1.5–7 pF guessed | 1–3 pF (Maity) | 0.4–2 pF (Datta wrist factor + Maity) |
| Driven shield leaves | 10–30% guessed | 2–10% guessed | 20–50% (TI) |
| Bystander coupling | 0.3–3 pF guessed | 2–15 pF (geometry) | 21–40 pF (Nath FEM) |
| ADC noise | 0.05% relative | 0.05% of full scale | 0.1% of full scale (ESP32 measurement) |
| Hand contact area | 20–100 cm² guessed | 40–80 cm² guessed | 40–80 cm² (Agarwal & Sahu hand area) |
| Wrist grab, recommended design | ~16% | ~18% | ~16% |
| Far grabs (shoulder etc.) | ~0.4%, inside drift | ~0.06%, at noise floor | ~0.11%, at noise floor |
| Forearm grabs caught | ~89% | ~72% | ~43%, then 0% with the 3D coupling (12 Oct) |

The main conclusions held through all three versions. v0.3 is less optimistic about forearm
grabs and about the shield, mostly because of the noisier ADC and the weaker real-world shield;
the 3D field calculation then showed that forearm grabs are not visible at all.

## Checked against independent solvers

### Circuit: SPICE

`simulation/ltspice/spice_crosscheck.py` builds the same circuit element by element as a SPICE netlist and
solves it with ngspice, an industry-standard circuit simulator, on the same 200-point sweep.
SPICE has no constant-phase element, so each skin element is a fitted R-C ladder (Valsa et al.
2011), accurate to better than 0.004% over the sweep. Across 49 cases (3 designs × 14
scenarios, plus footwear and the USB-bench case) the two solvers agree to within 0.0001% of full
scale, about 1,000 times smaller than the ADC noise (fig 13). A deliberate 10% error in one
capacitor shows up as a 0.09% difference, so the check is sensitive enough to catch mistakes.
This confirms the solver and the wiring of the model; it does not check the parameter values,
which only Gate 1 measurements can do.

### 3D field: FastCap

`simulation/fem/fastcap_crosscheck.py` solves the hand-near-strap geometry again in FastCap (Nabors & White,
IEEE TCAD 1991), the multipole-accelerated capacitance solver from MIT used as a reference in
chip and package design. It has its own mesh and panel integrals. FastCap was first checked
against the exact capacitance of a sphere (0.16% error at 1,654 panels). On the finer mesh the
two solvers agree to within 1% at every distance (outer electrode: 1.42 vs 1.44 pF at 1 cm,
0.44 vs 0.44 pF at 2 cm, 0.049 vs 0.049 pF at 10 cm), and FastCap moves toward our result as its
mesh is refined (fig 14). Both solve the geometry in air; the strap plastic and the body's
tissue are not included in either.

### What the checks changed: forearm grabs are not visible

The 3D result (about 0.12–1.4 pF for a grip 1–5 cm from the strap) is well below the 0.5–3 pF
estimate the model used for a forearm grab. On 12 October 2026 the 3D curve replaced that
estimate in `simulation/sg_model.py` (`hand_near_strap_pF`), and the dataset, classifiers and daily-life
simulation were re-run. The forearm-grab median fell from ~0.26% to ~0.12% of full scale (the
noise floor), and forearm grabs caught fell from ~43% to 0%. The active sweep sees a grab only
when his hand is on or within about 1 cm of the strap. Wrist-grab results did not change.
Because forearm grabs are now invisible, the classifiers are trained only on grabs the sensor
can see (wrist), as the script already did for shoulder, waist and other far grabs.

## Digital-twin demo

`demo/sparshaguard_demo.html` runs the watch's decision logic on a simulated sensor, in real time,
for the hackathon demonstration. It is split the way the real device is:

- **Sensor twin** (`demo/sensor.js`): the circuit model (`explorer/model.js`, the JavaScript port
  of `simulation/sg_model.py`) plus sweat drift, strap jitter, foot movement and ADC noise, as in
  `simulation/event_stream.py`. It outputs only what an envelope detector gives: 200 amplitudes, 5 times a
  second. Each touch draws its details at random over the model's ranges (for example, his palm
  misses the outer electrode in 15% of wrist grabs).
- **Passive twin** (`PassiveTwin` in `demo/sensor.js`): the JavaScript port of `simulation/sg_passive.py`.
  Her body voltage at 500 Hz (walking charge and leak, charge sharing at contact, a person walking
  up, earthed metal, a phone, her arm movement, her own hand on the glass, skin-stretch noise,
  ADS1115 noise), a wrist accelerometer at 50 Hz, the transmit-check current and her skin
  conductance (EDA) at 5 Hz.
- **Firmware** (`demo/firmware.js`, the logic of the flagship's nRF5340 safety core): the detection pipeline of `simulation/event_stream.py` (0.3% threshold,
  2 s hold, frozen baseline, no classifier gate), the static contact-step detector of
  `simulation/sg_passive.py` (sharp, settled, standing out from the signal around it; classed as another
  person, earthed metal or a small object; her own hand on the glass is vetoed by a 100 kHz
  transmit check), the fused rule F2 (F plus a skin-response path for grabs that only hold her),
  a strap-removal check against the
  watch's own off-the-wrist signature, and the PIN state machine (15 s window, correct / wrong /
  duress PIN; her PIN to switch Guard Mode off or end an alert). It never sees which scenario is playing. "Show the science" can switch it back to
  the first design (sweep only) and change how charged people are.
- **Page**: a story bar on top (chapter caption and controls, or the touch tiles in *Try it
  yourself*), then one stage: where she is touched, her watch with a hold/countdown ring, **what
  the watch checks** (1 another person touched her, 2 a hand held on the watch, 3 she is pulled or
  her skin reacts with fear, each with its live trace, then the decision and why) and her
  contact's phone. *Guided demo* has eight chapters; "Play all" runs the whole story in 2 minutes.
  "Show the science" opens the sweep, the firmware log and the headline numbers.

The explorer (`explorer/sparshaguard_explorer.html`) is one guided page of five questions, each
with its control beside its chart: try a touch (the same three checks), where on her body a grab
is caught, how it ignores her own hand, what if she freezes, and how often it prompts by mistake.
The circuit view, static-channel physics, 3D field result, other sensors and references are
folded under "For engineers".

`node demo/check_demo.js` runs the same files headless, with no scripted outcomes, and feeds
every sensor frame to three firmwares side by side (bodies at ~10 V; 70 % of grabs pull her arm,
the rest only hold her):

| | First design (sweep only) | Fused F (14 Oct) | Fused F2 (now) |
|---|---|---|---|
| Wrist grabs caught | 92 % | 97 % | 97 % |
| Grabs elsewhere (forearm, upper arm, other arm, shoulder, waist, face/hair) | 0 % | 66–69 % | 88–91 % |
| Average over 7 places | 13 % | 71 % | 90 % |
| A grab that only holds her (shoulder, forearm, waist) | 0 % | 0 % | 65–67 % |
| Her own hand on the watch prompted | 100 % | 0 % | 0 % |
| Unwanted PIN prompts per hour (walking, bus, desk, incl. runs) | 5.1 | 0.22 | 0.22 |
| Struggle to get free, no touch felt | 0 % | 100 % | 100 % |
| Touch while she runs / running alone | 0 % / 0 % | 100 % / 0 % | 100 % / 0 % |
| Strap removals caught | 100 % | 100 % | 100 % |

Re-run on 6 Nov 2026 with the sourced shield value (C_GB 8.1 pF, see `docs/technical/consistency_pass_2026-11-06.md`).
With it, his hand on the strap changes the watch's pickup less at the moment of contact, so the
static step at a wrist grab is cleaner: wrist grabs rose from 88 % to 97 % in the twin, while the
Python study shows the smaller pickup needs more charge (90 % of shoulder grabs at 1.6 V instead
of 0.4 V). Both are model results for Gate 1 to check.

No false strap alarms: normal wearing never comes closer than 2.0% to the off-wrist signature
(the alarm needs 0.4%). This matches `simulation/event_stream.py` and `simulation/passive_stream.py` within the
run-to-run spread. Strap removal is a new event in `simulation/sg_model.py`
(`strap_off`: electrode and ground plane 1–5 cm off the skin, in air).

## Calibrating with Gate 1

The list of what to measure, in priority order, is at the end of `docs/sources/parameter_sources.md`.
Replace the [E] ranges in `simulation/sg_model.py`, rerun the scripts, and use real recordings for final
training and for any accuracy you report.

## Known limitations

- Lumped model. One coupling (his hand near the strap) comes from a 3D boundary-element
  calculation in `simulation/fem/`, confirmed with FastCap; the 3D solve is in air (no strap plastic or
  tissue), and where along the forearm he grips (1–5 cm from the strap) is an estimate. The other
  couplings are still geometry estimates.
- The passive static channel is simulated in time (`simulation/sg_passive.py`), but body voltages on Indian
  floors, her arm-movement statistics and how often a grab pulls her are estimates, not measured.
  With today's input and the ESP32 ADC it needs bodies at 10 V or more; the fused watch needs the
  bootstrapped input, the best measured shield layout (23 % of the coupling left, TI) and an ADS1115.
- Only the Guard Mode logic exists as code (`demo/firmware.js`, the safety core's logic). There is
  no hardware, power budget, embedded firmware, phone app, backend or SMS/112 integration yet.
- Event rates and durations in `simulation/event_stream.py` are guesses, not measured behaviour.
- Cause attribution in the prompt counts is approximate when long events overlap.
- The accelerometer is simulated from estimates (no published wrist data for grabs); no heart-rate
  or audio signals yet.
- Noise is Gaussian at the ADC; mains hum and radio bursts are not modelled explicitly.
