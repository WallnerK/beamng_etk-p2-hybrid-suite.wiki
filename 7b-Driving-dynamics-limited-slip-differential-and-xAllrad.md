# 7b. Driving dynamics: limited-slip differential and xAllrad

Every configuration now has a multi-plate limited-slip rear differential. It has no button: the lock follows the Driving Experience, the DSC step and AWD/2WD. COMFORT and ECO PRO with DSC feel just like the old open differential; SPORT + DSC OFF with rear drive gives a full drift lock that holds on when you briefly lift. The xAllrad models add rear-biased all-wheel drive that you can switch to pure rear drive at any time.

![Dark technical matrix. Rows: COMFORT, ECO PRO (both select DSC automatically) and SPORT (selects DTC). Columns: DSC, DTC, DSC OFF, each split into RWD models, xAllrad 2WD and xAllrad AWD. COMFORT and ECO PRO share their cells: with DSC OPEN (0 Nm, 0 %, 0 %, behaves like the stock open differential, marked DEFAULT), with DTC SPORT (power 60 %, coast 20 %, pre-load 60 Nm, no slip hold), with DSC OFF TRACK (80 %, 40 %, 100 Nm). SPORT row: with DSC SPORT. With DTC and rear drive, SPORT plus a slip hold of up to 1000 Nm (DEFAULT); with AWD, SPORT without hold (DEFAULT). With DSC OFF and rear drive, DRIFT (100 %, 70 %, 150 Nm) plus slip hold, with the handbrake freezing the hold; with AWD, TRACK. A full-width green row below, for a raised offroad level: OFFROAD (power 80 %, up to 100 % on wheel slip, coast 60 %, pre-load 120 Nm) replaces OPEN, SPORT and TRACK below 80 km/h, also with AWD, while DRIFT stays; the normal preset is back above 90 km/h. It has its own slip hold of up to 1000 Nm below 60 km/h, comparing each rear wheel with its speed in the bend (from 10 % slip, full at 25 %). A legend shows the HUD chips LSD 60% in blue (SPORT), LSD 80% in amber (TRACK), LSD 100% in red with a dot (DRIFT) and LSD 80% in green (OFFROAD; dot = slip hold above 50 %, chip hidden in OPEN), and explains lock rate, power/coast and the stock brake EDL. Lower cards: a line chart of extra lock against axle slip (0 Nm below 6 %, rising to 1000 Nm at 15 %), with the hold timing (builds up at 6 /s, held 0.25 s, released at 2 /s, drops at 10 /s on ABS, DSC braking or brake at 30 % or more). A card on ABS and DSC braking: pre-load at most 20 Nm, coast 0 %, opens 100 % to 0 % in 50 ms, measured 0.039 s (40e) / 0.041 s (35d), trailer mode caps to SPORT. A dashed side note: below about 2.5 km/h with the brake held or launch control armed the lock opens fully and the HUD shows LSD 0%, which is intended.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-lsd-matrix.png)

*The rear limited-slip differential picks its lock from Driving Experience, DSC step and drive mode: open in COMFORT / ECO PRO with DSC, 60 % in SPORT or DTC, 80 % TRACK with DSC OFF, and a 100 % DRIFT lock plus up to 1000 Nm of slip hold in SPORT + DSC OFF with rear drive. With the offroad level raised, the OFFROAD preset takes over below 80 km/h: 80 %, up to 100 % when a rear wheel slips. ABS and DSC braking open the lock within 50 ms, and it opens fully while the car is held at a standstill.*

![LSD lock scheduler decision flow](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-lsd-scheduler.png)

*How the rear LSD lock scheduler picks power lock, coast lock, preload and the slip hold lock from mode, DSC step, drive, offroad level and slip.*

### The idea

Up to v0.9.1 the open rear differential let the unloaded inner wheel spin out of corners and on launches in SPORT, and with rear drive the car could not hold a drift. The brief: more lock in SPORT, full lock on high slip for drifting, no change in COMFORT and ECO PRO.

