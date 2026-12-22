# 1b. P2 hybrid drivetrain: power, limits and engines

Floor it and both machines push until the system torque cap steps in; near the limiter and in reverse the e-machine backs off on its own. Here is why, plus the e-boost stages, the sound and the five engines behind K0.

### E-boost stages

The e-machine's power level is a part in the "E-Boost Stage" slot. All models ship with stage 0, except the two Perf. Plus models new in 1.2.0, which come with stage 3. The HUD names the stage ("HYBRID BOOST S2") and scales its e-machine ring to it.

| Stage | E-machine | Battery out / in | Cap bonus |
|---|---|---|---|
| 0 (stock) | 265 Nm / 83 kW | 95 / 55 kW | +0 Nm |
| 1 | 320 Nm / 110 kW | 125 / 65 kW | +100 Nm |
| 2 | 400 Nm / 150 kW | 170 / 80 kW | +220 Nm |
| 3 | 500 Nm / 200 kW | 225 / 95 kW | +370 Nm |

It is a mod feature, framed as hardware packages (uprated inverter, cooling, high-current cells); the discharge limit grows from about 7C at stage 0 to about 17C at stage 3. The cap bonus came out of test drives: without it the extra e-torque was trimmed away at full load, and above about 60 % pedal every stage felt the same. With it, I measured 946 Nm peak system torque at stage 3 versus about 680 Nm at stage 0.

### The system torque cap

Engine and e-machine push on one shaft, so the VCU limits their sum at the converter input: 680 Nm on the 30e, 40e and 35d, 820 Nm on the 40e Performance, 950 Nm on the 35d Performance, plus the stage bonus. With stage 3 that makes 1190 Nm on the 40e Perf. Plus and 1320 Nm on the 35d Perf. Plus. At the cap the electric share goes first. The engine holds a steady load point and the boost tapers off, so it feels like the boost running out, never like a hole.

Why? Purely for a realistic driving feel. Without a cap, engine and e-machine would simply add up: on the 35d the 637 Nm engine plateau plus 265 Nm of e-machine would put 902 Nm on the shaft at every full-throttle moment, and the car would pull like no production car of its class. With the cap the e-machine does what it does in a real plug-in hybrid: it fills in where the engine is weak, at low revs and while the turbo spools, instead of stacking on top at full load. The base value depends on the ECU: 680 Nm for the standard models, more for the Performance builds, which are meant to feel like tuned street cars.

It limits the system, not the engine: at low revs while the turbo spools, or at part load, the full e-boost is there. The 30e never reaches its cap. Known limit: on the 35d at low revs the cap is reached before full pedal ([chapter 2a](2a-Operating-strategy-two-mode-axes-engine-start-and-stop)).

<details><summary>Cap table and footnotes</summary>

| ECU | Stage 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 30e, 40e, 35d | 680 Nm | 780 | 900 | 1050 |
| 40e Performance | 820 Nm | 920 | 1040 | 1190 |
| 35d Performance | 950 Nm | 1050 | 1170 | 1320 |

Converter (up to 1.7 at stall) and gears multiply the cap on the way to the wheels. The selector's "Torque" figure is the cap or engine plus e-machine, whichever is lower.

</details>

### Three protection functions

- **Reverse limiter.** The e-machine gets the reverse ratio too; an AI test once wound the car past 110 km/h backwards. Drive torque now fades out between 30 and 36 km/h; recuperation is unaffected.
- **Rev guard.** The engine's limiter only cuts fuel, and with K0 closed the e-machine could push the engine past it. Now e-torque fades from 400 rpm below the limiter to zero 50 rpm below. Kickdown peaks in the tests: 6079 rpm on the 40e (limiter 6300), 4893 rpm on the 35d (5400). On the 40e the last ~200 rpm before a full-load upshift at 6100 rpm run with reduced boost.
- **Starter lock.** With the arcade gearbox, which the AI also uses, the game cranks any stopped engine the moment you touch a pedal, so a hybrid would restart at every red light. Now only the hybrid's start sequencer may crank (0 violations in 118 test starts), and the car reports READY instead of an engine-off warning. No EV creep with the arcade gearbox, though.

### The e-machine sound

