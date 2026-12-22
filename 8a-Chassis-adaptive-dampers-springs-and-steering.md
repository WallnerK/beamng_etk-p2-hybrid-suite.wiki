# 8a. Chassis: adaptive dampers, springs and steering

Press SPORT and the car firms up underneath you in under half a second. The dampers tighten on both axles and the body settles faster after crests. Go back to COMFORT and it breathes over broken tarmac again. Below that, springs, anti-roll bars and steering are reworked for an ETK 800 that now carries a heavy six-cylinder and a ~150 kg battery. I wanted the flat, composed, precise feel of a premium diesel wagon on sport suspension, the kind of car I drive every day.

### The idea

Stock parts would let the heavier hybrid sag and wallow, and ttSport parts would upset its balance. So the retune follows four rules:

- **Keep the balance.** Both axles keep their stock natural frequencies despite the extra mass (front ~1.34 Hz, rear ~1.47 Hz; stock 1.35 / 1.48 Hz).
- **Fix ride height with preload, not with spring rate.**
- **Never make the rear relatively stiffer than the front** in springs or damping. A relatively stiff rear is the classic cause of a car that snaps sideways on lift-off.
- **Go after roll at the front.** Body roll bothered me most, so the front anti-roll bar takes the biggest step.

### Adaptive dampers that follow the Driving Experience

The Driving Experience switch sets damper firmness on both axles as a percentage of the base setup (damping in N s/m):

| Mode | Firmness | Front bump / rebound | Rear bump / rebound |
|---|---|---|---|
| COMFORT | 90 % | 4770 / 7320 | 4500 / 7161 |
| ECO PRO | 100 % | 5300 / 8000 | 5000 / 7700 |
| SPORT | 140 % | 7420 / 10720 | 7000 / 9856 |
| Trailer (minimum) | 115 % | 6095 / 9024 | 5750 / 8509 |

The stock ETK has three damper steps, and a straight jump from soft to hard is something you feel. The mod gives each axle a ladder from 80 to 150 % in 5 % steps and climbs it one step at a time at 110 % per second. COMFORT to SPORT takes about 0.45 s, and no single step is big enough to notice.

Rebound changes less than compression: the front gets 85 % of the change, the rear only 70 %. That keeps SPORT from making the rear nervous when you lift mid-corner. The spread is also narrower than on the base game's ttSport+ adaptive struts (front compression ×1.6 from COMFORT to SPORT, compared with ×2.1 from soft to hard).

With a trailer hitched or trailer mode on, the dampers never drop below 115 %, and SPORT stays at 140 %.

<details><summary>Under the hood: the damper ladder</summary>

- The mod uses the base game's adaptive damper actuator, once per axle under its own names, each with 15 steps. For a step value c, fast compression and fast rebound scale by 1 + 0.4 × (c − 1).
- Every step is calculated from the jbeam base values, so switching never drifts.
- The stock DSC drive modes address the dampers by their stock names and would overwrite the step on every DSC button press. With its own names, each damper has exactly one controller writing to it.
- A bridge controller reads the Driving Experience every frame, applies the trailer minimum, ramps toward the target and re-applies the step after a vehicle reset, because the stock actuator does nothing on reset.

</details>

### Springs, anti-roll bars and ride height

| | ActiveHybrid | Stock ETK 800 | ttSport |
|---|---|---|---|
| Front / rear spring (N/m) | 30000 / 37000 | 26000 / 33000 | 30000 / 34000 |
| Front bump / rebound (N s/m) | 5300 / 8000 | 4000 / 6900 | 7000 / 9000 |
| Rear bump / rebound (N s/m) | 5000 / 7700 | 4000 / 6800 | 6000 / 8500 |
| Front anti-roll bar | 29 mm, 52600 N/m | 27 mm, 39500 | 28 mm, 45700 |
| Rear anti-roll bar | 16 mm, 20360 N/m | 14 mm, 11900 | 17 mm, 26000 |
| Ride height | −10 mm | 0 | about −30 mm front, −20 mm rear |

The front spring matches ttSport (+15 %). The rear is 12 % stiffer than stock to carry the ~106 kg of battery over the rear axle. Those are the rates that keep both natural frequencies at stock. Preload does the rest: the mod calculates it from the extra weight per wheel (610 N front, 515 N rear) and whatever spring rate you set. If you change the rate, the ride height stays where it was.

