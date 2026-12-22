# 1a. P2 hybrid drivetrain: layout and hardware

Pull away in COMFORT and the wagon moves off in silence, only the e-machine's whine rising with speed. Ask for more and the engine joins in without a jolt; floor it and both push through the same eight gears. Lift off and the same e-machine turns momentum back into charge. All of it comes from one part in the transmission slot: a complete hybrid module in place of the stock 8-speed.

![Block diagram on a dark background. Top row: driver inputs (Driving Experience COMFORT / ECO PRO / SPORT, EV modes AUTO EV / MAX EV / BATTERY CONTROL, recuperation OFF to HIGH, DSC / DTC, launch control) feed the VCU. The VCU handles strategy, the engine start sequence CRANK-SYNC-ENGAGE-BLEND, the sportiness index, SOC bands, EV creep, hill descent control, launch control with a 290 Nm generator load, torque coordination and the system torque cap of 680 / 820 / 950 Nm plus 0 / 100 / 220 / 370 Nm per e-boost stage. Next to it sit the other controllers. Dashed control lines run to the drivetrain row: combustion engine table (30e 2.0 four-cylinder 188 kW / 362 Nm, 40e 3.0 six-cylinder 220 kW / 447 Nm, 40e Performance 415 kW / 704 Nm, 35d 3.0 six-cylinder 230 kW / 637 Nm, 35d Performance 369 kW / 888 Nm; the Performance engines are also in the Rear Steer, Hauling, Offroad and Plus models), K0 disconnect clutch 1150 Nm (open = EV), P2 e-machine with stages 0-3 (265 to 500 Nm, 83 to 200 kW; Plus models stage 3, all others 0), torque converter (stall 1.7, lock-up 1520 Nm), 8-speed automatic (4.714 to 0.667, own shift programs), transfer case (RWD pass-through or xAllrad 3000 Nm clutch, AWD / 2WD), front axle 2.81 (Offroad 3.15, xAllrad only) and rear axle 2.81 (30e and Offroad 3.15) with a multi-plate LSD (OPEN, SPORT, TRACK, DRIFT, OFFROAD). Coloured arrows show engine, electric, recuperation and crank flows. Bottom row: 50 l fuel tank, 850 W PWM electric fan fed from the battery, HV battery 13.5 kWh with a 7.2 kW charge port and discharge / charge limits of 95/55 to 225/95 kW per stage, an optional 1.5 kW air compressor, and a legend of the energy-flow states ELECTRIC, HYBRID / BOOST, SAILING, RECUPERATION and CHARGING.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-p2-drivetrain.png)

*The P2 drivetrain at a glance: the engine, the K0 clutch, the e-machine on the gearbox input shaft, the torque converter, the 8-speed automatic, rear-wheel drive or xAllrad, and the limited-slip rear differential, with the VCU above and both energy stores below.*

![Block diagram of the BeamNG powertrain device chain](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-device-chain.png)

*How the P2 drivetrain is built inside BeamNG: the powertrain device chain from engine to wheels and the controllers that drive each device.*

### The idea

"P2" says where the e-machine sits: between engine and gearbox, on the gearbox input shaft. Production plug-in hybrids built around a conventional automatic use this layout, and it is what makes them drive like real cars:

- **The e-machine gets all eight gears.** First gear and the converter multiply its torque for a strong electric pull-away; eighth keeps it efficient when cruising.
- **The engine can be decoupled completely.** The K0 clutch separates it: no drag in EV driving or sailing, and the e-machine restarts the engine on the move by slipping K0.
- **One shaft does everything.** Boost, recuperation and charging from the engine all run through the same gears.

The layout has catches, and the mod keeps them: engine and e-machine push in series on one shaft, the e-machine spins along whenever K0 is closed, and only the gearbox can reverse. Part b shows the protection each one gets.

The other half of the idea is control. In a stock car the pedal opens the throttle. Here it is only a request to a vehicle control unit (VCU), a Lua controller that owns every actuator: engine throttle, K0, e-machine drive and recuperation torque. Only a single owner can make starts, hand-overs and boost seamless.

### How it works

The chain, front to back:

- **Engine** with its ECU (mod ECUs on the six-cylinders, the stock ECU on the 30e; part b), throttled by the VCU, not by your foot.
- **K0 disconnect clutch**, rated 1150 Nm.
- **E-machine**, 1:1 on the gearbox input, 265-500 Nm depending on the e-boost stage.
- **Torque converter**, stall ratio 1.7, lock-up 1520 Nm from 2nd gear.
- **8-speed automatic**, 4.714 to 0.667, reverse 3.317, with the mod's own shift program ([chapter 6](6a-8-speed-shift-program-programs-maps-and-torque-first)).
- **Transfer case**: stock RWD part, or the xAllrad part on the all-wheel-drive models.
- **Rear axle** with a multi-plate limited-slip differential: 2.81 on the six-cylinders, 3.15 on the 30e and the two Offroad models.