In EV driving the whine rises with speed and load, drops a little in recuperation and goes silent at a standstill. A mute plug-in hybrid feels broken in a game, and the early pedestrian-warning beeper fell silent above about 30 km/h, which is not what you hear inside. So the device uses the game's own EV sound pipeline with the stock Vivace EV blend.

The P2 twist: the shaft also spins when the engine drives through a closed K0, so volume follows the e-machine's drive or recuperation torque, not speed: a quiet floor, full volume at 280 Nm (recuperation counts 85 %), fade-out below 60 rpm, no speed cut-off. Limits: no inverter or gear whine, no exterior warning sound, and the fixed 280 Nm reference makes stages 1-3 reach full volume early.

### The engine lines

![Dark comparison card. Upper table, petrol: 30e (2.0 four-cylinder, 188 kW / 255 PS / 362 Nm; system 271 kW / 368 PS / 627 Nm, below its 680 Nm cap), 40e (3.0 six-cylinder, 220 kW / 299 PS / 447 Nm; system 303 kW / 412 PS / 680 Nm), 40e Performance (uprated turbo, 415 kW / 565 PS / 704 Nm; system 498 kW / 678 PS / 820 Nm), 40e Performance Plus (same engine; system 613 kW / 834 PS / 1190 Nm). Diesel: 35d (230 kW / 313 PS / 637 Nm; system 313 kW / 426 PS / 680 Nm), 35d Performance (uprated turbo, 369 kW / 502 PS / 888 Nm; system 452 kW / 615 PS / 950 Nm), 35d Performance Plus (same engine; system 568 kW / 772 PS / 1320 Nm). The e-machine has 83 kW / 265 Nm (e-boost stage 0), on the Plus models 200 kW / 500 Nm (stage 3). Two horizontal bars per row show engine in orange and e-machine in blue; where the torque sum exceeds the cap, a red tick marks the cap and the trimmed electric part is hatched. Lower table with fifteen rows; five carry a NEW badge (40e Hauling, 40e Offroad, 40e Plus, 35d Offroad, 35d Plus). Drive: RWD on 30e, 40e, 35d and the two plain Performance models, AWD / 2WD on all others. Axle ratio 3.15 on the 30e and the Offroad models, 2.81 on the rest. Rear steering on the Rear Steer, Hauling, Offroad and Plus models. Offroad level on the Offroad models (with underbody guard) and the Plus models. 3.5 t tow hitch: ball on the 35d Performance xAllrad and the Plus models, ball + pintle hook on the Hauling models, which also have the air compressor. Tyres 245/40 R18, on the Offroad models 235/60 R17, on the Plus models 245/35 R19. Carbon-ceramic brakes on the Performance and Plus models except Offroad, otherwise steel. Weight 1765 to 1995 kg, value 63,500 to 107,610. 0-100 km/h with launch control: 30e 4.6 s, 40e 4.5 s, 40e Performance 4.2 s, 40e Performance xAllrad 3.1 s, 35d 4.5 s, 35d Performance 4.3 s, 35d Performance xAllrad 3.6 s; without launch control 40e Plus 3.0 s, 35d Plus 3.1 s; the other models are not measured. A footer panel lists what every model shares: the P2 module, 13.5 kWh battery with charge port, 50 l tank, limited-slip rear differential, DSC/DTC, adaptive dampers with rear self-leveling, hybrid cluster, centre screen and control panel.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-lineup.png)

*The fifteen ETK 854 ActiveHybrid models in two parts. Top: the seven power levels from the 30e to the two Performance Plus flagships, with engine, e-machine and system output; the bars show system power and the torque at the gearbox input against each system torque cap. Bottom: what each model carries, from drive and axle ratio to rear steering, offroad level, tow hitch, compressor, tyres and brakes, plus weight, value and 0-100 km/h.*

| Configuration | Engine and ECU | Engine output | Limiter | Cap |
|---|---|---|---|---|
| 30e | 2.0 l four-cylinder turbo, stock 250 ECU | 188 kW / 362 Nm | 7000 | 680 Nm |
| 40e | 3.0 l six-cylinder turbo, plug-in calibration | 220 kW / 447 Nm | 6300 | 680 Nm |
| 40e Performance (+ all versions built on it) | 3.0 l six-cylinder, ttSport turbo at 1.45 bar gauge (2.4 bar abs.) | 415 kW / 704 Nm | 7000 | 820 Nm |
| 35d | 3.0 l six-cylinder twin-turbo diesel | 230 kW / 637 Nm | 5400 | 680 Nm |
| 35d Performance (+ all versions built on it) | 3.0 l six-cylinder diesel, Stage 3 turbo at 3.4 bar abs. | 369 kW / 888 Nm | 5400 | 950 Nm |

