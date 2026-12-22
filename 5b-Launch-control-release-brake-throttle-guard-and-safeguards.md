# 5b. Launch control: release, brake-throttle guard and safeguards

The second half is about letting go, and about all the ways of *not* launching: lifting, waiting, changing your mind. Its most useful by-product works in every mode: brake plus throttle at a standstill can no longer push the car through its brakes.

### The release

Release the brake (below 15 %) with the throttle still at 90 % or more and it fires: "LAUNCH!". In that same frame the generator load and the hold assist drop, and the e-machine delivers its full torque one frame (0.03 s) later. For 3 s the pedal map is bypassed and you get the full engine + e-machine envelope up to the system torque cap (680 Nm on the 40e). The shift logic holds 1st, allows only full-load upshifts and keeps the lock-up clutch open for the first second. Braking above 20 % or lifting below 20 % ends the window early.

Two hybrid pitfalls stood in the way of a clean step. The torque coordinator had been sitting at the small preload cap; ramping up from there would waste tenths of a second, and the SPORT split would first pull the engine back to its planned share, a boost dip right at the release. So the coordinator now starts from the engine torque already on the shaft (about 390 Nm on the 40e). And the inverse engine model read that boost-lagged torque at 1400 rpm as about 36 % throttle for exactly one frame at the release, so the throttle is now held at 1.0 for 0.3 s.

What it cannot do is invent traction. In the recorded 40e run DTC trimmed the e-machine to about 45 Nm in the first second. The real gain is a repeatable start from 0.0 km/h with the turbo already spooled, not a dramatically quicker sprint. Below 10 % charge the message reads "LAUNCH! (engine only)".

| Configuration | 0-100 km/h with launch control |
|---|---|
| 30e | 4.6 s |
| 40e | 4.5 s |
| 40e Performance | 4.2 s |
| 40e Performance xAllrad | 3.1 s |
| 35d | 4.5 s |
| 35d Performance | 4.3 s |
| 35d Performance xAllrad | 3.6 s |

*Smallgrid, SPORT + DTC; the rear-wheel-drive cars are traction-limited.*

The models added since then are not measured with launch control. The two Plus models reach 100 km/h in 3.0 s (40e) and 3.1 s (35d) without it, with full throttle from rest in SPORT.

### The brake-throttle guard, in every mode

Modern cars have a brake override: press the brake hard and the brake wins. Gamepad players overlap the triggers, and a P2 hybrid can put 680 Nm and more into a stalled converter, far more than BeamNG's brakes can hold. The guard reuses the capacity model with the brake torque you are actually pressing (no hold assist) and caps the converter torque at 75 % of what that holds. At full brake on a steel-braked six-cylinder that is about 150 Nm.

It engages in D, S or M below 1 km/h with at least 35 % brake and more than 30 % throttle, and the Actions app shows LC GUARD. The hard part was telling a deliberate two-pedal hold (capped at once) from the trigger cross-over of a normal gamepad start (never capped). The answer: watch the brake. Held or rising, the guard engages immediately (in the game within 0.01 s at full brake). While the brake is being released, the overlap has to last 0.2 s first. Scripted cross-overs of 0.15 s and 0.4 s never triggered it, and a guard of 0.5 s or less lets the torque snap straight back instead of ramping up from the cap.

The guard also covers the engine joining in: while it is active, the start sequencer never revs the engine ahead of the shaft, so a starting engine cannot flare the converter through the K0 clutch. It only works at a standstill: brake plus throttle while rolling is not capped.

### Safeguards

- **8 s of preload at most**, then "Launch Control aborted (hold time exceeded)". BeamNG has no converter heat model, so this is a deliberate limit. The brake + kickdown auto-arm needs the throttle below 20 % first (Alt+K or the LAUNCH button can re-arm at once), and the guard stays on while both pedals are pressed.
- **Lift below 80 %** for 0.2 s and it drops back to armed. Floor it again to re-preload.
- **Release the brake with less than 90 % throttle** and it is a normal start.
- **Armed but unused:** off after 60 s ("Launch Control off (timeout)"), above 5 km/h, or when you leave the forward gears, select MAX EV or change the Driving Experience.
- Every exit without a launch while the brakes are still held first unloads the engine through the generator (at most 0.8 s), so 300-400 Nm never land on them; releasing the brake with at least half throttle skips the unload and simply drives off.

