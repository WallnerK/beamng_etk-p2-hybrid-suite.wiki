# 8c. Chassis: offroad level, underbody protection and hill descent control

![Offroad model with raised body in a quarry](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/offroad-level.jpg)

*35d Performance xAllrad Offroad with the level raised by 65 mm and the steel underride guard*

Press OFFROAD, and over about a quarter of a minute the wagon stands up on its springs until the body is about 65 mm higher. The rear differential can now lock fully when a wheel spins, the centre screen shows pitch, roll and torque split, and on the next descent you take your feet off the pedals and the car walks down by itself. New in 1.2.0, on the two Offroad and the two Plus models.

### The idea

I did not want to turn the wagon into a rock crawler. The model for this is the raised all-wheel-drive wagon that carmakers sell with an offroad package: a little more ground clearance, taller tyres, protection underneath and electronics that take over the tedious part. The normal ride height has to stay untouched, so the car drives like the others when the level is off.

### Offroad level

The lift uses the same actuator as the rear self-leveling ([chapter 9a](9a-Towing-self-leveling-trailer-mode-and-trailer-braking)), the preload of the springs, only on both axles. The spring rate does not change.

- **Lift:** 65 mm. I measured about 1 mm of body height per mm of preload once the car has rolled a little; right after lifting at a standstill the tyres still hold it slightly lower. I started with 75 mm, but then only about 38 mm of rebound travel were left at the rear.
- **Rebound travel** is 100 mm instead of 80 on these models, so the wheels can still follow the ground.
- **Time:** 4 mm/s at a standstill (about 16 s), 3 mm/s while driving.
- **Speed:** above 140 km/h the car lowers itself, below 120 km/h it rises again. A message tells you each time.
- **Reset:** the selection survives a reset; the lift then builds up again from zero. After a vehicle reload the level starts off. A broken spring switches it off.

### Traction

While the level is up, two more things change by themselves:

- **Rear differential:** the OFFROAD preset below 80 km/h, 120 Nm of preload and 80 % lock under power. It compares each rear wheel with the speed it should have in the current bend, so it recognises a spinning inner wheel just like an outer one. From 10 % slip it closes further, up to 100 %. It stays closed while you are on the throttle, and opens after you lift, with much steering angle and no slip, or after 4 s without slip. ABS, DSC braking and the brakes open it at once.
- **Centre clutch:** below 55 km/h the xAllrad transfer case is preloaded to 60 %, scaled with the throttle, so the front axle helps before the rear slips. Above 60 km/h and while braking the normal control is back. The front differential stays open.

### Underbody protection (Offroad models only)

The Offroad models replace the plastic undertray with a steel plate that runs from the bumper to the rear subframe. It covers the oil pan, radiator, hybrid module, battery, tank and the front of the exhaust, and it has low friction, so the car slides over a rock instead of catching on it. In front of it sits a slim underride guard in brushed metal that follows the lower edge of the bumper. My first attempt was a bull bar, and I threw it out because it looked clumsy.

In the game the car drove into a 34 cm rock at 17 km/h and pushed it away, and with the level raised it climbed over the same rock at walking pace, both without a broken part. The price is a little ground clearance: the plate sits 17-32 mm below the parts it protects. The rear silencer is not covered. The plate protects the underside, not the bumper corners.

The Offroad models also have 17-inch wheels with taller tyres, a 3.15 axle front and rear, plastic wheel-arch cladding and roof bars. They weigh about 50 kg more than the Rear Steer models. The Plus models have the level, but neither the plate nor the tyres, so treat them with care off the road.

### Hill descent control

Hill descent control is armed with the offroad level. Below 35 km/h, on a descent of 4 % or more and with both pedals released, the car holds the speed at which you released them, between 4 and 30 km/h (in reverse at most 10 km/h).

- **Recuperation first.** The e-machine does the holding, and the wheel brakes only add what it cannot do, for example with a full battery. The wheel brakes have their own slip limiter, because the game's ABS does not work at walking pace.
- **Throttle** releases it at once. When you lift again, the speed you have reached is the new one.
- **Brake** lowers the set speed. If you release the brake from a standstill on a steep slope, the car rolls off at 4 km/h.
- **ABS, DSC and trailer stability** have priority; hill descent pauses and comes back smoothly. An active cruise control also has priority.
- **Above 60 km/h** it goes off and tells you so; below 57 km/h it is ready again. On level ground and uphill it never acts.
- **Off means off.** `Alt+I` switches it off and on. Your OFF survives a reset, the automatic lowering above 140 km/h and a vehicle reload. It ends when you switch hill descent on again, or switch the offroad level off and on yourself.

| Display | Holding | Armed | Switched off |
|---|---|---|---|
| Cluster chip | HDC with the set speed, green | HDC, dimmed | HDC OFF, grey |
| HUD chip | HDC green, dot = wheel brakes help | HDC, dimmed | HDC OFF, grey |
| Actions app | HDC green | HDC, outlined | HDC OFF |
| Centre screen, OFFROAD page | ACTIVE with the set speed | STANDBY | OFF |

Measured in the game on descents of 13, 23 and 33 %: the car held 6-7 km/h over 100 m, by recuperation alone.

### Using and tuning it

- **Offroad level:** cell OFFROAD in the CHASSIS row of the Actions app, or the radial menu. There is no key.
- **Hill descent control:** `Alt+I`, the HDC cell next to it, or the radial menu.
- **OFFROAD page:** comes up on the centre screen by itself while the level is on; you can also pin it ([chapter 11b](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls)).
- **Sliders:** Tuning > Suspension > Self-Leveling > "Offroad Level Lift" (0-75 mm, 0 = no offroad level) and "Rebound Travel" (80-100 mm). With a lift, any model gets the level, hill descent control and the page. Above about 55 mm it needs the longer rebound travel.
- **Parts:** "Offroad Underbody Protection (Steel Skid Plate)" in the undertray slot, with the sub-slot "Front Underride Guard".

### What changed during development

- After my first drives the level did not come back once it had lowered itself: a reset had switched it off silently. The selection now survives a reset.
- Hill descent control had no key at first, and an OFF was forgotten when the car lowered itself at speed. I like that it arms itself with the offroad level, but when I switch it off I want it to stay off.

**Known limits:** the differential preset and the centre clutch preload have only run on flat test ground so far; I have no measurements from loose ground or a steep climb. Hill descent control is tested on dry slopes only, not on ice. With a trailer only the car's own brakes hold the speed. Hits on the bumper corners and steep banks at speed are not tested. When the car rolls backwards in D, hill descent does not act.

---

[← 8b. Chassis: active rear-axle steering](8b-Chassis-active-rear-axle-steering) · [9a. Towing: self-leveling, trailer mode and trailer braking →](9a-Towing-self-leveling-trailer-mode-and-trailer-braking)
