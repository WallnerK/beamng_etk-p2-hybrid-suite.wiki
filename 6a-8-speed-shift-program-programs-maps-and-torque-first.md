# 6a. 8-speed shift program: programs, maps and torque-first

At light load the stock ETK 800 automatic upshifts at one fixed turbine speed (2100 rpm petrol, 1600 diesel). An early build of this mod used that logic, and the hybrid cruised at 80 km/h in 6th at 2057 rpm, despite a 265 Nm e-machine sitting on the input shaft.

The ActiveHybrid has its own shift program. In COMFORT the six-cylinder models run 50 km/h in 6th at about 1150 rpm, 100 km/h in 8th at about 1540 rpm and 130 km/h at about 1970 rpm (30e: 1700-1750 rpm at 100 km/h). No upshift lands below about 1050-1150 rpm. Press harder in ECO or COMFORT and it only downshifts once engine plus e-machine can no longer carry your request. P R N D S M, arcade mode and the AI work as before.

![Two line charts side by side, petrol (40e) on the left and diesel (35d / 35d Performance) on the right. The x axis is load u from 0 to 1; the y axis is engine rpm right after an upshift, from 800 to 5600 rpm. ECO (teal) and COMFORT (white, with a dashed COMFORT+ line) rise gently from about 1100 rpm (petrol) or 1050 rpm (diesel) and sit inside a shaded torque-first band: 1100–1900 rpm (petrol) and 1050–1520 rpm (diesel) up to u 0.70. SPORT (red, solid at its base adaptation, dashed for SPORT++) runs much higher, 2870–3500 rpm at half load on petrol. An annotation says: 'SPORT: top gear 6th – no overdrive'. A grey bar at u = 1 marks the full-load upshift range for each gear pair: 4067–5118 rpm (petrol, 6100 rpm shift point) and 3267–4111 rpm (diesel, 4900 rpm). There are three cards below the charts. The first explains the torque-first logic: early upshifts, a downshift only once system torque runs out, and the 35d at 60 % pedal shifting 1→2 at 2751 instead of 4876 rpm. The second has a light-load cruise table: COMFORT 6th/8th/8th/8th and SPORT 4th/6th/6th/7th (relaxed) at 50/80/100/130 km/h. The third explains how to read the axes, the EV bonus, the trailer offset and the Shift Map Offset slider.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-shift-map.png)

*Upshift lines of the 8-speed shift program. ECO and COMFORT shift up early and stay in a narrow torque-first band of about 1100–1900 rpm (diesel 1050–1520 rpm) up to 70 % load. SPORT shifts much higher and keeps 6th as its top gear, with no overdrive. Every point is capped at the full-load upshift speed of its gear pair.*

### The idea

My brief: much lower revs when cruising, especially when the e-machine has enough torque anyway. The torque of the last few seconds should count, with a longer memory when driving hard. And the gearbox should behave like a real one.

In a production plug-in hybrid, the transmission control works together with the hybrid controller. It plans with system torque, never shifts while the disconnect clutch slips, and picks the gear the engine will need before the engine runs. BeamNG's generic logic has one aggression value and doesn't even know whether the K0 is open.

### How it works

The module is a full copy of the base 0.39.4 shift logic with hook points, so the lever gate, gear names, arcade, AI and save states keep working. A separate core makes every decision. It reads pedal, brake, lateral g and the synchronous turbine rpm (converter slip never moves a shift point), plus about a dozen hybrid channels, from K0 state and pending starts to e-machine torque, system torque cap and SOC.

<details><summary>Base-game changes</summary>

No pedal cut on upshifts (the torque dip goes to the hybrid controller), no throttle blip on downshifts (it would be a full-throttle command), D ↔ S while rolling keeps the gear (stock dropped 8th → 3rd at 80 km/h), since 1.2.0 M → D does too and N → D picks the gear that fits the speed, and READY with the engine stopped in EV mode. No base file is touched: the module is vehicle-local, behind a one-line loader shim.

</details>

### Four programs, one switch

By default the gearbox follows the Driving Experience: ECO PRO selects ECO, COMFORT and SPORT select their namesakes. Lever S means SPORT, M means MANUAL. `Alt+G` or the GEARBOX row of the Actions app picks a program directly, so ECO PRO energy management can run with COMFORT shifting. Programs blend over 0.5 s, so a switch mid-corner causes no gear jump.

| Program | Character | Adapts to | Top gear |
|---|---|---|---|
| ECO | earliest upshifts, torque downshift after 0.50 s | never | 8th |
| COMFORT | torque-first, torque downshift after 0.30 s | COMFORT+ | 8th |
| SPORT | high points, 0.10-0.14 s shifts, brake downshifts | SPORT++ | 6th (7th relaxed) |
| MANUAL | only you shift, SPORT data | - | 8th |

### Maps and low-rev cruising

Each program has calm and dynamic up and down lines on a load axis from 0 to 1. Upshift values are the rpm in the new gear, so one line serves every gear pair. The axis uses the hybrid controller's pedal curves (gamma 1.40 ECO, 1.00 COMFORT, 0.70 SPORT), so all programs read the same torque request. Petrol maps are written for the 40e, diesel maps for the 35d, stretched to each engine's full-load point.

Guards: at least 150 rpm between a down line and the next up line, a lug floor of at least 1.3 x idle, and a reserve check at low revs (the new gear must still carry the request). While the e-machine alone could carry the demand, part-load points drop by up to 250 rpm (diesel 150); a trailer raises them by 200 rpm.

