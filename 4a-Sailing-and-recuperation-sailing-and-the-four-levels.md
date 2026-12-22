# 4a. Sailing and recuperation: sailing and the four levels

In a conventional car, lifting off gets you whatever the gearbox gives: engine braking that changes with every gear. Here you choose. `Alt+R` cycles through four positions, each a promise about what happens when your foot leaves the pedal: **OFF** lets the car sail with the engine switched off, **LOW** feels like engine braking in a high gear, **MED** (the default) like the B position on a production hybrid's selector, and **HIGH** is one-pedal driving down to a standstill. Part b covers HIGH, the brake pedal and towing.

![Two-panel dark technical diagram. The left panel has four cards for the recuperation levels: OFF 0 m/s² (sailing allowed, K0 open, engine off), LOW 0.5 m/s² (like engine braking in a high gear), MED 1.2 m/s² (like a hybrid's B position, the start-up level) and HIGH 2.2 m/s² (one-pedal driving with a friction top-up and a hold below 1.5 km/h). Each card shows a measured value (0.21 / 0.70 / 1.39 / 2.30 m/s² including drag). A note says that the selected level survives a vehicle reset and that SPORT selects LOW, with DSC OFF the level OFF. A line chart of deceleration against gear 1st to 8th shows the green level targets as flat lines, while a red dashed line for a fixed 100 Nm motor torque falls from 2.12 m/s² in 1st to 0.30 m/s² in 8th. Below it, a table lists the e-machine torque the VCU commands per gear for each level, and values above the 300 Nm limit are highlighted. The right panel is a signal-flow diagram. The brake pedal demand and a chart of the e-machine share (100 % up to 35 % pedal, tapering to 0 at 80 %) feed into the deceleration target, then torque for this gear, then limits, then the e-machine. The measured torque that really reaches the wheels is subtracted from the pedal demand, and the friction brakes add the rest. A dashed trailer box shows that with a trailer coupled the e-machine share is 0 %, so the friction brakes follow the pedal 1:1 to both the car's and the trailer's brakes, measured at 0.63 bar dolly service brake. In SPORT DRIFT (SPORT, DSC OFF, rear drive) the brake pedal uses friction only.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-recuperation.png)

*Recuperation in the ETK 854 ActiveHybrid: each Alt+R level is a lift-off deceleration (0 / 0.5 / 1.2 / 2.2 m/s²) that feels the same in every gear. The selected level stays after a vehicle reset; SPORT selects LOW by itself, and OFF with DSC OFF. On the brake pedal the e-machine brakes first and the friction brakes add the rest. With a trailer coupled, the friction brakes follow the pedal 1:1.*

### Sailing

Set recuperation to OFF, drive in COMFORT or ECO PRO and take both feet off the pedals anywhere between 25 and 160 km/h. Just over half a second later the K0 clutch is open, the engine is off and the car simply rolls: no engine braking, no recuperation. HUD and cluster show SAILING in light blue. Touch the throttle and the e-machine pulls instantly; touch the brake and recuperation blends in while the engine stays off (in BATTERY CONTROL every end of the sail restarts the engine).

**The idea.** On a gentle downhill or a long run-out to a junction, the most efficient thing a car can do is nothing. Engine braking turns kinetic energy into heat, and even recuperation loses a fair share on the round trip through the battery. Production plug-in hybrids sail for that reason, and the P2 layout makes it easy: K0 separates the engine while the gearbox stays in gear, so the e-machine stays connected to the wheels.

The design decisions behind it:

- **Sailing is the OFF position.** Any other level takes priority. Otherwise a driver who picks one-pedal driving would still glide along at 0 Nm, one reason the very first selector "felt like it did nothing". The car spawns in MED, so sailing is opt-in.
- **It is a comfort and efficiency function.** Never in SPORT, never straight after sporty driving (sportiness index above 0.40: an engine that first has to restart would cost you the next corner exit), not in BATTERY CONTROL while it is still charging, and not below 10 % charge.
- **Sailing never touches a clutch.** It only asks for "engine off" or "engine on". The start sequencer owns K0, starter and ignition, so every restart is rev-matched ([chapter 3a](3a-Engine-start-without-a-jolt-the-start-sequence)).
- **A moderate throttle press ends the sail on electric power (AUTO EV).** The engine returns only when the start strategy wants it: at the kick point (70 % pedal in COMFORT, 90 % in ECO PRO), above the EV speed limit (110 / 120 km/h), on sustained demand, or as an immediate start from 85 % (COMFORT) or 95 % held for 0.12 s (ECO PRO). In BATTERY CONTROL every end of the sail restarts the engine; in MAX EV it never restarts.

<details><summary>How sailing works, step by step</summary>

- **Entry:** all conditions hold for 0.35 s, at least 1.5 s after the previous sail: recuperation OFF, no SPORT, sportiness index at most 0.40, forward gear, throttle at most 2 %, brake at most 0.5 %, 25-160 km/h, battery at least 10 % (in BATTERY CONTROL: at or above the target).
- **Release:** drive and recuperation torque drop to 0 Nm at once; the sequencer takes the engine torque out in 0.25 s, opens K0 and switches the ignition off only once K0 is open. A 1.2 s watchdog forces the sail if the release lags.
- **Sail:** e-machine at exactly 0 Nm, gearbox engaged. The shift logic preselects the highest gear in which the engine could rejoin at usable revs.
- **Exit:** throttle or brake end the sail in the same frame (pedal-to-torque target: under 100 ms). Leaving the speed window (below 22 or above 163 km/h) only counts after 2 s in the sail.

Measured on the 40e: sail established 0.61 s after lifting off at 83 km/h; rolling from 83 to 78 km/h took 4.8 s (about 0.28 m/s² of drag) while the gearbox preselected 7th. A kickdown out of the sail dropped straight to 3rd, the engine fired after 138 ms (35d: 181 ms) and K0 was locked after 0.97 s (1.03 s).

</details>

**Using and tuning it.** Press `Alt+R` until the message reads "ETK 854 recuperation: OFF (sailing allowed)", or click RECUP / OFF in the Actions app. Tuning > Hybrid System > E-Machine > "Sailing (0 = Off, 1 = On)" disables it. A reset keeps the selected level; the start-up level is a tuning variable (Start-Up Modes). Sailing ignores a coupled trailer, and an active cruise control ends or blocks it above the set speed (part b). "Free" rolling still carries roughly 0.2-0.3 m/s² of drag.

**What changed during development.** The first version did its own "drag start": it closed K0 against the stopped engine with a flat 70 Nm of e-machine torque and fired the starter after 0.45 s. That was the jolt you felt when the engine rejoined. Since the sequencer rework, sailing only sends requests. After my first test drives I removed a shortcut that restarted the engine out of a sail above 92 % of the e-machine's capability, which made it pop on far too eagerly. The last fix for v1.0.0 raised the battery floor from 6 to 10 %: the old value sat below the 8 % forced engine start, so a coast with recuperation OFF could switch off the very engine the battery protection had just started.

### Four levels, four decelerations

Each position is a target deceleration on lift-off, delivered whatever gear the 8-speed is in. ECO PRO glides a little further (x 0.90), SPORT bites like engine braking (x 1.20).

| Level | ECO PRO | COMFORT | SPORT | Measured 40e / 35d |
|---|---|---|---|---|
| OFF (sailing) | 0 | 0 | 0 | 0.21 / 0.22 |
| LOW | 0.45 | 0.50 | 0.60 | 0.70 / 0.67 |
| MED (default) | 1.08 | 1.20 | 1.44 | 1.39 / 1.41 |
| HIGH (one-pedal) | 1.98 | 2.20 | 2.64 | 2.30 / 2.32 |

*All values in m/s². Coast-down from about 57 km/h; the measurement includes about 0.2 m/s² of aero and rolling drag.*

**SPORT picks its own level (1.2.0).** A strong lift-off braking of the rear axle disturbs sporty driving, so SPORT now selects LOW by itself, and OFF when DSC is off. With DSC OFF, rear-wheel drive (a rear-drive model or xAllrad in 2WD) and trailer mode off, the displays read SPORT DRIFT. In that state the e-machine does not brake through the brake pedal either, so nothing brakes the driven axle unasked in a slide. You can still pick another level in SPORT; it holds until one of these conditions changes. When you leave SPORT, your own level comes back.

**The idea.** The e-machine sits in front of the gearbox, so a fixed recuperation torque is multiplied by the gear ratio, and the 8-speed spans 4.714 to 0.667, about 7:1. A fixed 100 Nm at the e-machine would mean 2.12 m/s² in 1st and 0.30 m/s² in 8th: the car would brake harder after every downshift and hardly at all in top gear. Drivers feel deceleration, not motor torque, and production cars calibrate their coast levels that way. The base game's EV logic scales recuperation as a fraction of the motor's maximum braking torque, exactly what I wanted to avoid. A side benefit: the feel stays the same across all four e-boost stages. A stronger e-machine raises the ceiling, not the level.

**How it works.** The VCU multiplies level, mode factor and Recuperation Strength, gated by the throttle: full target below 2 % pedal, nothing from 5 %. The band is narrow on purpose, because once recuperation engages the drive torque is forced to zero, and a wide band would leave a dead zone. The target becomes e-machine torque through the real mechanics: deceleration x mass x wheel radius / (gearbox ratio x 0.92), with mass (boot loads included), wheel radius and brake torque read from the vehicle itself. After the limits (part b), a rate limiter ramps the torque in at 600 Nm/s and out at 900 Nm/s. MED in 8th would need about 400 Nm against the e-machine's 300 Nm, so with the engine decoupled the gearbox holds a lower gear while recuperating ([chapter 6b](6b-8-speed-shift-program-shift-quality-kickdown-and-the-hybrid-in-the-loop)).

**Using and tuning it.** `Alt+R` or the RECUP row of the Actions app; every change shows a short message, with "(One-Pedal)" on HIGH. The HUD's RECUP line shows the level and turns green while recuperating, next to a green kW ring. Tuning > Hybrid System > E-Machine > "Recuperation Strength" scales all levels from 50 to 200 %. It also scales the electric share of brake-pedal braking, so above 100 % a light brake application bites a little harder than stock.

**What changed during development.** The first selector asked for a fixed 180 Nm at the e-machine, scaled by a gear heuristic: about 0.02 g on lift-off, nothing a driver can feel, and LOW, MED and HIGH scaled exactly that nothing. Three faults had to go before recuperation reached the road:

- The ratio included the converter's 1.7 stall ratio, so every command was 1.7 times too small.
- An open converter passes only about 60-80 Nm of coast torque at coast-down speeds, so below roughly 40 km/h nothing arrived. Now the VCU closes the lock-up clutch while recuperating.
- The e-machine's recuperation curve fades at low revs and runs out in high gears. Now HIGH tops up with the friction brakes.

A power limit read as 80 MW instead of 80 kW also removed any taper ([chapter 1a](1a-P2-hybrid-drivetrain-layout-and-hardware)). Later, LOW measured 1.01 instead of 0.50 m/s² right after an engine start, because the fresh engine stayed coupled and dragged in fuel cut; decoupling the idling engine fixed it.

![HUD showing SAILING with K0 open](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-sailing.jpg)

*Sailing: engine decoupled and off, the car coasts freely*

![Actions app with drive, EV, charge, recuperation, DSC, gearbox, chassis, rear-steering and display rows](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/actions-app.jpg)

*The Actions app: every hybrid function at a click*

---

[← 3b. Engine start without a jolt: torque coordinator, fill loop and switching off](3b-Engine-start-without-a-jolt-torque-coordinator-fill-loop-and-switching-off) · [4b. Sailing and recuperation: one-pedal driving, blended braking and towing →](4b-Sailing-and-recuperation-one-pedal-driving-blended-braking-and-towing)
