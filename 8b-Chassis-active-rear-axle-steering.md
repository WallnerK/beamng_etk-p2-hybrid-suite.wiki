# 8b. Chassis: active rear-axle steering

Creep into a tight parking space and the rear wheels steer against the front ones: the wagon turns about 0.6 m tighter and feels shorter than it is. On the motorway they steer a little with the front wheels, so a lane change happens without the tail swinging after it. And when the rear starts to step out, they lean against it before DSC has to brake. All of it comes from one optional part in the stock rear-suspension slot, available since 1.1.0.

### The idea

Production rear-axle steering on a car like this works with a few degrees of rear wheel angle and does two different jobs depending on speed:

- **Low speed, opposite direction.** The path radius is R = L / (tan δf − tan δr), with δr positive in the same direction as the front wheels. Steering the rear the other way shrinks R. With the 2.81 m wheelbase and full lock (about 37.3° at the front), the front axle runs on a circle of 9.27 m diameter; 3° of opposite rear steer makes it 8.68 m. The same 3° in the same direction would make it 9.96 m.
- **High speed, same direction.** The steady-state yaw gain is r/δf = V · (1 − k) / (L + Kus · V²) with k = δr/δf. Opposite steering acts like a shorter wheelbase: more yaw, more body slip angle, and the rear axle builds its side force later, which makes a lane change nervous. Same-direction steering builds side force on both axles at once, and the body slip angle stays close to zero.
- **Where to switch.** The linear single-track model has its zero-slip-angle crossover at V0 = √(b · Cr · L / (m · a)), which gives 53-63 km/h for a 2-tonne wagon. Production systems switch at about 60 km/h, and so does the mod, with a continuous gain and no step.

Two more things I wanted: the part also fits the xAllrad models (the rear axle is the same on every config, and the slot does not depend on the drive), and it must not change anything else on the rear axle. Self-leveling, adaptive dampers, the LSD, the anti-roll bar, tow hitch, cargo and air supply work exactly as before.

One honest limit of the physics: a pure feed-forward k(V) · δf does not change the eigenvalues of the linear model. "More stable" here means less body slip, less overshoot and a smaller yaw gain. Only a feedback can correct a disturbance such as oversteer on a slippery rear axle, and that is the job of the stability assist and of DSC.

### How it works: two toe links become actuators

The part is a 1:1 copy of the stock rear suspension. The only physical change: the two toe links (440.5 mm, same nodes, same stiffness and strength) become hydraulic actuators. There are no new nodes and no extra mass.

- **Kinematics.** 2.10 mm of link length per degree of wheel angle. One command unit is 3.5° at the wheel, and the actuator travel is ±3.5°.
- **One channel, mirrored mapping.** Both links hang on the same command channel; the left one lengthens when the right one shortens. The sign lives in the jbeam, so no Lua error can turn a steering command into a toe change.
- **Static toe in the mapping.** Command 0 is exactly the configured rear toe, even if the controller never runs.
- **Rate.** The hydros are limited to about 25°/s at the wheel as a physical fallback; the controller itself ramps much slower (below).

The controller runs every graphics frame, its feedback at 100 Hz. Steering angle comes from the steering input through a fitted model of the front wheel angle (33.67 · u + 3.63 · u³ degrees, within 2 % of the in-game measurement). Speed is the ground speed, not a wheel speed, so a spinning wheel cannot push the map into the high-speed branch.

### Phase maps and gains

| | COMFORT / ECO PRO | SPORT | TRAILER |
|---|---|---|---|
| Crossover | 60 km/h | 60 km/h | 40 km/h |
| k at low speed | −0.12 | −0.15 | −0.05 |
| Opposite-direction cap | 3.0° up to 25 km/h, 1.5° at 40, 0.5° at 60 | as COMFORT | 1.0° up to 25 km/h, 0.5° at 40 |
| Same-direction k (max) / cap | +0.12 / 1.5° | +0.08 / 1.0° | +0.15 / 1.5° |
| Rear lag in the same-direction branch | 0.12 s | 0.08 s | 0.15 s |
| Rate | 15 °/s | 20 °/s | 10 °/s |

DSC and DTC do not change the maps. TRAILER is used whenever trailer mode is on or a trailer is coupled, and it beats the Driving Experience. A change of map blends over 1 s.

Some steady-state angles (rear relative to front, steering input u, default sliders): COMFORT at 20 km/h −1.01° at u 0.25 and −2.87° at full lock; at 100 km/h +0.83° at u 0.25; at 130 km/h at most +1.50°. At full lock and 5 km/h the front axle's circle shrinks by 0.57 m in COMFORT, 0.59 m in SPORT and 0.20 m in TRAILER. A circle at 18 km/h with u 0.4 runs at −1.61° and 0.897 times the radius without the system.

