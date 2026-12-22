# 2a. Operating strategy: two mode axes, engine start and stop

Production plug-in hybrids give you two separate selectors, and so does this car. The **Driving Experience** (COMFORT / ECO PRO / SPORT) decides how the car responds. The **EV mode** (AUTO EV / MAX EV / BATTERY CONTROL) decides how it manages energy. Every combination is allowed. After a spawn you start in COMFORT + AUTO EV with recuperation at MED (Tuning > Hybrid System > Start-Up Modes changes that), and a reset keeps whatever you selected last. The default start is electric in town, the engine joins when you clearly ask for more and goes off again as soon as it is not needed.

![Dark technical matrix. Three columns: AUTO EV (Alt+5, electric first), MAX EV (Alt+4, purely electric) and BATTERY CONTROL (Alt+B, charge to a target SOC of 10-100 %, default 90 %, then hold). Three rows: COMFORT (Alt+1), ECO PRO (Alt+2) and SPORT (Alt+3). Each row header lists the settings that stay the same in every EV mode: dampers 90 / 100 / 140 %, stability DSC / DSC / DTC, shift program COMFORT / ECO / SPORT, recuperation x1.00 / x0.90 / LOW x1.20, rear LSD open / open / SPORT lock. Each cell lists pedal map, engine start and stop rules, sailing and charging. COMFORT + AUTO EV (presets AUTO and HYBRID): EV zone 0-45 %, engine from 70 % pedal, fastest start from 85 %, above 110 km/h or on sustained demand, off about 0.3 s after a calm lift. ECO PRO + AUTO EV: EV zone 0-80 %, full-EV plateau 80-85 % (HUD label EV FULL), band up to the torque cap, engine after about 2-4 s at 85-90 %, at once from 90 %, kickdown at 95 % held 0.12 s, above 120 km/h, never idles decoupled. MAX EV cells (preset EV): pedal over the e-machine alone (83 kW at stage 0, 200 kW on the Plus models), engine never starts, below 8 % SOC the engine starts and the mode switches to AUTO EV. BATTERY CONTROL cells (preset HOLD): engine forced on below target minus 3 pp, also at a standstill; charging while driving up to 25 kW (about 10 kW at 85 km/h), quiet in P at about 2200 rpm, fastest in N at about 45-48 kW; no sailing below the target. In the SPORT row the AUTO EV and MAX EV cells are merged (preset SPORT): engine always on, e-machine as boost, 6th is the top gear, launch control. SPORT + BATTERY CONTROL keeps charging active. A bottom strip shows which rule wins when rules collide: SOC below 8 %, then BATTERY CONTROL, then the SPORT / HYBRID pin, then MAX EV, then standstill / creep, then the AUTO EV rules. A side panel lists the five presets with their pairs, the keyboard keys (Alt+F, Alt+E, Alt+M, Alt+PgUp/PgDn, Alt+R, Alt+G, Alt+K, and Alt+I for hill descent control on the models with the offroad level) and notes: modes, recuperation level and target SOC survive a reset and start-up modes are in the tuning menu, SPORT selects recuperation LOW or OFF with DSC OFF, the Actions app, DSC OFF, sailing and the 35d torque cap.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-mode-matrix.png)

*Two independent selectors, nine combinations: what the ETK 854 ActiveHybrid does for each pairing of Driving Experience (COMFORT / ECO PRO / SPORT) and EV mode (AUTO EV / MAX EV / BATTERY CONTROL). Row headers show the whole-car settings (dampers, DSC/DTC, shift program, recuperation, rear LSD). Each cell gives the pedal curve, engine start/stop rules, sailing and charging. A strip shows which rule wins when rules collide, and a side panel lists the five presets and the keys. Your selection stays after a vehicle reset; the modes the car starts in are set in the tuning menu.*

### The idea

A single EV / HYBRID / SPORT selector, as most game hybrids have, cannot express "ECO PRO response, but save the battery for the city" or "COMFORT, but purely electric". The real car keeps the two apart, so the mod does too. The old one-axis set survives as five presets: AUTO (COMFORT + AUTO EV), HYBRID (the same with the engine pinned on), EV (COMFORT + MAX EV), HOLD (COMFORT + BATTERY CONTROL) and SPORT (SPORT + AUTO EV).

Two axes need a clear precedence, highest first:

1. Battery below 8 %: engine on in every mode.
2. BATTERY CONTROL below its target: the engine charges, even at a standstill.
3. SPORT or the HYBRID preset: engine stays on.
4. MAX EV: engine off.
5. Standstill or creeping: engine off.
6. Otherwise the AUTO EV rules decide.

### One switch, three characters

The Driving Experience is a whole-car switch, not just a throttle map:

