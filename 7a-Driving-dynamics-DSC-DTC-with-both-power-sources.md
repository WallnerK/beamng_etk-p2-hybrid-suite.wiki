# 7a. Driving dynamics: DSC / DTC with both power sources

Stability control is a third switch of its own, next to Driving Experience and the EV modes: **DSC**, **DTC** and **DSC OFF**. COMFORT and ECO PRO select DSC, SPORT selects DTC. When a wheel spins or the tail starts to swing, the car first quietly takes a little torque away, from the engine *and* the e-machine, long before a brake is touched. Only if that is not enough does DSC brake single wheels, and that you are meant to feel. The DSC light flashes only when something real is happening.

![Block diagram and bar chart. Top: the driver's Driving Experience sets the stability mode (COMFORT and ECO PRO select DSC, SPORT selects DTC; the DSC button cycles DSC, DTC, DSC OFF, and DSC OFF is never re-armed by a mode change). Wheel speeds, yaw rate, steering angle (rear-axle steering included) and the estimated body slip angle feed the traction-control and yaw-control supervisors. These drive stage 1, the torque trim (early and soft, one PID each for engine and e-machine, floors DSC engine 10 %, e-machine 5 %, DTC 25 % and 20 %, yaw trim 15 %), and stage 2, the wheel brakes (late and firm: TC brake on a one-wheel spin up to 72 km/h in DSC or 43 km/h in DTC, oversteer brakes the outer front wheel, understeer the inside rear wheel). ABS is always on, also in DSC OFF. Stage 1 acts on the engine (only with K0 engaged, ignored below 0.1) and on the e-machine (the trim also limits recuperation, torque fill and EV creep). A hybrid interplay panel lists the qualified DSC lamp (trim below 0.90 for 0.25 s or a brake stage, held 1 s), the upshift hold of the gearbox (max 0.5 s, below 70 % of the full-load upshift rpm), the engine hand-over blend of at least 0.9 s during traction trim, torque fill off, rear LSD opening during yaw braking and ABS, and recuperation cut on a qualified ABS event. Bottom: intervention ladder in three panels (wheel slip, yaw-rate error, body slip angle) with rows DSC, DTC, DSC OFF and the base game. DSC traction: torque trim of e-machine and engine from 8 % slip, brakes from 12 %; DTC 16 % and 20 %. Yaw-rate error: DSC torque 18 deg/s, brakes 26 deg/s; DTC 29 and 34 deg/s. Body slip angle: DSC 3.7 and 5.7 deg; DTC 9.2 and 10.3 deg. DSC OFF has no traction or yaw intervention. In the base game the brakes start at 10 % before the torque stage at 12 %, and its yaw torque stage (29 deg/s, 2.9 deg) is configured but never runs. Footnotes: xAllrad models in DSC trim from 10 % and brake from 14 %; the slip reference speed at low speed is 14 m/s (50 km/h) in DSC and 10 m/s (36 km/h) in DTC.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-dsc.png)

*Two-stage DSC on a P2 hybrid: traction and yaw control first trim engine and e-machine torque early and softly, and brake single wheels only well above those thresholds. Both power sources are trimmed from the same slip, the e-machine harder. At low speed, slip is measured against a fixed reference speed (14 m/s in DSC, 10 m/s in DTC), so in DSC the longer path of the outer wheels in a slow corner counts for about 30 % less slip. SPORT selects DTC, which raises every threshold; DSC OFF leaves only ABS.*

### The idea

On the real car the Driving Experience switch sets the character, and the DSC button is a separate three-step axis. The standard ETK 800 packs everything into one ladder that also switches dampers, anti-roll bars, exhaust and the AWD clutch, which would fight the mod's own logic. So the drive-mode part was rebuilt to carry nothing but the stability calibration.

Production systems intervene in a fixed order: an early, soft torque reduction you hardly notice, then a clearly later, firm brake stage. The base game calibration does not do that for this car:

- its torque and brake stages start at almost the same thresholds (for traction the brakes even come first), so it feels on/off;
- its yaw torque stage never runs (the motor list sits where the game's code does not read it), so yaw control is brake-only;
- its traction control knows only the engine. On a P2 hybrid DSC could cut the engine to idle while up to 500 Nm of electric torque kept spinning the rear wheels, and the brakes had to fight alone.

That was the root of one of my first complaints, "traction and stability control intervene coarsely". The answer is a wide window between the two stages in which torque alone stabilises the car.

DTC is not "half off". It lengthens the leash, with roughly double the wheel slip for snow, sand and launches and more yaw before it steps in, but it still catches a real spin. And one rule is absolute: **DSC OFF is never re-armed behind your back**, not even by a Driving Experience change mid-corner.

### How it works

Traction control and yaw control each have a torque stage and a brake stage. Values for the rear-wheel-drive models:

| | DSC | DTC |
|---|---|---|
| Traction torque trim from (e-machine and engine) | 8 % slip | 16 % slip |
| Lowest torque it trims to (e-machine / engine) | 5 % / 10 % | 20 % / 25 % |
| Traction brake stage | 12 % slip, up to 72 km/h | 20 % slip, up to 43 km/h |
| Yaw torque trim | 18 °/s yaw error or 3.7° body slip | 29 °/s or 9.2° |
| Yaw brake stage | 26 °/s or 5.7° | 34 °/s or 10.3° |

- **Torque never goes to zero** (the yaw trim keeps at least 15 %). Suddenly unloading the rear axle can turn a mild slide into a snap.
- **The e-machine is trimmed harder.** Since 1.2.0 both machines start at the same slip, but the e-machine reacts more strongly and down to a lower floor. It is the fastest actuator, with no manifold to fill and no turbo lag.
- **Slow corners do not count as slip (1.2.0).** At low speed the slip is measured against a fixed reference speed. In a tight bend the longer path of the outer wheels alone used up half of the slip window. In DSC that reference is now higher, so below 50 km/h the same difference counts about 30 % less. DTC keeps the old value.
- **The brake traction aid acts only on a one-wheel spin** and only up to 72 km/h (DTC: 43 km/h). It helps you pull away and leaves a clean power slide alone.
- **Oversteer brakes a front wheel, understeer the inside rear wheel.** Cutting torque on understeer just feels like a dead pedal in a rear-driven car.
- The model that predicts the intended yaw is capped at 9.5 m/s² lateral acceleration instead of the game's 12, about what a heavy wagon on road tyres can really do, so real oversteer is not under-reported.
- **With rear-axle steering** the intended yaw also accounts for the rear wheel angle, so DSC sees neither false oversteer nor false understeer; in a confirmed slide it falls back to the stock reference ([chapter 8b](8b-Chassis-active-rear-axle-steering)).

DSC OFF switches traction and yaw control off; ABS stays on in all three steps. The xAllrad models use an AWD traction part with slightly higher thresholds (10 % trim, 14 % brake), because four driven wheels slip less for the same force.

<details><summary>The P2 driveline inside the DSC loop</summary>

- **The e-machine obeys the trim**, taking the stricter of DSC trim and electrics limit, for drive torque, recuperation, the torque fill during an engine start and the EV creep.
- **K0 gate.** The game measures slip only while the engine is "on throttle", and idle gas counts. With the engine idling behind an open K0, its traction branch used to "trim" phantom slip. A small proxy now reads its throttle as zero while K0 is open; no game file is touched.
- **Traction-aware engine hand-over.** While a trim is active, the final torque blend of an engine start lasts at least 0.9 s. The urgent 0.15-0.2 s blend used to drop about 400 Nm of crank torque onto an axle already at the slip limit. The launch slip peak in the traction test fell from about 0.255 to 0.21.
- **No torque fill against DSC**, and **no upshift into a spinning axle**: while the DSC light is on, the shift logic holds the upshift for at most 0.5 s, and only below 70 % of the full-load shift speed.
- **Recuperation** brakes the rear axle only. A qualified ABS event cuts it in the same frame; a slip limiter scales it down from 1.2 % rear over-slip.

</details>

### The DSC light only flashes when it means it

The game's raw "DSC active" flags rise on any controller activity; a throttle factor of 0.999 left over from a PID tail is enough. A qualified lamp now lights only when the trim really bites (factor below 0.90 for at least 0.25 s) or a brake stage acts, and holds for 1 s. It drives the HUD badge (blinking amber), the cluster chip, the ESC/TCS telltales on the standard dial, the DSC button in the game's powertrain app and the shift-logic upshift hold. The raw flags themselves are left untouched.

In an AI city drive on West Coast USA the old raw flag was on for 1.7 % of the driving time, and 3 of its 7 episodes had no real intervention behind them. After the fix: three episodes in 420 s, all genuine traction interventions with the AI at full throttle.

### Using and tuning it

- `Ctrl+Q` (the game's own stability key) cycles DSC → DTC → DSC OFF; so do the radial menu (`E`) > Vehicle Features and the DSC row in the Actions app.
- A Driving Experience change (`Alt+1` / `Alt+2` / `Alt+3`, `Alt+F`) re-selects DSC or DTC unless DSC OFF is active. A DTC picked by hand in COMFORT is replaced at the next change; only OFF is sticky.
- The DSC step also sets the rear diff lock (part b), and launch control arms itself automatically only in SPORT with DTC or DSC OFF ([chapter 5a](5a-Launch-control-arming-and-the-preload)).
- No sliders. Modders find the calibration in the "DSC Stability Control", "DSC Traction Control" and "DSC / DTC Drive Modes" parts (all ActiveHybrid). Retune the slip threshold first, then the torque floor, then the gains, the brake stage last and always with a gap above. Careful: the part says `yawAVThreshold`, the drive modes `yawAvThreshold`, and unknown keys are dropped silently.

**Known limits:** without a tow hitch part DSC does not take a trailer into account; with one, the trailer stability function adds sway damping and corner pre-braking ([chapter 9c](9c-Towing-trailer-stability)). xAllrad models in 2WD keep the AWD traction values, so traction control acts a little later.

### What changed during development

- **August 2026:** dedicated DSC parts and the Driving Experience coupling. Before, "SPORT disables traction control" only wrote a value for the HUD.
- **v0.9.1, "DSC blinks all the time":** mostly not the calibration. The cockpit web view froze once an endless CSS animation ran, so an old blink kept blinking (all cockpit animations are script-driven now); the raw flags were unqualified; and the engine branch measured slip behind an open K0. The yaw torque stage did move up from 0.25 rad/s / 2.3°, with half the slip-angle gain: the body slip angle is integrated and drifts on grades, camber and bumps, and 2.3° sat inside that drift band, so drift became a standing trim.
- **Tried and reverted:** higher traction thresholds. The launch slip peak rose from about 0.25 to 0.27-0.29, because the controller regulates to a fixed distance above its threshold.
- **Around v0.9.1:** the DSC mode stopped overwriting the xAllrad traction part with rear-drive values, and the coupling now waits for the first frame and retries until it succeeds, after a changed controller start order had crashed the hybrid controller.
- **Test drives, rounds 2 and 3:** launch control auto-arm tied to SPORT + DTC / DSC OFF; the DSC step feeds the LSD scheduler.
- **1.2.0, "DSC holds the power back out of slow corners":** my complaint after more driving, and the measurement agreed. Driving a steady circle at 30 km/h, DSC trimmed the torque in 28 % of the time, with the offroad level raised in 49 %. With the changes above it was 0 and 1 %. When turning in under power the engine torque had been reduced for 1.2-1.5 s, now for 0.2 s. I tried the higher reference in DTC too, but a full-throttle launch then spun more and was about 2 km/h slower after 2.5 s, so DTC went back. The larger part of the delay was the engine start ([chapter 3a](3a-Engine-start-without-a-jolt-the-start-sequence)).

---

[← 6b. 8-speed shift program: shift quality, kickdown and the hybrid in the loop](6b-8-speed-shift-program-shift-quality-kickdown-and-the-hybrid-in-the-loop) · [7b. Driving dynamics: limited-slip differential and xAllrad →](7b-Driving-dynamics-limited-slip-differential-and-xAllrad)
