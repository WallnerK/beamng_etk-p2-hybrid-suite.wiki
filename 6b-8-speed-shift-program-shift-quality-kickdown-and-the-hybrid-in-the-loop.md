# 6b. 8-speed shift program: shift quality, kickdown and the hybrid in the loop

Part a covered where the gearbox shifts; this part covers how: shift speed, flooring it, lifting, braking, turning in, pure electric driving and staying out of the way while the engine starts.

<details><summary>Who decides first: the rule chain</summary>

Every frame the first matching rule wins: shift running or settling; K0 transition (only stall protection, a kickdown is stored); launch control; standstill; engine start (hold max 1.2 s); sailing; then lug protection, kickdown, full-load upshift, start gear, tip-in, brake and overrun rules, map/torque downshift, upshift. That order is why a kickdown beats every map but waits out a clutch transition.

</details>

### Quick shifts, no ping-pong

On my second round of test drives I found the shifts too slow for a modern 8-speed: every ECO/COMFORT upshift took 0.40-0.43 s. Now the upshift time blends from a calm to a dynamic value by whichever is higher, adaptation or load: COMFORT 0.30 → 0.20 s, ECO 0.32 → 0.24 s, SPORT 0.14 → 0.10 s, plus 0.06 s per skipped gear. Measured from decision to new ratio: COMFORT 0.33 s light and 0.23 s hard (was 0.40), ECO 0.27-0.37 s (was 0.43), pause between two upshifts 0.20-0.25 s (was 0.45). SPORT shows 0.11-0.13 s commands in the test log; an end-to-end measurement is still to come.

Instead of the stock logic's halved throttle, the program sends a short sine-shaped torque dip that the hybrid controller applies to engine and e-machine together: to about 75 % in ECO and COMFORT (about 68 % at COMFORT+) and 50 % in SPORT. In S/M, and in D with the SPORT program at high adaptation (above 0.6), an upshift above 60 % pedal with the engine coupled cuts the ignition for half the shift.

The hysteresis in the maps prevents ping-pong by design. If it happens anyway (three reversals of automatic shifts within 10 s while your input stays steady), all waiting times double and downshift points drop by 150 rpm for 15 s. Kickdowns and deceleration downshifts never count. v0.9.0 allowed only one upshift every 0.8 s, so at half pedal every gear overshot its point by 1000-2300 rpm.

### Kickdown and tip-in

Floor it (95 % pedal or more) and the gearbox drops up to five gears at once, into the gear with the most pulling force from engine and e-machine within the system torque cap. Under full load the revs keep climbing, so the program predicts where they land 0.5 s ahead (1.0 s if the engine still has to start) and rules out any gear that would overshoot. Without that, an early kickdown at 51 km/h went 4→1, landed at 5640 rpm and upshifted again 0.36 s later. At 100 km/h in 8th the test run shows 8→3 on the 40e (peak 6079 rpm) and 8→4 on the 35d (peak 4893 rpm), both in the first frame.

In ECO PRO with AUTO EV the pedal has to stay above 95 % for 0.12 s, so a 0.08 s gamepad stab no longer causes a kickdown or an engine start (MAX EV and BATTERY CONTROL keep the immediate kickdown). A quick, firm press above 45 % pedal (a tip-in) also downshifts at once. Out of pure EV driving it takes about 0.9-1.0 s until the engine is coupled (about 1.1 s with the starter), and the e-machine is already pulling during that time.

### Corners, lifts and traction control

Above 30 km/h, lateral acceleration over a threshold (ECO a fixed 4.5 m/s², COMFORT 4.0 down to about 3.5 at COMFORT+, SPORT 2.7 down to 2.0 at SPORT++) holds the gear: no upshift and no load downshift mid-bend (brake downshifts and kickdown still work) until lateral g has stayed below 70 % of the threshold for 0.6 s (ECO) to about 2 s (SPORT++). In SPORT a quick lift before a corner blocks upshifts for about 2-4 s (the classic overrun-upshift inhibit), so the right gear is ready at the exit. When traction control really steps in, upshifts wait at most 0.5 s. Spinning wheels fake rpm, but an unlimited hold once ran a 40e Performance from 4600 to 6800 rpm in 1st.

### Lifting off, recuperating, braking

With the engine decoupled, the gearbox keeps the e-machine fast enough for the recuperation level: at least 1200 rpm for OFF and LOW, 1500 for MED, 1800 for HIGH and under the brake, never above 3200 rpm. In too high a gear the 265 Nm machine can't deliver MED or HIGH. With the engine coupled, high revs only add drag, so ECO and COMFORT upshift on overrun after 0.30 / 0.60 s, up to three gears at once. SPORT never does: a lift before a corner would upshift, and the brake downshift would undo it. The old logic blocked all upshifts while recuperating and dragged the diesel 8.9 s in 5th after a kickdown.

**No push after the lift (1.2.0).** Floor it in a low gear, lift, and about 0.6 s later the gearbox shifts up. During that shift the engine and the e-machine have to slow down, and the energy of their spinning mass used to go to the wheels: the car gained another 2.5 km/h with my foot off the pedal. A slower shift only spreads that push out. Now the e-machine takes the energy up while the revs fall and charges the battery with it, within the recuperation limit of the e-boost stage (55-95 kW). Gear choice and shift point stay the same.

| Speed gained during the upshift after a full-throttle lift | Before | 1.2.0 |
|---|---|---|
| lift at 30 km/h | 2.5 km/h | 0.0 km/h |
| lift at 80 km/h | no gain, but no slowing for 0.4 s | 0.06 km/h |
| lift at 28 km/h, battery at 99 % | not measured | 0.2 km/h |

*35d Perf. xAllrad Offroad, measured in the game.*

