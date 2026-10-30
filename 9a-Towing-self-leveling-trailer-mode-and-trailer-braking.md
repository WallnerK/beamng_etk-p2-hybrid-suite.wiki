# 9a. Towing: self-leveling, trailer mode and trailer braking

Put 200 kg in the boot and watch the rear: it sags, then quietly rises back to its normal ride height within about eight seconds. Hitch a trailer and the car tells you so, firms up its dampers, holds gears longer and lets the trailer brake from the first millimetre of pedal travel. None of this needs a button. I wanted the ETK to tow the way a proper premium wagon does: couple up and drive.

![schematic-trailer-mode](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-trailer-mode.png)

### Rear self-leveling: the idea

The real car the mod is modelled on comes with rear air springs and automatic level control as standard. The ETK 854 needs this for a hard physical reason. The hybrid battery puts about 106 kg on the rear axle, which is carried by a stiffer rear spring (37000 instead of the stock 33000 N/m) plus extra preload. But the soft rear bump stop engages only 35 mm below spawn height. The -10 mm ride height, 100 kg in the boot (about 16 mm) and 75 kg of tongue load (about 14 mm) add up to some 40 mm. Without regulation the rear would sit on its bump stop every time you tow.

### How it works

There are no new nodes, beams or meshes. The actuator is the rest length of the two existing rear spring beams. Lengthening it does exactly what pumping up an air spring does to the static balance: more preload, same spring rate. The chassis tune keeps the rear natural frequency at about 1.47 Hz like stock when the car is unladen. Because the leveling only adds preload and the spring rate stays the same, a load still lowers the frequency a little; what the system restores is the ride height, not the frequency.

The sensor is the length of the same two springs, averaged left and right so that body roll cancels out. Loads change while the car is standing, so that is where the system works fast: 4 mm/s after one second of calm. While driving it only corrects slow drift at 1 mm/s, and only after 10 s without noticeable acceleration. It ignores braking dive, squat and cornering roll, and it never lowers the rear below its unladen height.

<details><summary>Control loop details for modders</summary>

- **Learned target:** after every spawn or `Ctrl+R` the controller learns the settled unladen height from 2 s of clean rest. It rejects a reading more than 25 mm away from the design height, so a car that spawns already loaded is not taken as "normal". The learned value survives R.
- **Loop:** the low-pass filter only takes quiet samples (below 0.5 m/s² at a standstill, 1.0 m/s² when driving), tau 0.5 s / 4 s. The integral gain is 0.5 / 0.06 1/s, so tau x Ki stays near 0.25 and the loop never hunts. Dead band 6/2 mm at a standstill, 8/3 mm when driving.
- **Stop wind-up latch:** a car that is braked to a standstill and held there sits 6-13 mm low at the rear with no load at all, because tyres and brakes keep the suspension wound up. The controller latches that offset when the car stops and only levels what changes after that.
- **Launch control freeze:** the converter preload against the brakes squats the rear by 14-21 mm on purpose, so leveling holds still while launch control is armed, preloading or READY, and for 2 s after.
- **Safety:** HOLD if the error exceeds 120 mm (jump, rollover). FAULT if a rear spring is broken or deformed. Rewriting a damaged beam would silently erase the crash damage, so leveling stops until R.
- **Load estimate:** about 5.9 kg per mm of lift, published as an electrics channel.

</details>

### Using and tuning it

The part is "ActiveHybrid Self-Leveling Rear Springs", fitted to all ten public configurations. You will find the sliders under Tuning > Suspension > Self-Leveling:

| Slider | Default | Range |
|---|---|---|
| Rear Self-Leveling | 1 (on) | 0 = static preload |
| Max. Leveling Lift | 0.055 m | 0-0.060 m |
| Trailer Mode Lift | 0 m | 0-0.020 m |
| Leveling Rate at Standstill | 4 mm/s | 1-10 mm/s |

"Rear Ride Height (vs. Stock)" (-0.010 m) is also the height the system levels back to. 55 mm of lift covers about 250-270 kg in the boot. Beyond that the HUD shows LEVEL MAX, a one-time message warns you, and the rear sags further. The HUD stays quiet during normal loading on purpose. The tooltip on the TRAILER button in the Actions app shows the live state.

