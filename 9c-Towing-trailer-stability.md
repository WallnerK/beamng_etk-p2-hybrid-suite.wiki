# 9c. Towing: trailer stability

A caravan at 120 km/h, a gust from the side, and the trailer starts to swing. Below its critical speed the swaying dies away by itself; above it, every swing is bigger than the last. Since 1.1.0 both tow hitches bring a trailer stability function into the DSC. It recognises sway from the car's own sensors and a force-sensing hitch, damps it with the rear-axle steering, a single front-wheel brake and the drive torque, slows the combination down when that is not enough, and brakes before a bend that is too fast for the trailer. Couple up, and it is there.

### The idea

Before I wrote a line of it, I measured what the game's trailers really do behind the ETK (stock caravan, 1122 kg, no trailer function):

| Speed | Sway frequency | Amplitude left after one period | Peak articulation after a 0.3-s steering pulse |
|---|---|---|---|
| 78.5 km/h | 0.72 Hz | 0.23 | 5.0° |
| 96.2 km/h | 0.66 Hz | 0.53 | 6.9° |
| 116.2 km/h | 0.63 Hz | 0.75 | 6.8° |
| 125.6 km/h | 0.55 Hz | about 1.0 | 9.6°, then a steady ±8° swing |

The critical speed of the caravan lies at about 120-125 km/h. The game's own stability control ignored the swinging completely, and braking gently only helped below about 90 km/h. A tail-heavy box trailer (tongue load about −1.7 kN) diverged at 94 km/h to ±27° of articulation. In a steady bend the caravan let go at about 0.58 g.

So there are two problems with two different levers. **Sway** needs a yaw moment against the swing and, if that is not enough, less speed. **A bend that is too fast** for the trailer has to be braked before the side force builds up, not when the trailer is already pushing.

Production systems know only that a trailer is plugged in and estimate everything else from the stability-control sensors. I wanted the same honesty: the function never reads the true articulation angle from the game's physics. What it gets on top of the standard sensors is a force-sensing hitch built from the hitch carrier's own beams.

### When it is armed

- **Comes with the hitch.** Both tow-hitch parts (EU and HD) carry the function; there is no switch and no slider.
- **Trailer mode and DSC or DTC.** It is armed only with trailer mode on and DSC or DTC selected. Trailer mode switches on by itself when a trailer is coupled ([chapter 9a](9a-Towing-self-leveling-trailer-mode-and-trailer-braking)). If I switch it off with `Alt+T` while a trailer is coupled, the function stays off and says so once: "Trailer coupled - switch on trailer mode for trailer stability".
- **Sway damping** works in DSC and DTC from 55 km/h (off below 45). **Corner pre-braking** works in DSC only, from 40 km/h (off below 35). DSC OFF switches everything off.
- **Not** in reverse, P or N and not during a launch-control start. Throttle and kickdown do not override an intervention, as on a production car.
- **Trailer mode without a trailer:** the function stays armed, but stricter (stage 3 needs four valid half-waves, the corner budget is 20 % higher, the hitch sensing is off).
- **A stock ETK 800 with the mod's hitch** has nobody to report trailer mode, so the function shows UNAVAILABLE and stays off.

### Sensing: yaw error and a force-sensing hitch

**Yaw error.** The function computes its own signed yaw reference from the steering model, minus the feed-forward share of the rear-axle steering, and compares it with the measured yaw rate. A band-pass of 0.3-1.2 Hz isolates the sway band. A Schmitt trigger (±0.5 °/s) cuts the signal into half-waves, and a half-wave only counts when:

- its frequency lies in 0.35-1.2 Hz (narrowed to ±30 % around the learned frequency once a stage is running),
- the driver's own steering explains less than 60 % of it,
- the lateral acceleration or the hitch's lateral force confirms it (at least 0.15 m/s² or 150 N),
- the unfiltered yaw error shows at least half of it (a filter overshoot after a gust or a rut has no counterpart),
- and nobody steered faster than 10 °/s in the last 0.3 s.