Every frame the VCU's torque coordinator caps the pedal request at the system torque cap, shapes it into one jerk-limited torque total and splits that into an engine share and an e-machine share. The engine share becomes an exact throttle position by inverting the stock engine's own torque model, friction and engine braking included. If a core module fails to load, a failsafe keeps the car drivable. The module reuses the stock transmission slot, node and 8-speed mesh; no base-game file is overridden.

### The e-machine is a real device

It is not a force that a script applies to the wheels, but a device in BeamNG's powertrain physics, with its own inertia, torque maps and energy accounting against the battery. The game's stock electric motor is built as the last device of an EV driveline; placed between engine and converter, it crashed the engine on spawn. So the mod has its own device type. It passes the K0 torque through, adds its own, integrates its own shaft speed and looks like an engine to the converter and like a clutch to the engine. DSC can trim it exactly like the engine.

<details><summary>The e-machine in numbers</summary>

- Map: 500 Nm flat to 3500 rpm, then about 200 kW constant power up to 10000 rpm. The e-boost stage decides how much of it you get.
- Recuperation up to 95 kW / 300 Nm, fading out below 600 rpm. Efficiency 0.94; like the stock electric motor it books recuperated energy as work / 0.94, about 6 % more generous than physics.
- A per-tick fill loop cancels K0 crank torque and turbo lag ([chapter 3b](3b-Engine-start-without-a-jolt-torque-coordinator-fill-loop-and-switching-off)); since my third round of test drives a speed floor holds the converter at idle for EV creep, like an idle governor ([chapter 2b](2b-Operating-strategy-EV-modes-torque-split-creep-and-consumption)).

</details>

### K0: the clutch that makes it a hybrid

Open, the car drives electrically or sails with the engine stopped. Slipping, it lets the e-machine drag the engine up to speed while rolling. Closed, both drive. The HUD shows "K0 OPEN", "K0 SLIP" or "K0 CLOSED".

K0 sits upstream of the e-machine, so it only carries engine torque: 1150 Nm is 1.3 times the torque of the strongest engine. The rating is fixed on purpose. In BeamNG it is a slip threshold, not a gain: a higher rating changes nothing, a lower one would let the strongest engines (up to 888 Nm) slip the clutch at full load.

Undamped, the clutch spring rang against the engine at idle and at cruise; strong torsional damping now does the job of a dual-mass flywheel ([chapter 3b](3b-Engine-start-without-a-jolt-torque-coordinator-fill-loop-and-switching-off)).

### Converter and gearbox

The converter earns its place: automatic-style creep (also electric), a soft pull-away, torque multiplication for the e-machine from standstill, and a base for launch control to preload against. Its lock-up holds 1520 Nm, the highest reachable system cap (1320 Nm) plus 15 %; the stock converters slip above 540 Nm (petrol) or 500 Nm (diesel). So the cap is the only limit, and every boost stage arrives as thrust. Lock-up also closes in recuperation so the braking torque reaches the wheels. Forward ratios match the stock 8-speed.

### Battery, tank and driveline

The fuel tank slot holds a combined part: the stock-size 50 l tank (petrol or diesel) plus a 13.5 kWh battery, modelled as 150 kg under the rear floor with mounts that can break in a crash (no visible mesh). About 106 kg sit on the rear axle, so the rear springs go from 33000 to 37000 N/m. The battery charges by recuperation, from the engine (BATTERY CONTROL, also at a standstill in P or N) and at the game's charging stations ([chapter 2b](2b-Operating-strategy-EV-modes-torque-split-creep-and-consumption)), and it powers the 850 W radiator fan and the optional trailer compressor. Protection bands reduce e-power below 20 %, stop recuperation into a full pack and start the engine below 8 % ([chapter 2b](2b-Operating-strategy-EV-modes-torque-split-creep-and-consumption)).

With the e-machine ahead of the gearbox, all-wheel drive needs no electric axle: the xAllrad transfer case sends e-torque forward like engine torque. It is the stock AWD unit plus a true front-axle disconnect, because with only the clutch actuator off, the stock AWD logic could still engage it on oversteer. On overrun the clutch opens, so the xAllrad models recuperate through the rear axle.

The six-cylinders run a 2.81 axle (front and rear on xAllrad): about 1530 rpm at 100 km/h in 8th instead of about 1720 rpm with the stock 3.15. The price, about 11 % less tractive force per gear, is covered by low-end torque and the e-machine. The four-cylinder 30e keeps 3.15. The two Offroad models use 3.15 front and rear as well, which makes up for their taller tyres.