### Torque-first ECO and COMFORT

After v0.9.1 my own verdict was blunt: COMFORT and especially ECO held revs too long. The brief: use the low-rev torque and drop a gear only when the system torque is used up. Back then the 35d at 60 % pedal revved 1st to 4876 rpm.

Just lowering the maps backfired. The pedal asks for torque at the gearbox input, so every earlier upshift cut wheel torque by the ratio step: the 35d took 15.4 s instead of 10.8 s from 20 to 110 km/h, loafing at 2000 rpm with 250 Nm unused.

The fix: the gearbox plans on the plain request, while the hybrid controller (demandComp) raises the delivered torque at low revs as if the engine ran at a reference speed: in COMFORT 3000 rpm diesel / 3600 petrol, in ECO PRO 2500 / 3000. The factor is at most 1.8 and never more than 90 % of what the gear can deliver. That ceiling sits below the downshift threshold, so the compensation can't cause a downshift. One only comes when the request exceeds about 95 % of what this gear delivers (ECO 98 %) for 0.30 s (ECO 0.50 s). Above the EV zone the pedal is now a wheel-torque request.

| COMFORT, 60 % pedal, engine on | 1→2 upshift | 20-110 km/h |
|---|---|---|
| 35d v0.9.1 / next build | 4876 / 2751 rpm | 10.8 / 10.3 s |
| 40e v0.9.1 / next build | 4901 / 3147 rpm | 10.6 / 8.8 s |

Lift off and the gearbox climbs instead of dragging the engine, skipping gears in calm ECO/COMFORT. In a test run the 40e in COMFORT went 3→5 0.22 s after lifting off following a kickdown, and 5→8 after 0.61 s. v0.9.1 was still in 5th at about 4400 rpm two seconds later.

### The last few seconds: memory and adaptation

For the upshift decision the gearbox mixes the current load with a moving average, so after a burst of acceleration the next upshift waits. Downshifts use the current load and come at once. The memory is 1.0-2.2 s in COMFORT and 2.55-5.0 s in SPORT (weighted much more); in ECO it is off.

Adaptation reuses the hybrid controller's sportiness index (it also sets the engine run-on) and moves the program toward the dynamic lines: later upshifts, earlier downshifts, quicker shifts. "+" shows at 0.33, "++" at 0.66. ECO never adapts, COMFORT stops at COMFORT+, SPORT starts at 0.30. I first wanted the memory "in all modes", but one kickdown then kept COMFORT in COMFORT++ for over 20 s, so since then the full version lives in SPORT.

### SPORT without overdrive

My wish for SPORT: torque always ready, no high revs when nothing is asked for, no overdrive. 6th (ratio 1.00) is the top gear; 7th and 8th only come through the full-load upshift near top speed. A hard cap would have run the 35d at 2982 rpm at 130 km/h on a light pedal, so after about 4-6 s of calm driving (pedal up to 35 %, no quick moves, no brake, no corner) SPORT relaxes: calm points, 7th allowed, never 8th. 130 km/h then runs at about 2500 rpm. Any real input ends it at once; in the tests a tip-in to 70 % downshifted 7→5 after 0.01 s.

### Using and tuning it

- `Alt+G`: AUTO (follows the Driving Experience) → ECO → COMFORT → SPORT → MANUAL (forward gear only). A vehicle reset goes back to AUTO.
- Tuning > Hybrid System > Transmission: "Shift Map Offset (8HP logic)" -300 to +400 rpm on all part-load points; "Driving Style Adaptation (8HP logic)" 0-150 % (0 = fixed maps); "Converter Lock-Up Speed" (see part b). The two "Part Load" RPM sliders only feed the fallback logic.

### What changed during development

- **v0.9.0:** a dedicated shift module and the READY state; the 40e models moved to the 2.81 axle the diesels already had.
- **Optimisation:** the reserve check looks at the request after the shift (half pedal had held 1st on the 40e to 4100 rpm).
- **Test drives, round 1:** separate load axes for EV and engine (on the raw pedal the EV zone looked like heavy load, 1st held to about 4600 rpm).
- **Test drives, round 3:** the ECO axis uses the torque-equivalent pedal, since ECO PRO's new map (EV zone to 80 %) would have looked like no load. SPORT got demandComp for a light pedal (calibrated on recordings, in-game re-check pending).
- **v1.0.0:** `Alt+G` works; in v0.9.1 the action was never enabled, so the binding did nothing.
- **1.2.0:** no hunting when the engine starts out of a slow corner ([chapter 3a](3a-Engine-start-without-a-jolt-the-start-sequence)), no push when upshifting after a lift, and a manual mode that never shifts by itself (part b).

**Known limits:** with the engine running and the pedal inside the EV zone (e.g. 40 % in COMFORT), the car is slower than in v0.9.1, since demandComp doesn't act there; normally that range drives electrically. On the 35d the system torque cap also limits useful pedal travel at low revs ([chapter 2a](2a-Operating-strategy-two-mode-axes-engine-start-and-stop)).

---

[← 5b. Launch control: release, brake-throttle guard and safeguards](5b-Launch-control-release-brake-throttle-guard-and-safeguards) · [6b. 8-speed shift program: shift quality, kickdown and the hybrid in the loop →](6b-8-speed-shift-program-shift-quality-kickdown-and-the-hybrid-in-the-loop)