Where the limit is not enough, the shift takes a little longer. A full battery cannot take the energy at all. Then the gearbox stretches the shift (0.9 s in the test instead of 0.4-0.5 s), or it holds the gear with engine braking for at most 1 s. That is why a lift-off upshift is a little slower with a full battery. Press the pedal during such a stretched shift and it finishes at normal speed.

When braking, SPORT steps down gear by gear from 2.5 m/s² deceleration, on the 40e to 2600-3600 rpm, so drive is ready at the exit. ECO and COMFORT only shift down gently and at low revs (from 1.5 m/s², to about 1600 rpm on the 40e in COMFORT). There are no brake downshifts during a real ABS event.

### Driving on electricity

With the K0 open the gearbox uses its own line for the e-machine, which has constant torque up to 2990 rpm (stage 0) and constant power above. On a light pedal it upshifts early. Measured before v0.9.1 (not re-measured with the current pedal map), 25 % pedal from rest shifted 1→2 at 22 km/h and 4→5 at 47 km/h, the e-machine peaking at 2370 rpm. An early version held 1st to 53 km/h at 5794 rpm. At full electric demand it keeps the e-machine at or above its corner speed.

ECO PRO's full-EV plateau gets its own power line. The e-machine may rev to 2150 rpm (diesel), 2550 rpm (30e, 40e) or 2750 rpm (40e Performance) after the shift and delivers up to about 80 kW instead of about 38 kW. In the final test runs the 40e peaked at 82 kW and the 35d at 75 kW on the plateau without starting the engine. As soon as a start is requested, the engine maps take over. Before that rule, a start at 50 km/h shifted 4→2 and synced at 5325 rpm. Now the car stays in 4th and the K0 locks at 2162 rpm after 1.0 s.

### Hands off during the engine start

The gearbox never shifts while the K0 couples or decouples the engine, because a shift would move the sync target in mid-slip. A kickdown in that moment is stored (up to 3 s) and carried out right after. A watchdog ends each freeze phase after 1.5 s. While the engine cranks and syncs, the gear is held for at most 1.2 s. An unlimited hold once deadlocked with the start sequencer and ran 1st gear to 78 km/h.

The start gear is chosen before the engine runs. In ECO/COMFORT the predicted revs at the end of the start must stay under a cap (40e 2800 / 3300 rpm, 35d 2400 / 2800 rpm). For a demand start it picks a gear in which the engine runs at least 1450-1550 rpm (40e) or 1250-1350 rpm (35d). SPORT has no cap. While sailing, the gearbox preselects the gear for re-coupling, and launch control holds 1st. In the tests: no shifts during K0 phases, no watchdog trips.

### Lock-up clutch

The converter locks from 2nd gear at 1000-1300 rpm (35d 1000, 40e 1200, 40e Performance 1300) and stays locked down to 350 rpm below that, but never below 1.3 times idle speed (35d: about 910 rpm). In EV mode it locks from 800 rpm. Rated at 1520 Nm ([chapter 1a](1a-P2-hybrid-drivetrain-layout-and-hardware)), it never limits the e-boost stages; the torque cap does. It opens when pulling away (in 1st it starts to lock at 12 km/h, is fully locked from 20 km/h, and only below 70 % pedal), partly during downshifts, under the brake below 15 km/h (unless the VCU holds it closed for recuperation, [chapter 4a](4a-Sailing-and-recuperation-sailing-and-the-four-levels)), on a real ABS event, close to a stall and in an emergency stop. It never opens just because you brake, since recuperation needs it closed. The raw ABS flag once opened it under full recuperation at 1 % slip and pulled the e-machine from 1870 to 130 rpm in 150 ms; it now uses a qualified signal. Slider: "Converter Lock-Up Speed" 700-2500 rpm.

### Gear display and manual mode

On my first test drives the gear was "not shown correctly" (the cluster page froze, and the game's gear channel runs ahead of the real gear during a shift). Now the cluster shows the engaged gear. When the program plans a different one, a triangle and the target appear: "D6 ▼4" while an engine start holds the gear, or "M3 ▲4" in M, where it recommends what D would pick.

In M only you shift. Until 1.1.0 the program still shifted down for you when the car slowed or on kickdown. Since 1.2.0 the gear you chose stays in: while coasting, when braking to a standstill, at full throttle and at the rev limiter. The one thing it still refuses is a downshift that would over-rev the engine.

So that the engine survives a stop in 2nd or 3rd, the lock-up clutch opens earlier and faster in a held gear, and recuperation ends before the e-machine can pull the engine down. In the game the diesel used to sag to 216-391 rpm there; now it stays at 668 rpm or more, at an idle speed of 670.

Upshifts above 30 % pedal request 0.08 s (the gearbox minimum is 0.10 s). A temporary manual mode (tap a paddle in D) is built in but switched off: in BeamNG the paddles share their input actions with the lever, so it would break D → N → R on the shift buttons.

**Known limits:** when pulling away at 75 % pedal in COMFORT the gearbox could take a gear back around the engine start (1→2→1→2). I have fixed the similar case out of slow corners ([chapter 3a](3a-Engine-start-without-a-jolt-the-start-sequence)) but not re-checked this one. With a full battery the upshift after a lift is a little slower. Relaxed SPORT never uses 8th. Arcade mode has no MANUAL program.

![Six instrument cluster states](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/cluster-states.jpg)

*Electric driving, e-boost, recuperation, the shift recommendation, sailing and ECO PRO in the cluster*

---

[← 6a. 8-speed shift program: programs, maps and torque-first](6a-8-speed-shift-program-programs-maps-and-torque-first) · [7a. Driving dynamics: DSC / DTC with both power sources →](7a-Driving-dynamics-DSC-DTC-with-both-power-sources)