| | COMFORT | ECO PRO | SPORT |
|---|---|---|---|
| Pedal in AUTO EV | 45 % EV zone, then linear | 80 % EV zone + full-EV plateau | sharp (more torque early), engine always on |
| Kick point / immediate engine start | 70 / 85 % | 90 / 95 % (held 0.12 s) | engine runs anyway |
| Electric up to | 110 km/h | 120 km/h | - |
| Run-on when sporty | up to 20 s, decoupled | never | engine stays on |
| Sailing / stability | yes / DSC | yes / DSC | no / DTC |
| Recuperation | your level | your level | LOW by itself, OFF with DSC OFF ([chapter 4a](4a-Sailing-and-recuperation-sailing-and-the-four-levels)) |
| Dampers / shift program | 90 % / COMFORT | 100 % / ECO | 140 % / SPORT |

The gearbox kickdown itself needs 95 % pedal in every mode. Torque also builds up at different rates, softest in ECO PRO and near-instant in SPORT ([chapter 3b](3b-Engine-start-without-a-jolt-torque-coordinator-fill-loop-and-switching-off)), and a DSC OFF selected by hand survives every mode change ([chapter 7a](7a-Driving-dynamics-DSC-DTC-with-both-power-sources)).

### The pedal: an electric zone you can feel

**COMFORT.** The first 45 % of pedal travel asks only for the e-machine, from zero to its full 265 Nm (stage 0); above that the request rises linearly to the combined maximum of both machines (see the known limit below). Full throttle and kickdown are unchanged. In v0.9.0 the e-machine was saturated at 30 % pedal on the 35d but at 38 % on the 40e: the electric part of the pedal depended on the engine, and my first verdict after a test drive was "the engine switches on too sensitively". Now every engine gets the same electric pedal range, and an engine start is a deliberate gesture. The price is less torque at light pedal: on the 35d, 25 / 45 / 60 % pedal asks for 156 / 265 / 437 Nm instead of 224 / 403 / 537 Nm.

![Line chart. X axis: accelerator pedal from 0 to 100 percent. Y axis: requested drive torque at the gearbox input, 0 to 950 Nm, for the 35d at 2000 rpm, E-Boost stage 0. Three curves. COMFORT (white) rises to 265 Nm at 45 percent pedal, which is the end of its EV zone, then climbs in a straight line to 896 Nm. It reaches the 680 Nm system torque cap at about 81 percent, and its engine-start markers sit at 70 percent (kick) and 85 percent (urgent). ECO PRO v3 (green) rises slowly to 265 Nm at 80 percent and stays flat to 85 percent (the full-EV plateau, HUD label EV FULL). It then climbs to exactly 680 Nm at 100 percent, with markers at 90 percent (engine starts at once) and 95 percent (kickdown, held 0.12 s). SPORT (orange) rises steeply from zero as pedal to the power 0.70 and reaches the cap at about 67 percent. Above the cap, the COMFORT and SPORT requests are drawn dashed over a red hatched area, because that torque is not delivered. Dashed horizontal lines mark the e-machine full torque of 265 Nm, the 680 Nm torque cap and the 896 Nm ceiling. At 30 percent pedal the requests are 184 Nm (COMFORT), 82 Nm (ECO PRO) and 386 Nm (SPORT). The background shows the ECO PRO zones. Below the chart, three colour bars show the pedal zones of each mode: COMFORT EV 0-45, hybrid 45-70, kick 70-85, urgent 85-100. ECO PRO EV 0-80, EV FULL 80-85, hybrid band 85-90 (engine after 2-4 s), engine at once 90-95, kickdown 95-100. SPORT has the engine always running and no EV zone.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-pedal-maps.png)

*How each pedal position turns into a torque request in COMFORT, ECO PRO and SPORT (35d at 2000 rpm). It shows the EV zones, the ECO PRO full-EV plateau, the engine-start points, and the pedal position where the system torque cap stops adding torque (about 81 % in COMFORT, 67 % in SPORT).*

**ECO PRO (map v3).** Here 80 % of the pedal is electric. From 80 to 85 % comes a flat full-EV plateau (HUD label "EV FULL"): full electric power that can never start the engine. In the hybrid band up to 90 % the engine joins only after a few seconds of sustained demand; from 90 % it starts at once, and 95 % held for 0.12 s gives the kickdown. The band ends exactly at the system torque cap, so no travel is wasted.

The map came out of a gamepad session. In my second round of test drives the EV zone was only 55 % of the trigger, and a 0.08 s stab to full started the engine and fired a down/up kickdown pair. ECO PRO should mean "electric unless I clearly ask". Measured in game (40e / 35d): 82 % held for 5 s never called the engine; 88 % brought it in after 2.80 / 2.65 s, 92 % after 0.11 s, full pedal after 0.13 s; the stab did nothing. The trade-off is a deeper cruise pedal, about 40 % at 100 km/h instead of 26 %. The HUD pedal ruler shows the zones ([chapter 11a](11a-Cockpit-HUD-and-Actions-app)).

![HUD pedal ruler in ECO PRO with EV, EV FULL and HYBRID zones](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-eco-ruler.jpg)

*ECO PRO pedal ruler: EV zone, full-EV plateau (EV FULL) and the hybrid band before the engine joins*