Performance versions of production rear-drive cars use an electronically controlled multi-plate differential that locks under power and opens for ABS and stability-control braking. An active wheel-speed controller was rejected: it would have dropped the game's brake-based diff lock, changed COMFORT and brought about 40 untested parameters. The chosen design keeps the game's well-tested LSD physics and only *schedules* its settings by mode, plus a slip-dependent hold. It does not regulate wheel speeds; it moves a locking capacity.

### How it works

| Preset | Pre-load | Power lock | Coast lock | Brake EDL | HUD chip |
|---|---|---|---|---|---|
| OPEN | 0 Nm | 0 % | 0 % | on | hidden |
| SPORT | 60 Nm | 60 % | 20 % | on | blue |
| TRACK | 100 Nm | 80 % | 40 % | off | amber |
| DRIFT | 150 Nm | 100 % | 70 % | off | red + slip hold |
| OFFROAD (1.2.0) | 120 Nm | 80 %, up to 100 % on slip | 60 % | on | green + own slip hold |

- **COMFORT / ECO PRO:** DSC → OPEN, DTC → SPORT, DSC OFF → TRACK.
- **SPORT:** DSC → SPORT; DTC → SPORT plus slip hold with rear drive; DSC OFF → DRIFT with rear drive (RWD models or xAllrad in 2WD), TRACK with AWD.
- **Offroad level raised, below 80 km/h:** OFFROAD replaces every preset except DRIFT ([chapter 8c](8c-Chassis-offroad-level-underbody-protection-and-hill-descent-control)). Above 90 km/h the normal preset is back.
- **Trailer mode** caps everything at SPORT without the hold.

100 % lock means one rear wheel can carry the whole axle torque, e-machine boost included, so the lock grows with the boost stage. The key is how it *opens*:

- Normally over about half a second for the full range, also on a mode change, so DSC re-armed mid-slide does not release the inner wheel in one frame.
- **ABS or DSC stability braking** open it ten times faster (pre-load at most 20 Nm, no coast lock). In the automated test the DRIFT lock was open 0.039 s (40e) and 0.041 s (35d) after the first ABS sample.
- TRACK and DRIFT switch off the game's brake-based diff lock (EDL): it guesses the inner wheel from the steering angle and brakes the wrong one while you countersteer.
- **Held at a standstill** (brake at 30 % or more, or handbrake, below about 2.5 km/h, or launch control armed) it opens fully and the HUD shows "LSD 0%". Intended: the LSD has no damping, and its stiff spring rang between the held rear wheels, which launch control read as rolling.

On a full-throttle launch in SPORT + DTC (40e) the rear wheels' left/right spread, averaged over 0.1 s windows, stayed below about 4 km/h, level with the base game's LSD; forced open it reached 14-16 km/h.

<details><summary>For modders: the lock law</summary>

