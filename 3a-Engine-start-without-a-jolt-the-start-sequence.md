# 3a. Engine start without a jolt: the start sequence

You are rolling along electrically at 50 km/h, the rev counter shows READY. You press harder. A moment later the engine is running and pulling, and the only clues are the sound, the needle and a HUD chip flicking through ICE CRANK, SYNC, ENGAGE and BLEND. No shove, no hesitation, no torque hole. I wanted the engine to join the way a good automatic changes gear: you hear it, you see it, but the seat never tells you.

In BeamNG this turned out to be the hardest part of the whole mod.

![Two time-aligned charts on a dark background. Left, "Engine start: OFF to ON": a phase bar EV, CRANK 266 ms, SYNC 377 ms, ENGAGE 208 ms, BLEND 803 ms, ON from 1.65 s, above three stacked plots. Speed: engine speed (orange) rises from 0, fires at 239 ms and 781 rpm, and reaches the flat 1545 rpm gearbox input speed (grey) at ENGAGE, where it is 30 rpm higher. K0 capacity (light blue): it ramps to 89 Nm during CRANK, is 0 in SYNC, and closes to the 1150 Nm lock torque during ENGAGE (dashed, schematic). Torque: the e-machine (blue) jumps to 192 Nm during CRANK, which is about 100 Nm of drive plus 91 Nm of fill, while the K0 drags −90 Nm to spin the engine. During BLEND the engine torque (orange) rises from 0 to about 100 Nm as the e-machine falls to 0. The total drive torque (pale band) stays flat at 95–100 Nm next to the dashed command. Right, "Shut-down": phases ON, RELEASE (TORQUE) 647 ms, RELEASE (OPEN) 331 ms and OFF at 74 km/h. The engine torque falls from 69 to 0 Nm as the e-machine rises to 67 Nm, total about 66 Nm. The K0 stays locked and then opens at 3/s, and the ignition is cut only after the K0 is open, at 978 ms. Five cards at the bottom explain each phase and give the medians of the test runs.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-ice-start.png)

*A measured rolling engine start in COMFORT. The e-machine cranks the engine through the slipping K0 (266 ms). The engine is then rev-matched with the clutch open (377 ms), and the K0 closes with −1 rpm slip at the bite (208 ms). Finally the torque is handed over in 803 ms, and the drive torque stays within 6.2 Nm of the command throughout. The shut-down runs the same steps backwards, and the ignition is cut only after the K0 is open.*

### The idea

My requirement fits in one sentence: the engine must match its speed to the gearbox input shaft *before* the clutch closes onto the driveline. Production plug-in hybrids with a disconnect clutch (the K0) between engine and e-machine work exactly like that: crank with the e-machine through the slipping clutch, rev-match with the clutch open, close it, then hand over the torque. The stock ETK 800 never has this problem; its engine is started once and stays connected.

The first version of the mod did all of it in one frame: starter cranks, K0 closes onto a stopped engine, torque request jumps to an engine that is not running yet. The game's clutch model did what a real clutch does: its slip damping braked the whole driveline. A jolt, then a torque hole of up to 382 Nm.

