# 1b. P2 hybrid drivetrain: power, limits and engines

Floor it and both machines push until the system torque cap steps in; near the limiter and in reverse the e-machine backs off on its own. Here is why, plus the e-boost stages, the sound and the five engines behind K0.

### E-boost stages

The e-machine's power level is a part in the "E-Boost Stage" slot. All configurations ship with stage 0; the HUD names the stage ("HYBRID BOOST S2") and scales its e-machine ring to it.

| Stage | E-machine | Battery out / in | Cap bonus |
|---|---|---|---|
| 0 (stock) | 265 Nm / 83 kW | 95 / 55 kW | +0 Nm |
| 1 | 320 Nm / 110 kW | 125 / 65 kW | +100 Nm |
| 2 | 400 Nm / 150 kW | 170 / 80 kW | +220 Nm |
| 3 | 500 Nm / 200 kW | 225 / 95 kW | +370 Nm |

It is a mod feature, framed as hardware packages (uprated inverter, cooling, high-current cells); the discharge limit grows from about 7C at stage 0 to about 17C at stage 3. The cap bonus came out of test drives: without it the extra e-torque was trimmed away at full load, and above about 60 % pedal every stage felt the same. With it, QA measured 946 Nm peak system torque at stage 3 versus about 680 Nm at stage 0.

### The system torque cap

Engine and e-machine push on one shaft, so the VCU limits their sum at the converter input: 680 Nm on the 30e, 40e and 35d, 820 Nm on the 40e Performance, 950 Nm on the 35d Performance, plus the stage bonus. At the cap the electric share goes first. The engine holds a steady load point and the boost tapers off, so it feels like the boost running out, never like a hole.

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
- **Rev guard.** The engine's limiter only cuts fuel, and with K0 closed the e-machine could push the engine past it. Now e-torque fades from 400 rpm below the limiter to zero 50 rpm below. QA kickdown peaks: 6079 rpm on the B58 (limiter 6300), 4893 rpm on the N57 (5400). On the 40e the last ~200 rpm before a full-load upshift at 6100 rpm run with reduced boost.
- **Starter lock.** With the arcade gearbox, which the AI also uses, the game cranks any stopped engine the moment you touch a pedal, so a hybrid would restart at every red light. Now only the hybrid's start sequencer may crank (0 violations in 118 QA starts), and the car reports READY instead of an engine-off warning. No EV creep with the arcade gearbox, though.

### The e-machine sound

In EV driving the whine rises with speed and load, drops a little in recuperation and goes silent at a standstill. A mute plug-in hybrid feels broken in a game, and the early pedestrian-warning beeper fell silent above about 30 km/h, which is not what you hear inside. So the device uses the game's own EV sound pipeline with the stock Vivace EV blend.

The P2 twist: the shaft also spins when the engine drives through a closed K0, so volume follows the e-machine's drive or recuperation torque, not speed: a quiet floor, full volume at 280 Nm (recuperation counts 85 %), fade-out below 60 rpm, no speed cut-off. Limits: no inverter or gear whine, no exterior warning sound, and the fixed 280 Nm reference makes stages 1-3 reach full volume early.

### The engine lines

![Dark comparison card with seven rows in three groups: petrol four-cylinder (30e), petrol six-cylinder B58 (40e, 40e Performance, 40e Performance xAllrad) and diesel six-cylinder N57 (35d, 35d Performance, 35d Performance xAllrad). Each row lists the engine, the engine peak (30e 188 kW / 255 PS / 362 Nm, 40e 220 kW / 299 PS / 447 Nm, 40e Performance 415 kW / 565 PS / 704 Nm, 35d 230 kW / 313 PS / 637 Nm, 35d Performance 369 kW / 502 PS / 888 Nm; the xAllrad models as their RWD versions), and two horizontal bars on a shared grid. The top bar shows system power as engine peak in orange plus the 83 kW e-machine in blue (271 to 498 kW). The bottom bar shows torque at the gearbox input as engine torque in orange plus the 265 Nm e-machine in blue. Where that sum is above the system torque cap (680, 820 or 950 Nm), a red tick marks the cap and the trimmed electric part is hatched. Only the 30e stays below its cap (627 of 680 Nm). Further columns: drive (RWD, or AWD / 2WD on the xAllrad models), axle ratio (3.15 on the 30e, 2.81 on all others), weight (30e 1765 kg, 40e and 40e Performance 1805 kg, 40e Performance xAllrad 1850 kg, 35d and 35d Performance 1835 kg, 35d Performance xAllrad 1930 kg), value (63,500 to 89,400) and special equipment such as carbon-ceramic brakes, the Performance Cooling Package and the Heavy Duty Tow Hitch rated for 3.5 t. Each row also gives 0-100 km/h with launch control in SPORT + DTC: 30e 4.6 s, 40e 4.5 s, 40e Performance 4.2 s, 40e Performance xAllrad 3.1 s, 35d 4.5 s, 35d Performance 4.3 s, 35d Performance xAllrad 3.6 s. A footer panel lists what every configuration shares: the P2 module, 13.5 kWh battery, 50 l tank, limited-slip rear differential, DSC/DTC, adaptive dampers with rear self-leveling, and 245/40 R18 tyres.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-lineup.png)