**Known limit:** COMFORT and SPORT map the pedal onto the uncapped sum of both machines, but the system torque cap clips the total. On the 35d at low revs, travel above roughly 80 % (COMFORT) or 67 % (SPORT) adds no more torque.

### When the engine starts

In AUTO EV the engine joins at the kick point, on kickdown, above the EV top speed (held until 5 km/h below) or when you keep asking for more than the e-machine can give. That last rule is a **load integral**: a short overshoot is carried electrically, sustained demand brings the engine. In v0.9.0, holding 45 % pedal for three seconds ran the diesel for 5.3 s. Measured now in COMFORT: asking for 1.3 times what the e-machine can give requests the engine after 1.39 s (40e) / 1.31 s (35d), by then via the starter path, as the e-machine is saturated; twice that requests it at once for a smooth K0 start.

<details><summary>Start rules in detail</summary>

- **Load integral:** r = request / e-machine capability. Above r = 1.05 (ECO PRO 1.10) the integral grows by (r - 1) per second, otherwise it leaks away; the engine starts once the integral reaches 0.45 s (ECO PRO 0.75 s), about 1.5 s at r = 1.3, in COMFORT sooner with a high sportiness index.
- **K0 lead:** a start due within 0.75 s is pulled forward while a jolt-free K0 start is still possible; a saturated e-machine has no torque left to crank the engine.
- **Kick:** COMFORT's 70 % drops to 45.5 % with a high index. Kickdown uses the fastest start profile.
- **Pedal rate:** off, or every quick keyboard or trigger press would start the engine.

</details>

### When it stops

After calm driving, lift off or brake below 90 km/h (ECO PRO 100 km/h) and the engine is off about a third of a second later, with no dragging and no idling (measured 0.34 s). Above that speed it stays coupled for about 2 s (ECO PRO 1.5 s), because a restart costs more there. At a standstill, while creeping, in MAX EV and when sailing it goes off at once.

### Sportiness index and decoupled run-on

The car notices brisk driving (lots of pedal, fast pedal movements, more than 3 m/s² of cornering) and builds an index from 0 to 1. It rises within 1-2 s and fades over about 15 s after a single kickdown, up to 90 s after a long sporty section; it is frozen while you brake into or turn through a corner. It answers one of my first complaints: in COMFORT the engine switched off the moment you lifted, even in the middle of brisk driving. Braking alone does not count, or every stop would look sporty.

In COMFORT a high index lowers the kick point, quickens the start and blocks sailing; it never starts the engine by itself. After a really sporty section the engine stays coupled for 1.2 s when you lift, then the K0 opens and the engine idles on its own for up to 20 s (HUD chip "ICE IDLE", ICE = combustion engine). The next corner exit gets power in about 0.36 s, without dragging the engine in fuel cut on top of your recuperation level and without a restart. Measured: K0 open after 1.54 s, engine off after about 11 s.

**ECO PRO never idles decoupled.** Its coupled hold below 100 km/h is capped at 0.8 s; the engine was off 1.14 s after a lift even after flat-out driving. The index no longer moves any ECO PRO start threshold.

### Using and tuning it

`Alt+1` / `Alt+2` / `Alt+3` select COMFORT / ECO PRO / SPORT, `Alt+5` / `Alt+4` / `Alt+B` select AUTO EV / MAX EV / BATTERY CONTROL, `Alt+F` and `Alt+E` cycle the two axes and `Alt+M` cycles the presets. The Actions app has DRIVE and EV rows (all keys: [chapter 11b](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls)). Tuning > Hybrid System > Hybrid Strategy: "EV Pedal Zone COMFORT" (30-65 %, default 45 %) and "EV Pedal Zone ECO PRO" (40-85 %, default 80 %). Larger means electric for longer but less torque per unit of pedal; in ECO PRO the plateau and kick point follow. If you saved ECO PRO's zone in v0.9.1, set it back to 80 %.

### What changed during development

- **v0.9.1:** COMFORT EV zone, load integral, braking no longer sporty, and no more 85 % e-machine cap in ECO PRO, which had made it start the engine *earlier* than COMFORT.
- **Test drives, round 2:** a single COMFORT kickdown had kept the engine coupled for about 12 s; the long run-on now needs a real sporty section.
- **Test drives, round 3:** ECO PRO map v3, no decoupled idle in ECO PRO (a gamepad session had idled on 9 of 12 lifts).
- **1.2.0:** a reset used to throw you back to COMFORT, AUTO EV and MED. Now it keeps your modes, and you can choose the modes the car starts in ([chapter 12a](12a-Under-the-hood-tuning-reference)).

![HUD showing ELECTRIC phase with K0 open and the engine off](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-electric.jpg)

*Electric driving: K0 open, engine off (40e Performance xAllrad)*

---

[← 1c. P2 hybrid drivetrain: power curves, before and after](1c-P2-hybrid-drivetrain-power-curves-before-and-after) · [2b. Operating strategy: EV modes, torque split, creep and consumption →](2b-Operating-strategy-EV-modes-torque-split-creep-and-consumption)
