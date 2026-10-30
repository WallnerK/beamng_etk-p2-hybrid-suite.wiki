# 12b. Under the hood: data interface, robustness and testing

Three things you never notice while driving: the data layer every display reads, the safety net under the software, and the test rig behind it.

### Data interface

The HUD and the centre screen only read the published channels; the Actions app calls the controllers' public functions, the cluster module also keeps traction control off an engine idling behind an open K0, and the QA suite uses test hooks (forced engine state, sportiness index, LSD override). The published channels keep the UI independent of the logic, make every state testable, and leave the door open for your own dashboards, telemetry or career apps.

The VCU and its helper controllers publish about 280 electrics channels named `etk854hybrid_*` (about 230 in 1.0.0); a UI app subscribes to the `electrics` stream like any other. Fast states (K0, start sequencer, pedal map) are written every frame, the display group at 20 Hz with frame-rate-independent smoothing (engine power 0.35 s, EV power 0.12 s).

<details><summary>Channel groups and controller API</summary>

**Channel groups:** energy and modes (`etk854hybrid_batterySoc`, `etk854hybrid_phase`, `etk854hybrid_deMode`, target SOC, boost stage); start sequencer (engage state, start type, policy reason); torque path (request, target, cap, split); recuperation; 8HP logic (program, gears, shift hint); launch control; creep; DSC, LSD and AWD; leveling, trailer and air; cooling; on-board computer; sound. New in 1.1.0: rear-axle steering (`etk854hybrid_rasSel` OFF / DSC / NODSC, `_rasState`, `_rasMode` NORMAL / SPORT / TRAILER, `_rasAngleDeg`, `_rasTargetDeg`, `_rasFfDeg`, `_rasFbDeg`, `_rasTsDeg`, `_rasFault`, `_rasLimit`, `_rasDirCheck`); trailer stability (`etk854hybrid_tsaState`, `_tsaStage` 0-3, `_tsaCorner` 0-2, `_tsaLamp`, `_tsaAmpDegS`, `_tsaAyPred`, `_tsaAyBudget`, `_tsaDrawbarN`, `_tsaHitchFx/Fy/Fz`, `_tsaMassKg` (−1 while learning), `_tsaTongueKg`, `_tsaTongueState`, `_tsaVRecKmh`, `_tsaReduceSpeed`, `_tsaLoadPin`, `_tsaFlags`); cockpit (`etk854hybrid_cdView`, `_cdMenu`, `_cdTab`, `_clusterViewSel`, `_clusterView`).

**VCU controller** `hybridControl`: `setDeMode` / `cycleDeMode` (Driving Experience), set and cycle functions for the EV mode, `setBatteryTargetSoc` / `adjustBatteryTargetSoc`, `setRegenLevel` / `cycleRegenLevel`, `setMode` / `cycleMode` (presets), `armLaunchControl`, `getSportIndex`, `getIceEngageState`, `pedalForTorque(Nm)`, and `setIcePolicyParam(key, value, mode)` for live, non-persistent tuning.

**Other controllers:** `etk854hybrid_awdMode` (`setMode('2WD')`, `toggle`), trailer mode (`setTrailerMode`, `toggleTrailerMode`), the LSD (`setOverride`, `setHoldEnabled`), the air compressor (`setEnabled`, `toggle`), the on-board computer (`resetTripComputer`). New in 1.1.0: `etk854hybrid_rearSteer` (`setMode('OFF' / 'DSC' / 'NODSC')`, `getMode`, `cycleMode`) and `etk854hybrid_cockpitPanel` (`menu`, `prev`, `next`, `press`, `back`, `setCentreView`, `cycleCentreView`, `setClusterView`, `cycleClusterView`). The trailer stability controller `etk854hybrid_trailerStab` offers `getState` and test hooks for development only; it takes no driver commands.

**Example:** `controller.getControllerSafe('hybridControl').setDeMode('SPORT')`. Almost every input action is just such a one-line call (the shift-program key runs a short inline script against the 8HP logic), so a keymap or another mod can do what the keys do.

</details>

It is not a versioned API: many channels are diagnostics and may change. Some internal identifiers predate the v1.0.0 naming and were kept on purpose, so configs and tools keep working.

### Built not to strand you

A repository mod runs on PCs I will never see, next to mods I have never tested. Whatever happens, the player must not end up with a car that won't drive.

- **Defensive loading.** Each submodule is loaded through a protected require. If one fails, the log says so and a do-nothing stub takes its place.
- **Failsafe drive.** If the failed module is the start sequencer or the torque coordinator, the VCU falls back to ignition on, K0 closed and the request split e-machine first under the system torque cap. The car drives with the engine running, without EV driving, sailing or start/stop, and launch control refuses to arm.
- **Init order.** BeamNG initialises vehicle controllers in hash order, not jbeam order. Adding the cluster part changed that order; the DSC hand-over ran before traction control was ready and aborted the whole VCU init. Cross-controller calls now wait for the first graphics frame, run protected, and retry every HUD tick until they succeed.
- **LuaJIT's 60-upvalue limit.** The per-frame function sat close to it, so BATTERY CONTROL and the HUD block moved out and constants live in grouped tables. Fork the VCU and this is the first wall you hit.
- **Reset (R)** behaves like restarting a production car: COMFORT, AUTO EV, recuperation MED, battery at its spawn charge. Your AWD/2WD choice and the learned ride height of the self-leveling are kept.
- **Damage.** The e-machine uses the game's part-condition system (wear, friction, failure), and in a heavy crash the battery can tear off its mounts. There is no electrical fault model.