*The seven ETK 854 ActiveHybrid configurations side by side, from the 30e entry model to the 35d Performance xAllrad: engine, engine peak and system output, drive, axle, weight, value, special equipment and 0-100 km/h with launch control. The bars show system power and the torque at the gearbox input against each model's system torque cap. Engine figures and 0-100 times are measured in game.*

| Configuration | Engine and ECU | Engine output | Limiter | Cap |
|---|---|---|---|---|
| 30e | 2.0 l four-cylinder turbo, stock 250 ECU | 188 kW / 362 Nm | 7000 | 680 Nm |
| 40e | B58 3.0 l turbo, plug-in calibration | 220 kW / 447 Nm | 6300 | 680 Nm |
| 40e Performance (+ xAllrad) | B58S, ttSport turbo at 1.45 bar gauge (2.4 bar abs.) | 415 kW / 704 Nm | 7000 | 820 Nm |
| 35d | N57D30TOP twin-turbo diesel | 230 kW / 637 Nm | 5400 | 680 Nm |
| 35d Performance (+ xAllrad) | N57S, Stage 3 turbo at 3.4 bar abs. | 369 kW / 888 Nm | 5400 | 950 Nm |

All are base-game engines; the six-cylinders get the mod's ECU parts in the stock slots. BeamNG builds turbo torque as a naturally aspirated table times boost, so every calibration works through the turbo model (wastegate, exhaust energy, efficiency, spool rate).

- **30e:** keeps the stock ECU, a base-game part the mod may not override, so its 8HP-logic calibration lives in the powertrain part. Full-load upshift at 6400 rpm instead of an inherited 6800 that sat inside the rev guard.
- **40e:** turned down like the six-cylinder in production plug-in hybrids (target 210 kW / 450 Nm), because the e-machine supplies the rest. Boost builds faster than stock, and fuel burns at a believable rate (peak efficiency 0.38 instead of the base game's 0.51).
- **40e Performance:** a typical upgraded-turbo street build with a late plateau from 2500 to 5000 rpm; below about 2000 rpm the e-machine fills the gap.
- **35d:** BeamNG simulates one turbo per engine, so the two-stage character is shaped into one: early boost, low inertia, fast build-up and an efficiency dip at 3500 rpm where the stages would hand over, solved backwards with an offline replica of the game's turbo code. 90 % boost at 1500 rpm takes 0.33 s (stock diesel ECU: 0.83 s).
- **35d Performance:** 35 psi of boost (3.4 bar absolute) keeps every efficiency value plausible; 30 psi would need more than 100 %. The bigger turbo is a touch lazier, not a turbo hole: 0.43 s instead of 0.36 s to stock boost.

### Using and tuning it

- **Vehicle Config > Engine > ECU** holds the four mod ECUs, for example "ECU B58 with Upgrade Turbo (565 PS)". Do not pair "ECU N57 with Upgrade Turbos (502 PS)" with the stock Heavy Duty Long Block, which adds 5 % on top.
- **E-Boost Stage:** Stage 0-3, or "E-Boost: Tuning Slider (Freely Adjustable)" plus Tuning > Hybrid System > E-Machine > "E-Boost Stage (Tuning Slider Part Only)". The stage is read when the car loads, so applying the tuning reloads it.

### What changed during development

- **Cap:** first a flat 680 Nm for every model; then per-ECU bases plus stage bonus and re-rated clutches; in September it moved ahead of the jerk limiter; in round 3 the top of the ECO PRO hybrid band became the cap.
- **Rev guard:** added after an over-rev under e-boost. Full-load upshifts moved to 6100 rpm (40e) and 6700 rpm (40e Performance).
- **Sound:** the e-machine sound replaced the beeper in August; QA test T15 checks that it is audible above 35 km/h ([chapter 12b](12b-Under-the-hood-data-interface-robustness-and-testing) tells how a silent e-machine once slipped through).
- **Round 3:** the bigger turbos and the Performance cooling package became standard on the Performance models, and their full-load efficiency rose to 0.30. With the old values an offline replica of the game's thermal model boiled the coolant after 5 to 36 s of full throttle ([chapter 10b](10b-Cooling-Performance-models-and-the-Performance-cooling-package)); the long full-throttle test in game is still open.

![HUD showing HYBRID BOOST with both power rings full](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-hybrid-boost.jpg)

*Hybrid boost: engine and e-machine pulling together*

---

[← 1a. P2 hybrid drivetrain: layout and hardware](1a-P2-hybrid-drivetrain-layout-and-hardware) · [1c. P2 hybrid drivetrain: power curves, before and after →](1c-P2-hybrid-drivetrain-power-curves-before-and-after)