The caps are soft: the angle approaches them smoothly instead of hitting a stop. In the same-direction branch the rear follows the front with a short lag ("front first, rear follows"), so turn-in stays crisp.

<details><summary>Gates and limits</summary>

- **Standstill freeze:** below 1 km/h the rear wheels do not move, full rate from 2 km/h. No tyre wind-up when parked, and the self-leveling's dead band is never disturbed.
- **Centre:** in P, with the ignition off and while launch control holds (ARMED / READY), the rear wheels return to straight at 3°/s, also at a standstill. During the launch itself (ACTIVE) the target is 0.
- **ABS or a DSC brake intervention:** the angle may only shrink, never change sign, at most 4°/s, held 0.3 s after the event. Since 1.2.0 a hard stop keeps this hold until the car stands, because the game's ABS already switches off at about 18 km/h.
- **Hard braking:** above 30 km/h, brake pedal 0.4 → 0.8 halves the opposite-direction cap (not the angle).
- **Reverse:** the map runs on |v| (opposite steering helps when reversing into a space) and fades out between 15 and 20 km/h.
- **Slide confirmation and fade:** above 15 km/h the feed-forward fades out when the yaw rate exceeds the reference by more than a margin (DSC 0.25 / DTC 0.35 rad/s), or when a confirmed slide (that yaw excess, or a body slip angle above 0.065 rad with the oversteer sign) comes with counter-steering or with a feed-forward angle that points against the yaw. It returns over about a second once the slide is over. A drift then behaves like on the car without the system.

</details>

### Correcting the DSC yaw reference

The game's stability control compares the measured yaw rate with a reference that only knows the front wheel angle. With the rear steering the other way, the car yaws more than that reference expects, and DSC would see oversteer that is not there; steering the same way, it would see false understeer. At 20 km/h and 6 m/s² the error is 0.094 rad/s, 29 % of the threshold of the DSC torque stage.

The fix uses the extension point the game provides: the controller registers its own yaw-reference provider, which runs the game's formula with δf − δr. No base-game file is touched. Two rules keep it honest:

- **It never credits its own corrections.** δr is the commanded feed-forward angle only, delayed by 0.15 s; the assist and the trailer-stability share never enter the reference.
- **In a confirmed slide DSC uses the stock reference.** The provider blends to the exact stock value within 50 ms, holds it for 0.5 s after the slide and blends back over 0.5 s.

The second rule came out of a co-simulation with the game's real stability-control code. The first version used the smaller of the stock and the corrected reference, "never less sensitive than stock". In the same-direction branch that pulled the reference below stock, DSC stepped in 20-30 ms earlier, and the oscillation that followed produced 5 spins that only happened with rear steering (100 km/h, rear friction dropped to 0.65 for 1.5 s, DTC; peak body slip 34-49° against 25.5° for the car without the system). With the blend to stock there were none, and the car with rear steering spun less often than the car without.

### The stability assist

In ON + DSC (the default) a silent component inside the game's yaw control steers the rear wheels against beginning oversteer: in the direction of the yaw, which adds side force at the rear and slows the rotation. It reacts to the yaw error above a dead band of 0.08 rad/s (DTC 0.14) with a loop gain of 0.5 and at most 1.5°, fully from 30 km/h, off below 20. The DSC torque stage starts at 0.32 rad/s and its brake stage at 0.45, so the assist works as a quiet first step before DSC has to trim torque or brake. It has no understeer branch, and it switches off in reverse, while counter-steering into a slide, with a large body slip angle, in launch control and in DSC OFF.

The assist only arms after a **direction check**: in three 1-s windows at 8-30 km/h with steering of at least 0.15, the measured yaw gain has to fit the rear wheels steering the other way. A mapping with the wrong sign would show the opposite. A negative result is not a fault. The rear steering keeps working with halved caps, and DSC gets the stock reference (log line "direction check ... DSC yaw reference set to stock").

### Mode selector

| R-STEER | Rear wheels | Assist | DSC yaw reference |
|---|---|---|---|
| OFF | straight (3°/s), as without the system | off | stock |
| ON + DSC (default) | maps above | on | corrected |
| ON NO DSC | maps above; while DSC intervenes (traction or yaw), back to straight at 10°/s, held 0.5 s after the last intervention | off | corrected |
| DSC OFF, any selection | straight (3°/s) | off | stock |

DTC counts as "DSC on"; only DSC OFF switches the system off, and the selection comes back as soon as DSC or DTC is on again. The selection survives R. Every change is confirmed once, e.g. "Rear-axle steering: ON + DSC", with "- inactive while DSC OFF" added when that applies.