The dampers sit between stock and ttSport, with a smaller step at the rear (+25 % bump / +13 % rebound, compared with +33 % / +16 % at the front). The rear also keeps the stock 80 mm of rebound travel (ttSport: 60 mm; 100 mm on the models with the offroad level, [chapter 8c](8c-Chassis-offroad-level-underbody-protection-and-hill-descent-control)), so the inside rear wheel stays on the road longer out of a corner. The soft bump stops engage later, as on ttSport (front after 60 mm instead of 45, rear 35 instead of 25), so the 10 mm lowering does not use up travel before the bump stops.

The anti-roll bars (N/m at the end links, as on the base-game race bars) change the most, and they are the one place where the balance moves on purpose. The front bar goes from 27 to 29 mm (+33 %), the most direct way to cut roll without making bumps harsher. The very soft stock rear bar grows from 14 to 16 mm for crisper turn-in. In torsion stiffness, the front-to-rear ratio falls from 8.05 to 6.27. ttSport goes all the way to 4.28, a jump that would loosen the rear on lift-off.

<details><summary>Spring details</summary>

- Preload: front (2860 N + 610 N), rear (3993 N + 515 N), each divided by the spring rate, plus the height offset. 2860 / 3993 N are the stock spring forces at the design point; the 610 N cover the engine and the ~44 kg battery share at the front.
- Bar torsion springs: front 5420 (stock 4073, ttSport 4710), rear 864 (stock 506, ttSport 1101).

</details>

### Steering, alignment and turn-in

I tuned the turn-in mostly by feel, because it is what I like most about my own car: the nose reacts as soon as the wheel moves, the body takes a set without wallowing, and the rear follows willingly instead of the car pushing wide. Three things work together:

- **Quicker steering:** 450° at the wheel to full lock instead of 510° (2.5 turns lock to lock instead of 2.83), about 12 % less input for the same wheel angle. Maximum lock and turning circle stay the same. A little quicker than the real car's sport steering (around 2.7 turns), nowhere near a race rack (275°).
- **Anti-roll bars:** the stiffer front bar lets the body settle onto the outside wheels at once, the 16 mm rear bar helps the rear follow (see above).
- **Alignment:** a little more negative front camber (0.999 instead of the default 1.002, the direction of the base game's track setup) and re-trimmed toe (front 0.9993, rear 0.9985).

Every config also gets the base game's Adaptive Power Steering. It is light at parking speed and builds up to full weight by about 72 km/h, which you can feel on a force-feedback wheel.

### Using and tuning it

- **Tuning > Suspension > Adaptive Suspension:** "Damping COMFORT", "Damping ECO PRO", "Damping SPORT" and "Damping Trailer Mode", each 80 to 150 % in 5 % steps. They multiply the base damper rates.
- **Suspension > Front / Rear:** spring rate, "Ride Height (vs. Stock)" (about −0.030 front / −0.020 rear matches ttSport), base bump and rebound damping, anti-roll spring rate.
- **Chassis:** "Steering Wheel Angle to Full Lock", 380 to 540°. Lower is more direct.
- **Rear too lively?** First set "Rear Anti-Roll Spring Rate" to 15700 (15 mm bar). Less is more forgiving under power, more gives sharper turn-in.
- **Parts** (all in stock slots, prefixed ActiveHybrid): Adaptive Front Struts (with the damper controller), Self-Leveling Rear Springs, Adaptive Rear Shocks, 29mm Front / 16mm Rear Sway Bar, Sport Steering.

### What changed during development

Until mid-August the hybrid ran on the stock chassis and steering. With the extra weight it rolled and floated, and roll was what bothered me most. One update on 16 August 2026 brought everything in this chapter: dedicated springs, dampers and bars, the −10 mm ride height, the damper coupling with its ramp, the quicker steering, the alignment trim and adaptive power steering as standard.

The settings have not changed since. Late September added the trailer minimum, coordinated with the self-leveling. An automated test checks that the dampers reach at least 115 % within a second, that SPORT stays at 140 % and that they drop back to 90 % once trailer mode is off.

**Known limits:** the dampers switch by mode only and do not actively control body motion between steps. Springs and anti-roll bars are fixed. The values come from natural-frequency and balance calculations plus a lot of driving, not from measurements on the real car.

---

[← 7b. Driving dynamics: limited-slip differential and xAllrad](7b-Driving-dynamics-limited-slip-differential-and-xAllrad) · [8b. Chassis: active rear-axle steering →](8b-Chassis-active-rear-axle-steering)
