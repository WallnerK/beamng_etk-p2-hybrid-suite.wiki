# 3b. Engine start without a jolt: torque coordinator, fill loop and switching off

Part a was the choreography. This part covers what makes it invisible, and how the engine leaves again: one place that shapes all drive torque, a fast loop in the e-machine that cancels clutch torque, a properly damped clutch, and a switch-off as smooth as the start.

### The torque coordinator

The old code had no torque limiter. Every step in the torque ceiling (a gear change means a new curve lookup) and every flip between "e-machine first" and "engine first" went straight to the throttles. The engine throttle was demand divided by maximum torque, which over-delivered by up to three times at part load because of the stock throttle map.

Now exactly one place shapes the drive torque. The total rises and falls with a limited rate and jerk and reaches its target without overshoot. Behind that total the coordinator splits the work and gives the engine exactly the throttle for its share, through a numerical inverse of the stock engine torque model (curve, boost, throttle map, friction). The pedal means torque.

| Mode | Rise | Fall | Fall, pedal released | Jerk |
|---|---|---|---|---|
| COMFORT | 1100 x (1 + 1.2 S) Nm/s | 1800 Nm/s | 6000 Nm/s | 10000 x (1 + 1.2 S) Nm/s² |
| ECO PRO | 750 x (1 + 0.8 S) Nm/s | 1500 Nm/s | 5000 Nm/s | 6000 x (1 + 0.8 S) Nm/s² |
| SPORT | 3500 Nm/s | 4000 Nm/s | 8000 Nm/s | 40000 Nm/s² |

S is the sportiness index (0-1). In COMFORT, 0 to 680 Nm takes ~0.75 s when you drive calmly and ~0.4 s when you drive hard; a held kickdown rises at no less than 2500 Nm/s. Below 25 Nm the rise slows further to take up driveline lash gently.

On lift-off the engine follows the ramp down and cuts fuel only once the total is gone. Before that fix a 40e tip-out at 68 km/h dropped the shaft torque from 471 to 187 Nm within 0.1 s; after it the torque came down in even steps.

That ramp turned out to be too gentle. On my own drives the car kept accelerating after I had lifted. From full torque the normal fall rate took 0.3-0.65 s, and a lift in the middle of a build-up let the torque rise for another 0.1-0.4 s. Since 1.2.0 a request below the current torque ends the rise at once, and a released pedal (2 % or less) has its own fast ramp. From 950 Nm the torque is gone after a calculated 0.18 s in COMFORT, 0.22 s in ECO PRO and 0.13 s in SPORT, instead of 0.63, 0.80 and 0.30 s. In the game it was gone after 0.12-0.22 s in all nine test cases. Easing off only partly still uses the normal ramp. The second half of that complaint, the push during the upshift that follows, is in [chapter 6b](6b-8-speed-shift-program-shift-quality-kickdown-and-the-hybrid-in-the-loop).

With the engine coupled on the overrun, its drag is subtracted from the recuperation, so coasting feels the same whether the K0 is closed or not.

How the coordinator splits the total between engine and e-machine in each Driving Experience is described in [chapter 2b](2b-Operating-strategy-EV-modes-torque-split-creep-and-consumption); in COMFORT the engine's share rises at 400 x (1 + 1.5 S) Nm/s.

### The fill loop

Clutch torque while cranking and engaging changes within milliseconds; corrected at frame rate (30-60 Hz) it would slip through as dips. But the e-machine sits directly behind the clutch, and the game computes the clutch torque earlier in the same physics tick. So the e-machine reads it and cancels it at once, 2000 times a second, the job a production hybrid's motor controller does on its fast loop.

Each tick it compares the engine torque the coordinator expects with the torque actually arriving: clutch torque while the K0 slips, combustion torque once it is locked. The difference goes on top of its own output. During a crank the expected value is zero, hence the +91 Nm against -90 Nm in the sample in part a; during the blend the fill covers the turbo lag. It is a pure cancellation with a gain of at most 1, not a feedback loop on slip, so it cannot destabilise the driveline.

<details><summary>Fill limits and gates</summary>

- Positive fill is limited to the free e-machine torque and scaled down by traction control, so traction control always wins. Negative fill is limited to 120 Nm, less where the recuperation power limit bites.
- Off in N/P, during the standstill engage, during a DSC intervention and in charging mode; once locked, also on the overrun.

</details>

### The clutch itself

The K0 is the game's stock friction clutch with a generous slip rating ([chapter 1a](1a-P2-hybrid-drivetrain-layout-and-hardware)), so its feel comes from the damping, and that needed work. With the stiffness required here, the stock damping left an engine-to-shaft mode at ~65 Hz with ~0.2 % damping: a ±1150 Nm limit cycle at idle and ±150 Nm of ringing at cruise. Raising the damping parameter from the stock 0.15 to 11 does the job of a dual-mass flywheel; the 95th-percentile shaft-torque deviation in the smooth-start test fell from 33-36 Nm to 3.4-4.4 Nm.