### Keeping the other systems out of the way

To the other controllers a launch hold looks like a fault, so each one is told:

- Self-leveling freezes until 2 s afterwards; otherwise it would read the squat as load and pump the rear up by about 30 mm during an 8 s hold.
- EV creep is cut.
- The rear limited-slip differential opens while the car is held (the HUD then shows "LSD 0%", as intended; [chapter 7b](7b-Driving-dynamics-limited-slip-differential-and-xAllrad)). Locked between two braked wheels, it rang, and the anti-creep read that as rolling. It ramps back in after the release.
- On xAllrad cars the front axle is not driven at a standstill, so it holds the car through the road, which the capacity model counts.

### Using and tuning it

- Tuning > Hybrid System > Launch Control: "Launch Control: E-Machine as Load (0 = Off, 1 = On, 2 = Gasoline Only)", default 1. With 0 you get the engine-only preload and little boost.
- For modders: the jbeam controller arguments launchMargin (0.75, range 0.40-0.90), launchAutoArm, launchBrakeGuard and launchBrakeAssist set the margin and switch auto-arm, the guard and the hold assist (no menu sliders).

### What changed during development

- **Up to v0.9.1:** a small block in the hybrid controller. Arming in S only, READY after 2 s of more than half brake and half throttle, and no torque limit at all. The SPORT map fed up to 680 Nm into the stalled converter, and the rear wheels turned through their own brakes at 1-8 km/h. Before v0.9.0 the key moved from `Alt+L` to `Alt+K`, because `Alt+L` is the game's "unlock couplers" and arming would have dropped a hitched trailer.
- **Test drives, round 2:** rewritten as a module of its own, with the capacity model, auto-arm, the guard and a release that starts from the torque already on the shaft. The generator load was first meant for petrol engines only, because an offline turbo model said the diesel would build about 23.6 psi on its own. In the game it made -1.8 psi, so every engine got the generator.
- **Test drives, round 3, regulator:** the preload oscillated at 30 fps on three engines; on the 35d Performance the generator banged between 0 and 250 Nm and the throttle between closed and wide open. The throttle loop's gain times the steep throttle map was too high for 30 fps. After the rebuild (engine torque feed-forward, generator P gain cut from 0.8 to 0.25 Nm/rpm, I gain from 4.0 to 1.0) an offline grid of five engines at 20-60 fps showed the torque peak falling from 1.70 to 1.19 times the target and the speed scatter from 231 to 16 rpm. In the game the 35d now settles within about 10 rpm of its target and reports READY 0.7-1.2 s after the preload starts (READY needs 0.5 s within 100 rpm).
- **Test drives, round 3, guard:** at exactly half brake the old guard came 0.86 s late and the 35d jumped to almost 10 km/h. It now engages at once while the brake is held, and the thresholds dropped from 50 % to 45 % (launch) and 35 % (guard). On the 40e a starting engine under the guard had also flared the shaft from 652 to 1995 rpm in 0.27 s, loading the converter with 2.2 times the cap (334 against 154 Nm). Offline it now stays at the cap.
- **v1.0.0:** the first test suites found three more bugs, all fixed: the guard's anti-creep trim wound down while the car waited armed and the preload inherited it (target 48 Nm, 0 psi at the release), a speed check latched on stale filter values, and the new LSD rang between the held wheels. The anti-creep loop now also reads only the driven wheels (on the 35d a braked front wheel turned while the body pitched under the preload), and the generator limit went up from 250 to 290 Nm after the 35d reached only 9.5 psi. Lifting off after an abort with the brake still held now drops the torque at once; before, about 0.15 s of full engine torque turned the rear wheels up to 9 km/h.

**Known limits:** the stall speed is lower than on the real car, because that is all BeamNG's brakes and tyres can hold. Neither the gamepad auto-arm gesture nor the arcade-gearbox path has been tried by hand yet. The faster half-brake guard is verified offline; the in-game re-test is pending. Neither the HUD nor the instrument cluster shows the launch state; the messages and the Actions app do.

---

[← 5a. Launch control: arming and the preload](5a-Launch-control-arming-and-the-preload) · [6a. 8-speed shift program: programs, maps and torque-first →](6a-8-speed-shift-program-programs-maps-and-torque-first)