### How it was built and tested

A hybrid controller has too many interacting states to tune by feel. I wanted every change proven in the game with telemetry, and every bug a driver found turned into a test so it cannot quietly come back. None of this tooling ships.

1. **Offline checks.** JSON/Lua prevalidation and LuaJIT harnesses that run the real Lua files outside the game. Round 3 passed these before it ever reached the game.
2. **Hot loop.** A separate dev-tools package (in-game HTTP dev server, live telemetry) reloads the mod in seconds instead of a restart and drives 57 scripted scenarios recorded at 10-60 Hz (most at 20 Hz), from kickdowns and shift tables to launch holds and 2WD donuts. More than 400 runs are on record, evaluated by analysis scripts.
3. **Sweep matrix.** The same 10-13 scenarios on all seven configurations, before and after a change.
4. **QA suite.** A controller inside the game, fitted only to dev configs; the suites run on RWD B58 and N57 rigs, and since 1.1.0 also on a RWD B58 rig with the rear-axle steering and on two 35d Performance xAllrad rigs with the HD hitch, with and without the rear-axle steering. It runs T1-T36 by itself, about 29 minutes per engine for T1-T34, and writes a score.
5. **My own test drives.** Three rounds of real drives. Round 1 was my drive in a 35d on West Coast USA: the engine started too eagerly and often kept idling while decoupled, the DSC lamp kept blinking, the gear display was wrong, and the radiator fan came on too early and could not be heard. Each point became a fix and a test.
6. **Release guard.** The build drops the QA rig, the QA controller, the test spawn rig, the dev configs and log files, and refuses to finish if a shipped file contains a dev-only string or a brand name. The zip keeps one fixed name for all updates: etk_p2_hybrid_suite.zip.

| Tests | What they check |
|---|---|
| T1-T13 | Core channels, EV driving, charging, sailing, MAX EV |
| T14-T15 | Launch control; e-machine sound still audible above 35 km/h |
| T16-T18 | Reverse, recuperation levels, traction on launch |
| T19-T21 | Engine start, engine hold, sportiness index |
| T22-T24 | 8HP logic: cruise rpm, kickdown latency, no shift during K0 engagement |
| T25-T28 | Cooling, self-leveling, trailer mode, AWD/2WD |
| T29-T34 | Round-2 shift strategy; EV creep, ECO PRO idle and pedal zone, LSD |
| T35 | Rear-axle steering: static toe, actuation and sign, low-speed circle, DSC interplay, ABS, modes, reset, fault, selector (skip-PASS without the part) |
| T36 | Trailer stability with the stock caravan: contract, coupling, quiet driving, stage chain 1-2-3, mode matrix, corner, disarm and reset (skip-PASS without a hitch) |

v0.9.0 and v0.9.1 each passed 28/28 on both engines. The round-3 code came back from its first suites at 28/34 (B58) and 29/34 (N57); some failures were real bugs, others test criteria the new behaviour had outgrown. After the final fixes the suites scored 34/34 on the B58 and 33/34 on the N57, where only the start-up of test T31 failed; with that fixed, T30 and T31 passed on a re-run. Test T14a measured 0-100 km/h with launch control at about 4.5 s for both the 40e and the 35d. For 1.1.0, T36 ran on its own on both hitch rigs, and its stage chain came out exactly as in the offline model (stages 1 / 2 / 3 at 1.65 / 2.14 / 3.14 s). Its corner part still expects a K1 sample before K2, which the look-ahead can skip; that criterion and a full T1-T36 run on the release branch are still open. The rear-axle steering and the trailer stability function also have offline harnesses that run the real Lua files in a closed loop with a car-and-trailer model.

### What the testing caught

- **The silent e-machine.** A sound sample name that does not exist in the game's archive left the e-machine mute, without a single error in the log. Since the pedestrian-warning sound gave way to the real e-machine sound, T15 demands the opposite of before: audible above 35 km/h.
- **Seven dead actions.** In v0.9.1 target charge (`Alt+PgUp` / `Alt+PgDn`), shift program (`Alt+G`), trailer mode (`Alt+T`), the xAllrad switch (`Alt+W`) and the unbound xAllrad AWD / 2WD actions did nothing: they were missing from the parts' list of enabled actions, and the QA key test only checked eight older actions (presets, recuperation, launch control). Fixed in v1.0.0.
- **A lagging display.** The HUD power readings updated at 20 Hz but smoothed with the frame time; at 200 fps the EV power still read 1.3 kW 1.5 s after the e-machine stopped. The filter now uses the HUD's own time step.
- **A wobbling diff.** At a held standstill the LSD's spring oscillated between the braked rear wheels, launch control read that as rolling and cut the engine. The LSD now opens while the car is held, so the HUD shows "LSD 0%" there, as intended.

---

[← 12a. Under the hood: tuning reference](12a-Under-the-hood-tuning-reference)