The replacement is a state machine, the *sequencer*. One module owns every actuator involved (K0, ignition, starter, the engine's idle governor), every state has a time limit and a fallback so a start can never hang, and the time-critical part, cancelling clutch torque, runs inside the e-machine at physics rate (part b). The price is time: a start takes longer than slamming the clutch shut. The benefit: you cannot feel it.

### One start in four steps

1. **CRANK** - the engine is turned over, normally by the e-machine through the slightly slipping K0. The torque this costs is added back at the shaft.
2. **SYNC** - the K0 is fully open again, and the engine is revved to gearbox input speed plus 30 rpm (50 rpm in SPORT or on a kickdown), so it pushes rather than drags when the clutch bites. The rev-match borrows the stock idle governor as its actuator, and unless you kick down, the gearbox holds its gear for up to 1.2 s.
3. **ENGAGE** - the K0 closes in 0.15-0.25 s (about 0.5 s at a standstill) while the engine is held at zero net torque. Speed difference when the clutch starts to carry: a median of 5 rpm (40e) and 7 rpm (35d) over 118 test starts.
4. **BLEND** - the engine's share fades in along a smooth S-curve while the e-machine gives exactly that amount back: 0.80 s in COMFORT, 1.00 s in ECO PRO, 0.25 s in SPORT, 0.20 s on a kickdown. Then the state is **ON**.

An accelerating shaft never settles, so SYNC has a budget of 0.40-0.70 s plus an allowance for the rev-up. After that the clutch closes with a small, controlled slip of up to 400 rpm instead of waiting. In the latest test suites that happened in 13 of 118 starts.

The blend adapts, too. With the e-machine saturated (you ask for more than it can give), every millisecond of blend is lost acceleration, so the kickdown rate applies. With traction control trimming the driven axle it takes at least 0.9 s, because the engine's torque trim works through the turbo and is too slow to catch a 400 Nm step on an axle at its slip limit.

### Three ways to get the engine turning

| Path | Used when |
|---|---|
| K0 start | rolling with a gear in, e-machine has torque to spare |
| Starter | standstill, P/N, gearbox input below 900 / 950 rpm (petrol / diesel), e-machine at its limit |
| REFIRE | engine still turning (decoupled idle, spinning down): ignition only |

None of them is meant to be felt: the K0 start cancels its crank torque, and with the starter the K0 simply stays open. The **K0 start** is the normal rolling start, like the warm restart of production P2 hybrids. It needs the crank torque free on top of what the e-machine already delivers (85-114 Nm on the 40e, 90-133 Nm on the 35d by profile, plus a 30 Nm margin). That torque is withheld from the driver from the first crank frame, so a rising pedal pauses the torque build-up for ~0.2 s instead of stealing the crank torque and aborting the start.

**No starter noise.** In a car like this the e-machine starts the engine, and the sound of a 12 V starter does not fit. Since 1.2.0 the starter path is silent and no longer dims the lights. You hear the starter only when it really is the fallback: when a failed start is repeated, when the e-machine or its battery cannot help, with an engine block colder than −10 °C, or when you use the starter yourself.

**Out of slow corners.** The start follows the gear choice, and that went wrong in one everyday situation. Rolling electrically through a bend at 22-27 km/h in COMFORT and pressing the pedal, about every third start made the gearbox shift down and up again 0.3-0.7 s later, often in the middle of SYNC. The diesel then ran about 450 rpm above its target speed and engaged only after 1.2-1.9 s. Since 1.2.0 the gearbox waits until the request is 0.2 s old before it shifts down for the start, and the engine gets no fuel while it is above the target speed. In 24 starts in the game with the 35d Perf. xAllrad Offroad the hunting was gone and the engine was coupled after 0.66-0.86 s. Two seconds after the pedal the car did 48-50 km/h instead of 35-44.

A sample from the test suite, 40e at 101 km/h in 8th: the clutch drags the engine with -90 Nm, the e-machine adds +91 Nm, and the shaft sees 100 Nm against 102 Nm commanded. During the blend the engine went 3 → 25 → 59 → 94 Nm, the e-machine 91 → 63 → 27 → 1 Nm, and the shaft stayed at 96-99 Nm.

<details><summary>K0 start and SYNC in numbers</summary>

- K0 start only with a gear in, no upshift running (a normal request waits up to 0.5 s), no EV lockout and a K0 heat estimate below 60 kJ; otherwise the starter, with the reason in the log.
- Crank torque 70-220 Nm (inertia x target acceleration + drag). "Fired" = 90 % of idle speed for 0.05 s *and* able to combust; speed alone proves nothing while the clutch drags the engine. The K0 then opens completely before SYNC.
- Abort to the starter below 70 Nm free torque, after 0.6-1.0 s of cranking, or above 15 kJ slip energy (measured 1.7-4.9 kJ per start).
- SYNC target = shaft + 0.08 s x shaft acceleration + offset, capped at max rpm - 500. Matched = within 60-120 rpm for 0.03-0.08 s. The governor lets go at 30 % clutch ratio; lock = slip within 30 rpm for 0.04 s, then the clutch hardens at once, so there is no torque step.
- At standstill or in P/N the clutch closes onto a shaft below idle, the one case without torque cancellation (slip at the bite up to about 65 rpm).

</details>

<details><summary>12 V starter: warm restart, a stock bug, retries</summary>

- The stock engine kills the throttle after the starter engages (0.5 s by default, longer when cold). A warm hybrid engine fires on the first compressions, so from 40 °C block temperature the window is cut to 0.25 s (the four-cylinder used to need 583 ms).
- A crank withdrawn inside that window left the stock throttle-kill coefficient stuck at zero, and the engine could never fire on a later K0 start. The sequencer re-arms it every time.
- The AI and the arcade gearbox would crank any stopped engine on throttle; the starter stays locked except while the sequencer uses it, even with the AI driving.
- Two retries 0.4 s apart, then "Engine start failed" and the car drives on electrically (5 s lockout, 30 s after three faults in a minute).

</details>

### Using and tuning it

No key, no slider. The sequencer follows the pedal, the Driving Experience (which picks the start profile) and the EV mode; MAX EV keeps the engine off unless the battery needs protecting. COMFORT slides toward the kickdown profile as the sportiness index rises ([chapter 2a](2a-Operating-strategy-two-mode-axes-engine-start-and-stop)). The HUD chip shows the step, and the energy-flow node reads START from firing until the torque hand-over is complete. Every start is logged with all phase times.

Measured in the first test suites for v1.0.0 (medians, 40e / 35d, warm engine):

| Start | Fires | K0 locked | Hand-over done |
|---|---|---|---|
| K0, COMFORT | 0.24 / 0.28 s | 0.87 / 0.89 s | 1.67 / 1.69 s |
| K0, kickdown | 0.14 / 0.18 s | 1.00 / 0.89 s | 1.20 / 1.09 s |
| REFIRE | at once | 0.55 / 0.43 s | 0.88 / 0.86 s |
| Starter, rolling | 0.34 / 0.36 s | 0.89 / 0.86 s | 1.40 / 1.44 s |
| Starter, standstill | 0.34 / 0.36 s | 1.08 / 1.02 s | 1.51 / 1.39 s |

Rolling starter starts often happen because the e-machine is already saturated, which shortens the blend.

### What changed during development

- **First in-game test:** a start while accelerating left the K0 open for about 10 s, because SYNC never converged and the gearbox shifted underneath it. SYNC budget, slip engage and gear hold fixed it: K0 locked 1.15 s after the request.
- **A heat estimate that lied:** it counted the elastic wind-up of the closed clutch as heat, read 130 kJ while parked and silently sent every K0 start to the starter.
- **0 out of 47:** a sweep over all seven configs still showed no K0 start. The free torque was checked against the demand, which exceeds the e-machine whenever the engine is wanted; checked against delivered torque, the same sweep showed 22 K0 starts and 5 REFIREs.
- **Test drives, round 1:** the traction-aware blend. The fast blend had pushed wheel slip from 0.06 to 0.27 within 0.15 s.
- **1.2.0:** silent starts and the fix for slow corners (above). When the gearbox really has to shift down for the start, the diesel still revs to about 3000 rpm as it engages, as before.

![HUD status chips row](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-chips.jpg)

*Status chips: shift program with gear, xAllrad AWD / 2WD, rear LSD lock, trailer mode and engine start*

---

[← 2b. Operating strategy: EV modes, torque split, creep and consumption](2b-Operating-strategy-EV-modes-torque-split-creep-and-consumption) · [3b. Engine start without a jolt: torque coordinator, fill loop and switching off →](3b-Engine-start-without-a-jolt-torque-coordinator-fill-loop-and-switching-off)