QA test T26 in the final v1.0.0 runs: with 200 kg added, the rear is back within 5 mm after 7.6-8.3 s, at about 34-35 mm of lift, with zero overshoot and an estimated load of 212-216 kg. Take the load out and it drops back in about 16 s, ending at most 1.5 mm off. In game, 250 kg on the 35d Performance xAllrad took 12.9 s and 50.7 mm.

### What changed during development

The first in-game test was a flop. The code scaled the wrong reference length, the springs got 6.7 kN of extra preload, and the rear stood about 90 mm high on its rebound stops. Once that was fixed, the full QA run turned up two subtler bugs. After 15 minutes of test driving, an empty car carried 6.6-6.8 mm of phantom lift: the driving filter had soaked up the squat of every acceleration, and because the loop never lowers below unladen, the lift could only ratchet upwards. And after a hard stop the B58 saw 107 kg of load that did not exist. Filtering only quiet samples, the 10 s driving delay and the stop latch fixed both. Max lift went from 45 to 55 mm because 250 kg needed 51 mm.

### Trailer mode

Real cars detect a trailer through the trailer socket and switch to a towing calibration. BeamNG has no socket, so the mod uses the coupling at its own ball or pintle hook as the signal (a check every 0.5 s also catches couplings restored after R). You get "Trailer detected - trailer mode ON", and then:

- **Dampers** go to at least 115 %: COMFORT 90 → 115 %, ECO PRO 100 → 115 %, SPORT stays at 140 %. QA measured at least 115 % after 0.21 s.
- **Self-leveling** adds the optional Trailer Mode Lift.
- **8HP logic:** +250 rpm minimum engine speed after an upshift, +200 rpm on part-load upshift points (less the harder you drive), and a stricter torque check. An upshift only happens if your request fits into a smaller share of the next gear's torque (COMFORT 0.75 → 0.60). The result: later upshifts and fewer hunting shifts under load.
- **Rear limited-slip differential** (since round 3): TRACK and DRIFT are capped to SPORT, and the slip-hold lock is never used ([chapter 7b](7b-Driving-dynamics-limited-slip-differential-and-xAllrad)).
- **Trailer stability** (since 1.1.0, with the mod's tow hitches): armed with trailer mode and DSC or DTC (chapter 9c).
- **Rear-axle steering** (if fitted): the TRAILER map, with the crossover at 40 km/h and at most 1.0° the other way ([chapter 8b](8b-Chassis-active-rear-axle-steering)).

Sailing, EV driving, engine start/stop and DSC stay as they are, except while the trailer stability function intervenes. For the dampers and shift points trailer mode only raises minimums, so it never softens the suspension; the one thing it limits is the rear LSD, which stays at SPORT or below.

`Alt+T` or TRAILER in the Actions app overrides the automatic detection at any time, which also helps with a heavy boot. A new trailer clears your override, and a manual ON stays on after unhitching until you turn it off. The tuning slider is Suspension > Adaptive Suspension > "Damping Trailer Mode" (115 %, 80-150 %). With stock rear springs fitted there is no detection, just the manual switch.

### Braking with a trailer

In feedback round 2 I noticed that "the trailer does not brake under recuperation". Braked stock trailers such as the dolly copy the car's friction-brake signal, and blended braking had lowered that signal by whatever the e-machine recovered, so under light braking the trailer did nothing and pushed the car. Now, whenever a trailer is actually coupled, the friction brakes follow the pedal 1:1 and lift-off recuperation adds on top. Verified in game with the stock dolly: at 15 % pedal from 45 km/h the brake signal equalled the pedal in 60 of 60 samples, the dolly's service brake reached 0.63 bar (2.04 bar at 50 % pedal), and car and dolly slowed to 15 km/h in 2.95 s. Lift-off recuperation alone sends no signal to the trailer, just as engine braking doesn't. The cost is less recovered energy. Trailer mode switched on with `Alt+T` but no trailer coupled does not change braking. In v0.9.1 the `Alt+T` key did nothing (the Actions button worked); v1.0.0 fixes it.

---

[← 8b. Chassis: active rear-axle steering](8b-Chassis-active-rear-axle-steering) · [9b. Towing: tow hitches, workshop cargo and trailer air supply →](9b-Towing-tow-hitches-workshop-cargo-and-trailer-air-supply)
