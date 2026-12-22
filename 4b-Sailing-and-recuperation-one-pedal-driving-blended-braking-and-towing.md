# 4b. Sailing and recuperation: one-pedal driving, blended braking and towing

HIGH turns the throttle into a speed lever, the brake pedal recovers energy without feeling any different, and with a trailer on the hook all of that steps aside so the trailer brakes properly (diagram in part a, right half).

### One-pedal driving (HIGH)

In HIGH, lifting off brakes at about 2.2 m/s² (0.22 g) all the way to a standstill, and the car holds itself there, on a slope too. Press the throttle and the hold releases. HIGH does not creep, and the HUD reads HIGH HOLD while the car is held. In the test the 40e stopped from 40 km/h in 5.0 s without the brake pedal being touched.

**The idea.** The e-machine alone can never stop a car. Its recuperation fades below 600 rpm at the e-machine (about 5.5 km/h in 1st), its torque limit runs out in the higher gears, and the battery or the power budget can refuse it. So the VCU blends in exactly the missing friction brake torque and latches a hold at zero speed, the same principle the base game uses for one-pedal driving in its EVs. That makes HIGH the only level whose deceleration is guaranteed. A car that holds itself must not creep out of the hold, hence no creep.

<details><summary>How the friction top-up and the hold work</summary>

- The friction brakes supply the target minus the recuperation torque that really reaches the wheels (measured at the converter output), capped at 45 % of their total torque. This works at any speed (see the table below for where the pads join in).
- Below 1.5 km/h the hold latches with at least 30 % of the service brake torque. Throttle above 5 %, leaving the forward gears or leaving HIGH releases it.
- Measured stop (40e, from 41 km/h in 3rd): 135-190 Nm at the e-machine became 740-1260 Nm at the wheels; the friction brakes took over as recuperation faded below 5 km/h.

</details>

**Using and tuning it.** Select HIGH with `Alt+R`; Recuperation Strength scales it too. There is no hold in reverse, and in R the car creeps even in HIGH. The hold uses the service brakes, not the parking brake. With a trailer the real deceleration is lower, because the target is computed for the car's own mass.

**What changed during development.** In the first tests the friction top-up never engaged at high frame rates. A 0.01 dead band sat on the accumulator, and at 240 fps one ramp step (2.0/s divided by 240 = 0.008) is smaller than the band, so the command reset every frame: hold latched, brake command flat at zero. The snap-to-zero now only applies while releasing. Since v1.0.0 HIGH never arms the new EV creep in the forward gears; in R, where there is no one-pedal hold, it still creeps.

### Blended braking

The brake pedal asks for a deceleration, not for brake pads. The e-machine takes as much of it as it can, and the friction brakes are reduced by exactly the share that really arrives at the wheels. The pedal feels like a normal brake: light and normal stops are largely electric, and from 80 % pedal travel (emergency braking) the car brakes purely mechanically. Blending works at every selector position, OFF included; only SPORT DRIFT (part a) brakes with friction alone.

**The idea.** Hybrids recover most of their energy in ordinary braking, not on lift-off, and the driver must not notice where friction starts. Hard stops stay mechanical because the e-machine brakes only the rear axle, and an ABS stop needs all four wheels on friction. Only torque that actually arrives is credited: over-crediting (say, while the gearbox opens the lock-up clutch for a downshift) would leave the car under-braked, under-crediting would over-brake the rear axle.

**How it works.** The e-machine may take the whole demand up to 35 % pedal, tapering smoothly to nothing at 80 %. The credit is the torque the converter really hands to the gearbox (filtered over 50 ms) times gearbox ratio and 0.92. Example from the tests (40e sailing at 82 km/h, 25 % pedal): recuperation responded within 0.06 s, the friction command fell from 0.25 to about 0.14, so the e-machine carried about 44 % (stage 0 is power-limited at that speed). The engine stayed off; the largest torque step was 61 Nm per 100 ms against a 100 Nm limit.

**What changed during development.** The first credit assumed the lock-up clutch position equalled the transmitted share. Whenever the shift logic opened the lock-up for a downshift, the credit collapsed while the converter still carried most of the braking torque, and the friction brakes came back on top: the 35d braked at 0.5 g against a 0.38 g target, with ABS. The credit now comes from the measured converter torque. In 1.2.0 I removed small leftovers of friction at the start and during light braking. They had made hot sport pads squeal although the e-machine could do the whole job. Heavier braking is unchanged.

### Cruise control on a descent

The game's cruise control only works the throttle. On a descent the car ran away from the set speed with recuperation in OFF or LOW, and in MED and HIGH it sometimes alternated between throttle and recuperation. Since 1.2.0 the e-machine holds the car: from 1 km/h above the set speed it recuperates in proportion to the excess, whatever level you have selected, OFF included.