### Switching the engine off

Real disconnect-clutch hybrids open the clutch under zero torque and cut fuel only after decoupling. Here too: the engine's torque fades out (0.60 s in COMFORT, 0.50 s in ECO PRO, 0.30 s in SPORT, at once if you have already lifted), the K0 opens in about 0.33 s (0.2 s in SPORT and on a hard switch-off such as a stop, MAX EV or sailing) while the fill cancels its drag, and only then is the ignition cut. That order held in every stop of the latest suites.

*When* it switches off is the strategy's call ([chapter 2a](2a-Operating-strategy-two-mode-axes-engine-start-and-stop)): promptly after calm driving, a decoupled idle of up to 20 s (ready for an instant REFIRE) after a genuinely sporty stretch in COMFORT or SPORT, and never a decoupled idle in ECO PRO, which would burn about 0.9 l/h for nothing. Two findings shaped it: a hold spent coupled in fuel cut adds engine braking on top of the recuperation level (LOW: 1.01 m/s² instead of 0.50), and my own complaint that the engine "often keeps idling even though it is decoupled". The sequencer adds rules of its own:

- After a brisk stretch, or above 90 km/h in COMFORT / 100 km/h in ECO PRO, short lifts keep the engine coupled (up to 1.2 s, ECO PRO 0.8 s; above those speeds 2 s / 1.5 s), so pumping the pedal does not cycle the clutch. After calm driving below those speeds the engine is released as soon as you lift.
- The engine stays while the e-machine could not carry the load (demand above 95 % of its cap), so you never lose drive.
- Standstill, creeping below 8 km/h, MAX EV, sailing and key-off switch off without a hold. A stall cuts the ignition at once; an engine started behind the system's back (with the key, say) is cut after 0.25 s.

### Using and tuning it

Nothing to set: the Driving Experience picks the torque rates and the stop behaviour, your driving style moves the sportiness index. The HUD chip reads ICE IDLE during the decoupled run-on. Modders can change every sequencer constant live from the console (not persistent); expected engine torque, fill, K0 and shaft torque are published as electrics values.

### What changed during development

- **Sequencer, coordinator and fill loop** arrived together, replacing the one-frame start and the e-machine-first/engine-first switch: the 382 Nm hole became a 53 Nm dip, the peak torque rate fell from 8528 to 776 Nm/s (different runs, so read them as orders of magnitude).
- **The stop logic** went from "2 s since the last transition" (engine off 50 ms after a lift, even after hard driving) to a sportiness-scaled hold, then to spending that hold decoupled (LOW coasting fell to 0.74 m/s² including rolling and air resistance).
- **Test drives:** the first round added the lift rule and the decoupled idle only when really sporty; the second capped the coupled hold at speed at 2 s after a single kickdown had kept the engine coupled for about 12 s; the third took the decoupled idle out of ECO PRO ([chapter 2a](2a-Operating-strategy-two-mode-axes-engine-start-and-stop)).
- **Test drives, round 3, brake and throttle together:** with the car held on the brake and the throttle pressed, a starter start let it creep at 2.75 km/h; there the rev-match now never runs ahead of the shaft. Offline the converter load peak fell from 2.56 x to 1.00 x its limit; the in-game re-check is pending.
- **1.2.0:** own torque ramp for a released pedal (above).

**Known limits:**

- A K0 start needs a rolling car and a spare e-machine. 40e tip-ins to 60-65 % pedal start via the starter after ~1.0-1.15 s, because the e-machine is saturated by then; a 35d Performance kickdown out of brisk electric driving can fall back to the starter too. No jolt, just a later engine.
- A kickdown out of EV must first rev the engine to 4000-5000 rpm: the clutch locks after about 0.9-1.0 s with a K0 start and about 1.1 s with the starter, and until then only the e-machine drives. With no spare torque to fill, the crank briefly lowers the shaft torque.
- Many K0 starts in quick succession can exhaust the 60 kJ heat estimate (an estimate, not a clutch temperature model), and the starter takes over.
- In ECO PRO the engine never idles decoupled: it is released right after a lift (after a brisk stretch at the latest 0.8 s later, above 100 km/h after 1.5 s), so accelerating again once it has spun down needs a new start (K0 or starter) instead of a REFIRE.
- A cold engine keeps the stock throttle-kill window and cranks longer.

---

[← 3a. Engine start without a jolt: the start sequence](3a-Engine-start-without-a-jolt-the-start-sequence) · [4a. Sailing and recuperation: sailing and the four levels →](4a-Sailing-and-recuperation-sailing-and-the-four-levels)