### Trailer mode and trailer stability

With trailer mode on or a trailer coupled, the TRAILER map takes over: crossover at 40 km/h, at most 1.0° the other way, more same-direction steering at speed (up to k +0.15) and slower rates. The trailer stability function ([chapter 9c](9c-Towing-trailer-stability)) uses the rear axle as a third share on top of feed-forward and assist: up to 1.0°, only in ON + DSC, from 45 km/h and after a positive direction check. The rear steering stays the only writer of its actuator; the trailer function only sends a request. In ON NO DSC the rear wheels go straight during the trailer function's brake stages, and with OFF it works with brakes and torque alone.

### Faults: when in doubt, centre

| Fault | Detected by | Reaction |
|---|---|---|
| CONFIG | actuators missing or mapping wrong at spawn | command 0, no DSC hooks, log error, until reload |
| BROKEN | a toe-link actuator breaks (checked every 0.25 s) | rear wheels back to straight at 5°/s, stock DSC reference, one message "Rear-axle steering fault: rear wheels returned to straight ahead", until reset |
| SOFTWARE | a Lua error in the controller | a fallback path of plain arithmetic centres at 5°/s; if that fails too, command 0 |
| Hook | error or mismatch in the yaw provider or the assist | only that hook falls back to stock |

Zero is the car without the system, which every other test covers, and the limited rate prevents a yaw jolt on the way back. Every value is checked for finiteness before it reaches the actuator.

### Using and tuning it

- **Part:** Rear Suspension > "Independent Rear Suspension with Active Rear-Axle Steering (ActiveHybrid)". It fits every ETK 800 wagon and sedan body, including the stock configs, where it runs the COMFORT map. Stock configs with the wide rear axle get a narrower rear track with it, because the part is a copy of the standard axle.
- **Models with the part fitted:** the Rear Steer, Hauling, Offroad and Plus models, each as 40e and 35d, all in ON + DSC.
- **Selector:** row R-STEER in the Actions app, tab CHASSIS of the control panel on the centre screen, or the radial menu ([chapter 11b](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls)). There is no key. With DSC OFF the cells dim and their tooltips end in "inactive while DSC OFF".
- **Sliders:** Tuning > Chassis > Rear-Axle Steering ([chapter 12a](12a-Under-the-hood-tuning-reference)). "Max. Rear Steering Angle" ends at 3.0° because the map caps there; a higher slider value would do nothing.
- **Display:** the selector itself and the REAR STEER line on the centre screen's trailer and offroad pages. There is deliberately no HUD chip; the HUD chip row is full.

### What changed during development

- **Design:** I weighed three designs, one built for robustness, one for the interplay with DSC and one for driving feel. The robust one became the base (two toe-link actuators on one channel, feed-forward only, "when in doubt, centre", own yaw provider), with the delayed credit, the slide confirmation, the soft caps, the rear lag and the 1-s blend taken from the other two. Rejected: a separate channel per side with toe from Lua, a central actuator with new nodes, and writing the beam length directly from the controller (no rate limit).
- **Yaw reference in a slide:** from "the smaller of the two" to the blend to stock (above).
- **First drives:** my first drive with the 40e Perf. xAllrad on Italy: "works", and the assist, then still an experimental tuning option, "works very well". It became the default, two selector models got the part, and I asked for a selector in the Actions app with OFF / ON + DSC / ON NO DSC and "DSC OFF switches it off".
- **Trailer mode:** in the first in-game session of the trailer stability function the direction check never confirmed in the TRAILER map (0.42° of rear steer at the check speed against a fixed 1.0° threshold), so after every reload with a trailer there was no assist and no trailer share. The threshold is relative now (at least 0.3° and 80 % of the target, after 0.5 s of settling). Re-checked in game: confirmed 3.57 s after turn-in in trailer mode, with and without a trailer.
- **Models:** when the Hauling model arrived, the 35d Perf. xAllrad Rear Steer lost its tow hitch (1930 → 1886 kg); the trailer work went to the Hauling model.
- **1.2.0:** five more models have the part. In a full stop with ABS the rear wheels could steer out again by up to 0.09° near the end; the hold described above ends that.

**Known limits:** the turning-circle and yaw numbers in this chapter are calculated from the single-track model and the game's code, not measured on a test track; my test drives confirm the behaviour, not the numbers. The actuators' deformation in a crash is not monitored beyond a broken link.

---

[← 8a. Chassis: adaptive dampers, springs and steering](8a-Chassis-adaptive-dampers-springs-and-steering) · [8c. Chassis: offroad level, underbody protection and hill descent control →](8c-Chassis-offroad-level-underbody-protection-and-hill-descent-control)