### Using and tuning it

- **Vehicle Config > Transmission:** "ETK 854 ActiveHybrid Powertrain (P2, 8AT)" with the sub-slots Transfer Case and E-Boost Stage (the converter is built in).
- **Fuel Tank:** "P2 Hybrid Fuel Tank + HV Battery (50L + 13.5kWh)", a diesel version on the 35d models. The hybrid powertrain needs it. Both parts fit your own ETK 800 configs, but only the shipped ones are tested.
- **Tuning > Chassis > Battery SOC** sets the starting charge (default 80 %).
- **Tuning > Hybrid System > Transmission > Converter Lock-Up Speed** (700-2500 rpm).
- "Startup Drive Mode" (Hybrid System > Drivetrain) sets the AWD/2WD mode after spawning ([chapter 7b](7b-Driving-dynamics-limited-slip-differential-and-xAllrad)).

![Cutaway side view of a generic estate car on a dark background, front to the left, with numbered callouts. 1 P2 hybrid module behind the engine (K0 clutch 1150 Nm, e-machine 265-500 Nm / 83-200 kW, torque converter lock-up 1520 Nm, 8-speed). 2 HV battery 13.5 kWh (150 kg) plus 50 l fuel tank under the rear seat. 3 engine ECUs with system torque cap 680 / 820 / 950 Nm. 4 cooling package at the front (radiator 5400 W/K, 850 W PWM fan, 101-105 °C at standstill). 5 multi-plate LSD rear differential. 6 dashed xAllrad transfer case with front propshaft (all xAllrad and Plus models). 7 adaptive dampers and rear self-leveling (up to 55 mm). 8 sport steering (450° instead of 510°). 9 sway bars 29 / 16 mm. 10 tow hitches (2.0 t EU, 3.5 t heavy duty, own ball + pintle hook, trailer stability), fitted on five models. 11 workshop cargo with an own 1.5 kW air compressor and 40 l reservoir. 12 DSC / DTC parts. 13 instrument cluster and centre screen with views and control panel. 14 HUD and Actions apps, shown as a small inset. 15 rear-axle steering (up to 3° opposite below about 60 km/h, up to 1.5° the same way above). 16 offroad level, body about 65 mm higher, with hill descent control (Alt+I), on the Offroad and Plus models. 17 steel underbody guard with front underride guard, Offroad models only. 18 charge port flap on the left front wing, 7.2 kW at freeroam stations. Eighteen cards below explain each callout and name the stock part it replaces. A bottom strip lists stock parts chosen differently (final drive 2.81 on the six-cylinders, 3.15 on the 30e and Offroad models; tyres 245/40 R18, Offroad 235/60 R17, Plus 245/35 R19; paddles, speed limiter delete, adaptive power steering, ttSport / Stage 3 turbo and carbon-ceramic brakes on the Performance models, steel on the Offroad models) and the mod's own 3D models: ball + pintle hook, compressor, charge flap, front guard and tailgate letterings. Body and interior are otherwise stock, and no base-game file is overridden.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-vs-stock.png)

*What the ActiveHybrid changes on the ETK 800: eighteen groups of new parts, from the P2 hybrid module and HV battery with charge port to rear-axle steering, offroad level, underbody guard, towing kit and cockpit displays. Every change is a part in an ETK 800 slot or in a sub-slot of the mod's own parts, and no base-game file is overridden.*

### What changed during development

- **Reverse:** in R the e-machine fought the engine and the car barely moved, until it was made to always turn forward. An automated test guards it.
- **DSC:** at first DSC trimmed the engine while up to 500 Nm of e-torque kept pushing. Now the e-machine follows the same trim.
- **Units:** an 80 kW recuperation limit was read as 80 MW, giving a dead-flat 180 Nm curve; now 95 kW / 300 Nm.
- **Ratings:** K0 went from 800 to 1150 Nm and the lock-up from 700 to 1520 Nm, together with the e-boost cap bonus (part b).
- **K0 heat budget:** the clutch ringing filled the slip-energy budget, so every engine start silently fell back to the 12 V starter. Damping plus a budget that counts only real slip fixed it; in the final test runs all 60 starts on the 40e and all 58 on the 35d were fault-free.
- **Empty battery:** spawned at 0 % charge, the e-machine used to stay disabled for good, because the pack was only registered while it held energy. Since v1.0.0 it is registered by capacity and works as soon as there is charge.

---

[← Home](Home) · [1b. P2 hybrid drivetrain: power, limits and engines →](1b-P2-hybrid-drivetrain-power-limits-and-engines)