That is what keeps slaloms, steering pulses and ruts from looking like sway.

**Force-sensing hitch.** The hitch carrier is attached to the body by 29 beams (HD) or 22 (EU). The sum of their stresses times their direction is the force the carrier puts into the body: a virtual three-axis load pin. It is measured every second physics step, averaged over 10 ms, and the carrier's own inertia is subtracted. In the probe the beams alone gave the carrier's weight (446 N against 441 N), accelerating at 0.231 g read 2621 N of pull against 2.54 kN expected, and the caravan's tongue load came out at 1.8-2.0 kN. A measurement costs 2-3 µs.

- **Tare:** at a standstill without a trailer, after 2 s; rejected (state CONTACT) if it is more than 1500 N away from the carrier's weight, because something rests on the ball. Never with a trailer coupled: the coupling then carries ±2 kN of preload.
- **Uses:** a half-wave with at least 600 N of lateral force counts double (a heavy trailer gets help one half-wave earlier). The lateral force also gives a trailer-side amplitude, because the car's yaw no longer shows the sway once the actuators hold the car straight, while the trailer may still be swinging.
- **If a beam breaks**, the pin goes to FAULT and the function carries on without it: the deceleration is capped at 2 m/s², and the message reads "Trailer stability: hitch force sensor fault - limited function".

### Sway stages