The Rear Steer, Hauling, Offroad and Plus models use the Performance engines unchanged. Only the Plus models have a higher cap (1190 / 1320 Nm), because of their e-boost stage.

All are base-game engines; the six-cylinders get the mod's ECU parts in the stock slots. BeamNG builds turbo torque as a naturally aspirated table times boost, so every calibration works through the turbo model (wastegate, exhaust energy, efficiency, spool rate).

- **30e:** keeps the stock ECU, a base-game part the mod may not override, so its shift-logic calibration lives in the powertrain part. Full-load upshift at 6400 rpm instead of an inherited 6800 that sat inside the rev guard.
- **40e:** turned down like the six-cylinder in production plug-in hybrids (target 210 kW / 450 Nm), because the e-machine supplies the rest. Boost builds faster than stock, and fuel burns at a believable rate (peak efficiency 0.38 instead of the base game's 0.51).
- **40e Performance:** a typical upgraded-turbo street build with a late plateau from 2500 to 5000 rpm; below about 2000 rpm the e-machine fills the gap.
- **35d:** BeamNG simulates one turbo per engine, so the two-stage character is shaped into one: early boost, low inertia, fast build-up and an efficiency dip at 3500 rpm where the stages would hand over, solved backwards with an offline replica of the game's turbo code. 90 % boost at 1500 rpm takes 0.33 s (stock diesel ECU: 0.83 s).
- **35d Performance:** 35 psi of boost (3.4 bar absolute) keeps every efficiency value plausible; 30 psi would need more than 100 %. The bigger turbo is a touch lazier, not a turbo hole: 0.43 s instead of 0.36 s to stock boost.

### Using and tuning it

- **Vehicle Config > Engine > ECU** holds the four mod ECUs, for example "ECU B58 with Upgrade Turbo (565 PS)". Do not pair "ECU N57 with Upgrade Turbos (502 PS)" with the stock Heavy Duty Long Block, which adds 5 % on top.
- **E-Boost Stage:** Stage 0-3, or "E-Boost: Tuning Slider (Freely Adjustable)" plus Tuning > Hybrid System > E-Machine > "E-Boost Stage (Tuning Slider Part Only)". The stage is read when the car loads, so applying the tuning reloads it.

### What changed during development

- **Cap:** first a flat 680 Nm for every model; then per-ECU bases plus stage bonus and re-rated clutches; in September it moved ahead of the jerk limiter; after my third round of test drives the top of the ECO PRO hybrid band became the cap.
- **Rev guard:** added after an over-rev under e-boost. Full-load upshifts moved to 6100 rpm (40e) and 6700 rpm (40e Performance).
- **Sound:** the e-machine sound replaced the beeper in August; an automated test checks that it is audible above 35 km/h ([chapter 12b](12b-Under-the-hood-data-interface-robustness-and-testing) tells how a silent e-machine once slipped through).
- **Test drives, round 3:** the bigger turbos and the Performance cooling package became standard on the Performance models, and their full-load efficiency rose to 0.30. With the old values an offline replica of the game's thermal model boiled the coolant after 5 to 36 s of full throttle ([chapter 10b](10b-Cooling-Performance-models-and-the-Performance-cooling-package)); the long full-throttle test in game is still open.
- **1.2.0:** the first models that ship with a higher e-boost stage. Until then stages 1-3 were only parts to choose yourself.

![HUD showing HYBRID BOOST with both power rings full](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-hybrid-boost.jpg)

*Hybrid boost: engine and e-machine pulling together*

---

[← 1a. P2 hybrid drivetrain: layout and hardware](1a-P2-hybrid-drivetrain-layout-and-hardware) · [1c. P2 hybrid drivetrain: power curves, before and after →](1c-P2-hybrid-drivetrain-power-curves-before-and-after)