- **Measured** on a 13 % descent: 2.6-3.7 km/h above the set speed, by recuperation only; on 8.6 % it was 2.7 km/h. The small excess is intended, because it is what the control works with.
- **Never the friction brakes.** The deceleration is limited to 1.2 m/s², so the brake lights stay off. If that is not enough, or the battery is full, the car gets faster than the set speed. This is a cruise control without radar, and it does not brake for traffic.
- **Sailing** ends when the car runs above the set speed.
- **Display:** a green chip in the cluster, for example "SET 100", in the units of the game.

There is no slider; you use the game's own cruise control keys.

### Towing: friction brakes follow the pedal 1:1

As soon as a trailer is coupled (detected at the hitch, or air-coupled to the boot compressor, [chapter 9b](9b-Towing-tow-hitches-workshop-cargo-and-trailer-air-supply)), blending switches off and the friction brakes follow the pedal 1:1; lift-off recuperation still adds on top. In BeamNG a trailer's service brake replays the towing car's friction-brake signal, so with blending a lightly braked trailer did not brake at all and pushed the car. Chapter 9a has the reasoning and the dolly measurements.

### What limits recuperation

| E-boost stage | Recuperation limit | Approx. C-rate | HIGH fully electric up to | MED full strength up to |
|---|---|---|---|---|
| 0 (stock) | 55 kW | 4.1 C | 47 km/h | 86 km/h |
| 1 | 65 kW | 4.8 C | 55 km/h | 102 km/h |
| 2 | 80 kW | 5.9 C | 68 km/h | 125 km/h |
| 3 | 95 kW | 7.0 C | 81 km/h | 149 km/h |

*Speeds computed for the 40e with the 1766 kg simulated mass the control unit reads (the selector weight includes a full tank).*

The battery sees power, not torque, and power limits a real pack's charge acceptance, so each e-boost stage brings its own recuperation budget along with its stronger inverter. The e-machine recuperates with up to 300 Nm, raised from 180 Nm, which gave only about 0.1 g in the gears where one-pedal driving happens. Above 95 % charge recuperation tapers off, reaching zero at 98 %. Beyond these limits HIGH tops up with the friction brakes, while LOW and MED simply get weaker. There is no recuperation in R, N and P, or with the parking brake pulled.

### Keeping the driveline and the rear axle calm

<details><summary>Zero crossing, engine drag, lock-up, rev floors, slip protection</summary>

- **Zero crossing:** recuperation engages only once the drive torque is below 15 Nm, and drive waits until recuperation has released. No overlap, no shunt.
- **Engine drag credit:** with K0 locked on the overrun, the engine's measured drag is subtracted, so a level feels the same with or without the engine coupled.
- **Lock-up assist:** while recuperating, the VCU closes the converter lock-up above 6 km/h with the engine coupled and above 1.5 km/h with K0 open (an e-machine cannot stall).
- **Rev floors:** with the engine decoupled, the shift logic keeps the e-machine fast enough for the selected level; with the engine coupled only the normal coast targets apply, because on my second round of test drives I found the old hold "too high for too long" ([chapter 6b](6b-8-speed-shift-program-shift-quality-kickdown-and-the-hybrid-in-the-loop)).
- **Rear axle:** the e-machine brakes only the rear wheels (on xAllrad models the AWD clutch opens on the overrun). From 1.2 % rear over-slip recuperation is eased back, reaching zero at 3 %. A confirmed ABS intervention cuts it instantly for 0.3 s. The raw ABS flag also flickers at the start of normal braking; cutting on it once threw 150-200 Nm out in a single frame.

</details>

### Walking pace and brake lights

New in v1.0.0: in OFF, LOW and MED the car no longer brakes itself to a stop at walking pace. Recuperation fades out just above creep speed (40e between 9.7 and 6.7 km/h, 35d 10.5 to 7.2, 30e 8.7 to 6.0) and the car settles into electric creep like an automatic, instead of recuperation and creep fighting each other. With "EV Creep (0 = Off, 1 = On)" set to 0, the older fade applies (zero at 0.8 km/h).

The brake lights follow the ECE R13-H logic: on with the pedal (even when the e-machine does all the braking), during the one-pedal friction top-up, or when the recuperation target exceeds 1.3 m/s². On lift-off that means HIGH in every mode and MED only if you select it in SPORT (1.44 m/s²); MED in COMFORT (1.20) and ECO PRO (1.08) stays just below the threshold.

---

[← 4a. Sailing and recuperation: sailing and the four levels](4a-Sailing-and-recuperation-sailing-and-the-four-levels) · [5a. Launch control: arming and the preload →](5a-Launch-control-arming-and-the-preload)