Capacity = pre-load + min(coefficient, 1) × axle torque + 1000 Nm × active share; the lock % is 200 × coefficient (the game's race-LSD convention). Lock torque and spring are left unset so the game computes its stiff spring; a lock torque would cap the lock and soften the spring. With a single diff type the standard `Alt+D` toggle does nothing. The jbeam values are the OPEN preset, and the part weighs 40 kg like the open diff, so ride height and self-leveling baselines are unchanged.

</details>

### Slip hold: a lock that survives a lift

A torque-proportional LSD loses its lock the instant you lift, so gamepad drifts collapse. The slip hold locks on axle slip instead, measured as rear-axle mean speed against the undriven front axle. That mean is the carrier speed, which the lock does not change, so locking never destroys its own input; a controller watching the left/right difference sees it vanish the moment it locks and starts cycling.

- From 6 % axle slip, full at 15 %: up to 1000 Nm of extra lock, built up in about 0.17 s.
- On a brief lift it holds for 0.25 s, then releases within 0.5 s.
- Only above about 14 km/h, in a forward gear, with rear drive and no trailer.
- Brake pedal (30 % or more), ABS or DSC braking release it five times faster, from full to zero in 0.1 s; after DSC braking it stays off for 0.5 s so it never fights DSC.
- In DRIFT the handbrake **freezes** the hold for a handbrake entry; elsewhere it releases it.

It works in DRIFT and, with rear drive, in SPORT + DTC, because 2WD can be selected without DSC OFF and that is exactly where people will slide. In the test launch it reached full lock; the dedicated drift scenarios (donut, DTC power slide, mode change mid-drift) are still on the test plan.

### xAllrad with switchable 2WD

The real car's AWD is rear-biased: a multi-plate clutch in the transfer case sends torque forward only when the rear slips and is open on the overrun. The standard ETK AWD transfer case does exactly that, so it is reused unchanged. The e-machine sits before the gearbox and uses the same path, and with the clutch open on the overrun, recuperation runs through the rear axle only.

2WD is a game feature the real car does not have. Switching off the clutch actuator is not enough, because the game's AWD control can still close the clutch on oversteer with throttle; only the transfer case's *disconnected* mode guarantees a hard 0 Nm at the front, confirmed in launch, kickdown and cruise.

- Switch any time, even while driving. On reconnect the stored shaft twist is reset, so no torque spike is released.
- The choice survives a vehicle reset, and the HUD follows the hardware, even after a torn-off front driveshaft.
- Front and rear final drives are both 2.81, so the clutch never works against a ratio mismatch. AWD adds about 47 kg on the 40e Performance.
- In 2WD the LSD treats the car as rear-driven: DRIFT and slip hold become available.

With launch control the xAllrad cars reach 100 km/h in 3.1 s (40e Performance) and 3.6 s (35d Performance), against 4.2 s and 4.3 s for the rear-wheel-drive versions.

### Using and tuning it

- **LSD:** follows `Alt+1` / `Alt+2` / `Alt+3`, `Ctrl+Q` and `Alt+W`. HUD chip "LSD nn%" in 5 % steps; white dot = slip hold above 50 %.
- **Drifting an xAllrad model:** SPORT (`Alt+3`), DSC OFF (`Ctrl+Q`), 2WD (`Alt+W`).
- **xAllrad:** `Alt+W`, radial menu > Vehicle Features, or the CHASSIS row in the Actions app; HUD chip AWD (blue) / 2WD (grey). Start mode: Tuning > Hybrid System > Drivetrain > "Startup Drive Mode (0 = xAllrad AWD, 1 = 2WD Rear)".
- **Tuning > Differentials > Rear:** Power / Coast Lock Rate (SPORT / DTC) 60 / 20 %, the same (DSC OFF, SPORT, RWD) 100 / 70 %, Pre-load Torque (DSC OFF, SPORT, RWD) 150 Nm, Slip Hold Lock (Drift) and Full Lock on Slip in DTC Too (RWD/2WD) both on.
- **First adjustments:** understeer under power in tight SPORT corners → Power Lock Rate (SPORT / DTC) 40-50 %; car straightens too abruptly on lift → Slip Hold Lock 0; lock and DSC hunting in DTC → Full Lock on Slip in DTC Too 0.

### What changed during development

- **August / September 2026:** AWD versions of both Performance models, then 2.81 final drives front and rear on the 40e line (they were 3.15) and the switchable 2WD mode. Measured then, before the bigger turbos and the LSD, AWD was worth about 0.4-0.6 s to 100 km/h over 2WD.
- **v1.0.0:** `Alt+W` works. In v0.9.1 the game flagged the action as unused, so only the radial menu and the Actions app could switch.
- **Test drives, round 3:** the LSD replaces the open diff everywhere. It passed 58/58 offline checks against the game's own differential code, then the preset matrix in the game (9/9), ABS opening and COMFORT guard (lock zero in every sample). The launch check first failed on raw frame values, until an A/B comparison showed the same 21-24 km/h raw peaks for open diff, base game LSD and ours: tyre slip noise. The standstill opening came from the launch-control test. First drives on the 35d Performance xAllrad behaved as intended.

![HUD status chips row](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-chips.jpg)

*Status chips: shift program with gear, xAllrad AWD / 2WD, rear LSD lock, trailer mode and engine start*

---

[← 7a. Driving dynamics: DSC / DTC with both power sources](7a-Driving-dynamics-DSC-DTC-with-both-power-sources) · [8a. Chassis: adaptive dampers, springs and steering →](8a-Chassis-adaptive-dampers-springs-and-steering)
