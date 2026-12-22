# 5a. Launch control: arming and the preload

Stop, select SPORT, hold the brake and floor the throttle. The engine settles at a fixed speed of about 1400 rpm under load, the rear of the wagon visibly squats into its springs, and the HUD shows the e-machine *charging* while the car stands perfectly still. After at most 1.5 s of this the message "LC READY - release brake" appears. Let go of the brake and you get three seconds of the full combined output of engine and e-machine, with the turbo already spooled. On the 40e and the 35d that means about 4.5 s to 100 km/h, on the 40e Performance xAllrad 3.1 s.

![Dark technical chart with stacked traces over time from brake release (-4 to +4.75 s) for one 40e launch in SPORT. A phase band runs ARMED, PRELOAD, READY (held while the brake is pressed, preload max 8 s), GO (3 s full system power) and then the normal SPORT pedal map. Pedal bars show the brake at 100 % with the DSC hold assist (full brake torque on all 4 wheels) during PRELOAD and READY, and the throttle at 100 % from the kickdown on. Engine speed is held flat at n* = 1407 rpm while the car is held, then climbs to about 6150 rpm, with upshifts 1 to 2 and 2 to 3. The torque lane shows the engine at 386 Nm, the e-machine at -220 Nm as a generator (about 32 kW into the battery) and the converter input at 166 Nm, equal to the preload cap T*. A dashed line marks the 290 Nm generator limit since 1.0.0 (250 Nm when the run was recorded). After release the e-machine gives +223 Nm in the first frame, then DTC trims it to about 45 Nm, and the torque request sits at the 680 Nm system cap. Boost builds to 6.8 psi (0.47 bar) while the car is held, dips, then reaches about 8.8 psi. Vehicle speed stays at 0.00 km/h while held; 0-100 km/h takes 4.56 s in this run (4.48 s since 1.0.0). Below the chart, a state diagram shows OFF to ARMED (Alt+K / app, or auto-arm with brake + kickdown for 0.3 s), PRELOAD (brake at least 45 %, throttle at least 90 %), READY (within 100 rpm of n* for 0.5 s) and GO (brake below 15 % with throttle at least 90 %), plus GUARD, ABORT (8 s) and exit rules. A card shows the held torque split: 220 Nm generator plus 166 Nm converter, giving about 3.7 kNm at the rear axle against a 4.94 kNm hold capacity (rear brakes 2.84 + tyre path 2.10), which is the 75 % margin.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-launch.png)

*Anatomy of a launch on the 40e: the converter is preloaded against the brakes while the e-machine works as a generator so the engine builds boost, then the brake release unlocks 3 s of full system power.*

### The idea

Automatic performance cars launch like this: brake, kickdown, the converter loads up against the brakes, the turbo builds boost, release. I wanted exactly that feel. The car squats at the rear and works against the brakes, it moves only when the brake is released, and then everything comes at once.

BeamNG makes this harder than it sounds, for two reasons. Its brakes cannot hold a converter at a real launch speed, so the first version simply pushed the car through them. And at the speed the brakes *can* hold, a combustion engine on its own runs at part load with no boost. The second problem has a solution only a P2 hybrid can offer: the e-machine sits on the same shaft as the engine and can act as an adjustable brake between engine and converter.

### Arming it

The quick recipe: SPORT (`Alt+3`), D, brake, floor it. After 0.3 s it arms itself, after at most another 1.5 s it reads LC READY. Release the brake and keep the throttle down. In detail there are two ways in:

- `Alt+K` or the LAUNCH button in the Actions app (GEARBOX row): in S or M from any Driving Experience, or in D with SPORT. Press again to switch it off.
- **Brake + kickdown**, the gamepad way: in SPORT, with DTC (SPORT selects it by itself) or DSC OFF, at a standstill in D, S or M, hold at least 45 % brake and 95 % throttle for 0.3 s. Each pedal press gets one attempt.

"LAUNCH CONTROL - brake + full throttle" confirms it, and the engine starts at once if it was off, because the launch is built around its boost. A refused `Alt+K` or LAUNCH press always names the reason, for example "Launch Control: not available in MAX EV" (outside SPORT), "engine too hot" (coolant at 112 °C or above), "select D, S or M", "select SPORT or shift to S/M" or "only at a standstill". A refused brake + kickdown gesture simply does nothing.

Auto-arm deliberately needs SPORT plus DTC or DSC OFF, so an ordinary two-pedal hold in COMFORT or ECO PRO never arms anything. There it meets the brake-throttle guard instead (part b).

### Why the preload sits at about 1400 rpm

With the K0 clutch closed, engine speed *is* the converter stall speed. The torque a stalled converter takes grows with the square of its speed, and on the way to the rear axle it is multiplied by the stall ratio (1.7) and by 1st gear times the final drive (13.25 on the six-cylinders). The whole car, however, holds only about 4.9-5.0 kNm at the driven axle with steel brakes, 5.4-5.6 kNm with the carbon brakes of the Performance models. About 2.8 kNm (steel) or 3.3 kNm (carbon) of that is the rear brakes. The rest is what I call the tyre path: the rear tyres push the body forward and the front brakes hold it through the front tyres. That wind-up between the axles is exactly the rear squat you see (14-21 mm).