| Stage | Entered when | What it does | DSC lamp |
|---|---|---|---|
| 1 (silent) | two valid half-waves of at least 1.5 °/s; with a trailer also when four half-waves grow steadily or three barely decay | rear-steer share 0.30° per °/s (at most 1.0°); drive torque held; no recuperation, no charging load; engine start/stop and gear frozen, no new sailing | no |
| 2 | three valid half-waves of at least 2.0 °/s, or a nearly undamped swing (at least 0.7 of the amplitude left after a period), or growth despite the rear-steer share, or one strong half-wave (3.0 °/s with 600 N lateral force) | wheel torque 0 (the e-machine cancels the engine's drag); one front wheel braked against the swing, 1 kNm per °/s above 0.5 °/s, at most 3 kNm, with its own slip limiter (5-8 %); rear-steer share 0.18° per °/s | yes |
| 3 | in stage 2, after at least two more half-waves, one of 3.0 °/s; or one of 5.0 °/s with an answering half-wave of 2.0 °/s; or a persistent or self-growing swing; or a trailer that does not decay | in addition the whole combination decelerates at 2.5 m/s² (jerk 10 m/s³) through the car's brake signal; "Reduce speed" | yes |

- **Leaving:** stages 1 and 2 end after 1.5 s without sway above 1.0 °/s. Stage 3 holds until the amplitude is below 1.5 °/s and the speed is 10 km/h (15 for a persistent swing) below the entry speed, at most 8 s. Below 40 km/h everything ends.
- **Why one front wheel:** a yaw error to the right brakes the front left wheel, which turns the car against the swing without slowing it much. That brake bypasses the ABS, so it has its own slip limiter, and it pauses whenever the stock DSC or traction control brakes.
- **Why through the brake signal:** the VCU takes the larger of my pedal and the function's request as the car's brake signal. The trailer's own brakes copy that signal through the coupling ([chapter 9a](9a-Towing-self-leveling-trailer-mode-and-trailer-braking)), and the brake lights come on. A push limiter backs the deceleration off when the drawbar pushes harder than 1200 N or 8 % of the trailer's weight, and the cruise control is switched off at the start of every brake stage ("Trailer stability: cruise control off").
- **After a stage 3** the recommended speed drops to the entry speed minus 15 km/h for 10 minutes. The function does not hold the car there; it only decelerates while it sees sway (in stage 2 by an extra 1.0 m/s² while the car is above that speed).
- **A watchdog** turns 20 s in stage 2 or 3 into a stage 3 if the trailer is still swinging, or otherwise suspends the function for 60 s.
- **Deliberately left alone:** a small swing below every threshold that dies by itself. I did not want a permanent damping stage that works all the time.

The rear-steer share only goes out in R-STEER ON + DSC and after a positive direction check of the rear steering ([chapter 8b](8b-Chassis-active-rear-axle-steering)). It leads the request by 0.12 s for the actuator's lag. A sign check compares the measured share with the delayed request; if they disagree, the share is off until the next reset ("Trailer stability: limited function"), and brakes and torque carry on. In ON NO DSC the rear wheels go straight during the brake stages; with OFF or without the part the function uses brakes and torque only. Stages 2, 3 and K2 report themselves to the game's stability control as an intervention, so the DSC lamp lights, the shift logic holds its upshift and the rear steering knows the car belongs to the stability control.

### Corner pre-braking K1 / K2 (DSC only)

From the steering the function predicts the lateral acceleration the bend will bring: the steady-state value through a first-order response of 0.5 s, plus a look-ahead of 0.5 s of steering rate while the steering winds on steadily for at least 0.3 s (capped at 1.5 times the current angle). The measured lateral acceleration is the floor (up to 1.7 times the steady-state value), and nothing predicts more than 9.5 m/s².

The prediction is compared with a budget: 5.0 m/s² × a mass factor (0.9 while the trailer mass is unknown, falling from 1.0 to 0.85 as the trailer approaches the car's own mass) × 0.7 for 60 s after real slip on a slippery road × 1.2 without a trailer. That is 6.0 m/s² solo in trailer mode, 4.5 with a trailer of unknown mass, about 4.9 with the caravan and 4.25 with a 2.9-tonne trailer.

- **K1** above 0.9 of the budget: drive torque held, engine start, sailing and gear frozen. Silent.
- **K2** above the budget: wheel torque 0 and a deceleration of 2.5 m/s² plus 2 × the excess, at most 3.0 m/s², jerk 10 m/s³. DSC lamp.
- **Back** from K2 to K1 below 0.85 of the budget, from K1 to nothing below 0.8 for 0.5 s or as soon as the steering unwinds. Once the bend has settled, the measured lateral acceleration decides, not the model.

The look-ahead is there because a trailer has to be braked before its side force builds. In the offline model at 90 km/h, a steering ramp to 1.90° within 1 s gets K2 0.38 s after the steering starts and ends at about 17° of articulation; without the function the trailer jack-knifes. My rule for the calibration: K2 within 0.45 s of the steering onset.

### Estimators

- **Trailer mass** from acceleration steps: the jump in drawbar force divided by the jump in measured acceleration between two quiet 0.6-s windows 0.8 s apart, at nearly the same speed (within 4 km/h) and with at least 0.8 m/s² difference. Rolling and air resistance and the grade cancel out. It is published after two such steps (lifting off, pressing the throttle). In game it read 2963 kg for a 2931 kg trailer and the caravan within −2.2 to +1.1 %. Until then the screen says LEARNING.
- **Tongue load** from the vertical force in quiet phases: OK, LOW (below 25 kg or 4 % of the mass) or TAIL-HEAVY (below 0). LOW or TAIL-HEAVY lowers the thresholds by 20 % and the recommended speed to 80 km/h. Measured in game: 179-191 kg for the caravan, −172 kg for the tail-heavy box trailer.
- **The combination's characteristic speed** is learned in steady bends and refines the yaw reference.

A new trailer resets all of it; the same trailer coupled again within 5 s after R keeps it.

### The trailer page

While trailer mode is on or a trailer is coupled, the centre screen's ENERGY view switches to the trailer page by itself (only on cars with the function); the TRAILER view pins it ([chapter 11b](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls)). Header TRAILER / STABILITY ASSIST. On the left: car and trailer (the trailer dashed when none is coupled), a force arrow under the hitch for pull or push, and a round speed sign with the recommended maximum, below it REDUCE SPEED (blinking in stage 3 and K2, steady when I am too fast) or RECOMMENDED MAX SPEED. On the right:

| Line | Shows |
|---|---|
| STABILITY | READY, STANDBY, ACTIVE, DSC OFF, SUSPENDED, UNAVAILABLE, FAULT or OFF; "OFF (TRAILER MODE)" in amber with a trailer coupled and trailer mode off |
| SWAY | bar of the sway amplitude, blinking from stage 2 |
| DRAWBAR | PULL / PUSH in kN; "--" below about 5 km/h, because at a standstill the hitch only measures the coupling's preload |
| TONGUE LOAD | kg, LOW or TAIL-HEAVY |
| TRAILER MASS | "EST. 1060 kg" or LEARNING |
| REAR STEER | NOT FITTED, OFF, ON + DSC or ON NO DSC, "· TRAILER" with the trailer map |
| LEVEL | the self-leveling state |

Units follow the game settings (kN or lbf, kg or lb, km/h or mph). The HUD's trailer chip reads TSA (amber in stage 1 and K1, red with the DSC lamp) or TSA FAULT. Messages: "Trailer stability: reduce speed", "... cruise control off", "... limited function", "... hitch force sensor fault - limited function" and "... fault - function off", at most one per frame and "reduce speed" at most every 20 s.

### What I retuned after my own test drive

With a 1.1.0 pre-release I drove the Hauling model with a 2.9-tonne cargo trailer full of planks (2931 kg) for 16 minutes on a motorway loop, steering with a gamepad. It felt stable overall, but the DSC in trailer mode **held on too long and was a bit too sensitive**. The log of that drive counted 95 corner episodes (89 with K2) and 9 sway episodes, 6 of them up to stage 3 and 4 braked all the way down to 45 km/h; torque was being held or cut for 23 % of the driving time, and the DSC lamp was lit for about 27 %. Eleven corrections came out of it:

| # | What was wrong | What it does now |
|---|---|---|
| 1 | The slippery-road memory (budget × 0.7) fired on almost every full-throttle kickdown: a raw traction-control flag was enough, and its fixed 4 m/s² friction threshold never held with a 5-tonne combination. It was active in 92 % of the corner transitions. | Only after 0.3 s of real wheel slip (at least 6 %) from 20 km/h, with the car's own tyres using less than 4 m/s² |
| 2 | Steering corrections kept stage 2 and 3 alive, and the time spent in earlier stages cascaded into one stage 3 after another | Only validated sway half-waves hold a stage; that time counts per episode; a persistent swing needs real sway at stage-2 level |
| 3 | The look-ahead lifted the prediction in one step and left it there; gamepad flicks predicted up to 41.7 m/s² | Look-ahead only while the steering winds on, plus 0.1 s; prediction capped at 9.5 m/s² |
| 4 | After a K2, K1 held the drive torque at 0 Nm | K1 returns to the torque before the K2 and ends as soon as the steering unwinds |
| 5 | Every intervention left the DSC lamp on for 1.0 s, and every K2 raised "Reduce speed" | 0.3 s lamp tail for the trailer function; "Reduce speed" only for a real K2 (refined in 8) |
| 6 | The mass estimate drifted, because the trailer's rolling resistance rises with speed | Mass from acceleration steps (above) |
| 7 | K1 ended while the bend was still building, and a second look-ahead in the same turn-in went straight back to K2 | K1 holds while the steady-state value is still above its exit level; one look-ahead per turn-in |
| 8 | "Reduce speed" on short turn-in jabs | Only when the bend itself, without the look-ahead, holds K2 for 0.45 s or reaches 1.05 times the budget |
| 9 | The function read the longitudinal acceleration as the lateral one (a sensor axis mix-up that the offline test bench shared) | Correct axis; the measured floor and the learning of the characteristic speed work now |
| 10 | In a settled bend K2 and K1 ended on the model, not on the measured lateral acceleration; the floor cap of 1.5 kept the 2.9-tonne trailer out of K2 in a bend that was really too fast | Settled bend: the measured lateral acceleration decides; cap 1.7 |
| 11 | After a late K2 in a long bend, K1 gave back only the torque from the turn-in (87 Nm instead of 400 requested) | The cap is reset at every K2; in a settled K1 it rises at 150 Nm/s towards my request while the combination is still losing speed |

I measured corrections 1-6, and then 1-9, with the same scripted manoeuvres before and after (caravan and the 2.9-tonne trailer, identical steering inputs): the slippery-road memory fired 12 times before and never after; K2 per turn-in fell from 0.44-0.87 s to 0.25-0.31 s and the speed lost over all runs from 63.5 to 32.3 km/h; after unwinding, K1 ended 0.35-0.37 s instead of 0.73-0.84 s after the steering started back; the lamp tail fell from 1.0 to 0.3 s; "Reduce speed" messages went from 9 to 5 to 2, only in bends really above the budget; real sway was damped exactly as before (stage 2, calm after 2.8 s, −5 km/h, 1.4-1.6° of articulation). Corrections 10 and 11 came out of that final run; they are checked offline and in the automated tests on BeamNG.drive 0.40.3, not yet on a long drive.

What is left of "too sensitive" is a short K2 on every brisk turn-in, 0.27-0.33 s with a lamp of 0.7-0.8 s. It is the price of braking early enough when a bend really is too fast, and I keep it for now.

<details><summary>What it achieves in game, and where physics ends</summary>

- **Caravan at 125 km/h on the 35d Performance xAllrad** (no rear steering, brakes and torque only): stage 3, 124 → 94 km/h, articulation below 1° after 6.7 s. Without the function the same caravan settles into a steady ±8° swing.
- **Tail-heavy box trailer at 80-94 km/h:** damped; the worst case was 13.2° at 94 km/h with R-STEER OFF. At 80 km/h the rear-steer share keeps it in stage 2 (−9 km/h); without it, stage 3 is needed (−25 km/h). Even the rear-steer feed-forward on its own calms the combination noticeably.
- **Corner:** K2 0.26-0.30 s after the steering starts; the prediction matched the real lateral acceleration within 0.92-1.09 in steady bends.
- **No false alarms** on lane changes of 0.5 and 0.7° at 80-120 km/h.
- **Physical limit:** a tail-heavy trailer without rear steering can only be held by the brakes up to about 107 km/h in the offline model; above that it jack-knifes despite stage 3 at the push-limited maximum. Production systems have the same limit: no stability function makes up for a wrongly loaded trailer. The function shows TAIL-HEAVY and recommends 80 km/h. With R-STEER ON + DSC the same trailer stays below 10° at 110 and 120 km/h offline.

</details>

### Using and tuning it

1. Fit either hitch, or take a Hauling model (40e or 35d), which has the HD hitch, the trunk compressor and the rear-axle steering. The Plus models have the HD hitch too.
2. Couple the trailer with `L`. Trailer mode switches on, the centre screen shows the trailer page, and the function is armed from 55 km/h.
3. Drive. Stage 1 and K1 are silent; a lit DSC lamp means a brake stage.

There are no sliders. Modders find the calibration in the calibration section of the two hitch parts; the hidden variable `$etk854_tsa_enable` only exists for development. An automated test runs the whole chain with the stock caravan.

**Known limits:**

- Built for centre-axle trailers on the ball. Multi-part pintle combinations such as the dolly are not tuned.
- The trailer is braked only through the car's brake signal, as with every stock trailer; there is no separate trailer-brake control.
- The trailer mass needs two throttle steps after every reload; until then the corner budget uses the cautious factor.
- Still to be checked in game: a positive trigger of the slippery-road memory, a persistent swing with real steering corrections, gamepad and keyboard at low frame rates, and corrections 10 and 11.

---

[← 9b. Towing: tow hitches, workshop cargo and trailer air supply](9b-Towing-tow-hitches-workshop-cargo-and-trailer-air-supply) · [10a. Cooling: the uprated package and its PWM fan →](10a-Cooling-the-uprated-package-and-its-PWM-fan)