A real converter launch at 2000-2500 rpm would put 7.5-11.7 kNm on the axle. The first version let up to the 680 Nm system cap into the stalled converter, which would mean about 15 kNm. So the controller calculates what the car can hold, aims for 75 % of it and lands here:

| Configuration | Converter torque | Stall speed |
|---|---|---|
| 30e (axle 3.15) | about 146 Nm | about 1330 rpm |
| 40e / 35d (steel brakes) | about 165 Nm | about 1410 rpm |
| Performance models (carbon brakes) | about 181-186 Nm | about 1480-1500 rpm |

The two Offroad models (steel brakes, 3.15 axle) and the two Plus models are not in this table, because I have not measured their preload.

What matters is *how* it holds that point: it regulates shaft speed, not torque. A converter turns a held speed into exactly its characteristic torque, so speed control is exact physics and does not care how well the engine model or the turbo lag is known.

Two safety nets make the result independent of your foot. As soon as the preload starts, a DSC hold assist applies full brake force on all four wheels, so 45 % on the pedal is enough. And an anti-creep loop watches the converter output, the driven wheels and the body, and trims the target down at the first sign of movement. In testing on all seven models of v1.0.0 the body moved at most 0.17 km/h during a three-second hold.

<details><summary>Preload details</summary>

- Entry: armed, brake at least 45 %, throttle at least 90 %, below 0.5 km/h, engine running and coupled. If the brakes could not even hold idle + 150 rpm, you get "LC: brake harder".
- Hold capacity = rear brake torque + tyre path. The tyre path is limited by a friction coefficient of 0.8 on both axles and by the front brake torque, and only counts above 1500 N axle load. Axle loads are frozen during the hold, because the squat itself moves weight rearward.
- Target: converter torque = 0.75 x capacity / (1.7 x gear ratio), speed = square root of (torque / converter constant), the constant read from the converter at runtime. Clamped between idle + 150 rpm and 2600 rpm (diesel) / 3500 rpm (petrol).
- Anti-creep: soft creep (converter output above 40 rpm, about 0.1 m/s at the wheel) lowers the trim factor on the target by 1.5 per second. Hard creep (150 rpm, or a wheel at 0.3 m/s) multiplies it by 0.7 and cuts engine torque for 0.2 s. Above 1.5 km/h engine torque stays at zero for the rest of the hold.
- READY: shaft within ±100 rpm of the target for 0.5 s, at the latest 1.5 s after the preload started. The shift logic holds 1st and keeps the lock-up clutch open.

</details>

### The generator trick: boost while you wait

165 Nm at 1400 rpm leaves a six-cylinder at part load with an empty turbo, the opposite of what launch control is for. So the engine is loaded far beyond what the converter may take, and the e-machine, working as a generator, soaks up the difference. In the recorded 40e run in the graph above the engine made 386 Nm, the e-machine took 220 Nm (about 32 kW into the battery) and 166 Nm reached the converter. Boost: 6.8 psi before the car had moved a millimetre. The 35d holds about 10-12 psi.

The e-machine never drives during the hold, and the energy goes into the battery instead of into the brakes as heat. Above 92 % charge there is no room for it: you get "LC: reduced turbo boost (battery full)" and an engine-only preload. How much the generator matters: in engine-only mode the diesel sat at -1.8 psi, vacuum rather than boost.

<details><summary>How the hold regulator works</summary>

- Engine: torque feed-forward to the converter target + 85 % of the available generator torque, a slow throttle integrator on the measured engine torque, and a hard cap at target + full generator torque through the inverse engine model to catch boost overshoot.
- Generator (up to 290 Nm, also limited by the e-boost stage's recuperation power): feed-forward on engine torque minus converter torque, plus a gentle speed correction. The converter itself damps the shaft, so little gain is needed.
- Inputs are averaged over all physics steps of a frame. That filters out the K0 clutch ringing at about 70 Hz, which a single 30 fps sample would fold into a slow, fake speed error.
- Engine-only mode regulates engine torque directly through the inverse model, so its loop gain does not depend on the slope of the throttle map.

</details>

![Launch control READY on the 40e Performance xAllrad with HUD and Actions app](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/launch-ready.jpg)

*Launch control READY: the e-machine works as a generator load so the engine builds boost against the brakes*

---

[← 4b. Sailing and recuperation: one-pedal driving, blended braking and towing](4b-Sailing-and-recuperation-one-pedal-driving-blended-braking-and-towing) · [5b. Launch control: release, brake-throttle guard and safeguards →](5b-Launch-control-release-brake-throttle-guard-and-safeguards)
