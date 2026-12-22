# 2b. Operating strategy: EV modes, torque split, creep and consumption

Part a was about when the engine runs. This part is about energy: what the three EV modes do with the battery, how the engine and the e-machine share the work, how the car creeps without the engine, and what the battery and the tank deliver.

![Dark technical diagram with six panels in a 3 by 2 grid. Each panel shows the same small drivetrain: fuel tank, engine, K0 clutch, e-machine with the battery below it, 8-speed gearbox and rear wheels. Coloured arrows show the energy flow. ELECTRIC (blue): battery to e-machine to wheels, K0 open, engine off. HYBRID (amber): fuel to engine through the closed K0 to the wheels, a thin dashed blue fill arrow from the battery. BOOST (orange): amber engine flow and a thick blue battery flow run side by side to the wheels. SAILING (light blue): K0 open, everything off, the wheels roll freely and no arrows are active. RECUPERATION (green): wheels to gearbox to e-machine to battery. CHARGING / BATTERY CONTROL (green): the engine drives the e-machine as a generator into the battery, with dashed amber arrows to the wheels while driving. Each panel has the HUD and cluster label, a state line, one sentence on when the phase happens and its key numbers. Along the bottom: the VCU phase priority order (SAILING, CHARGING, RECUPERATION, HYBRID, ENGINE, ELECTRIC) with the BOOST and READY rules; three side states (EV creep, launch preload with a generator load of up to 290 Nm, engine start through the slipping K0); and an arrow-colour legend.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-energy-flow-states.png)

*The six operating phases of the ETK 854 ActiveHybrid: which parts carry energy, in which direction and when, shown in the same colour code as the HUD and instrument cluster.*

### MAX EV: electric means electric

In MAX EV the engine never starts, not on kickdown and not at high speed, and the whole pedal belongs to the e-machine. There is no EV speed limit; the e-boost stage sets top speed and pull (83 kW at stage 0). The real car would still wake the engine near full pedal. I made it stricter on purpose: a driver who selects pure electric gets pure electric. In testing, 3 s of kickdown left the engine off, and 12 s of full pedal from about 65 km/h took all seven models of v1.0.0 to 113-120 km/h on 82 kW without a single engine start.

The only exit is battery protection. Below 8 % the engine starts, the mode switches to AUTO EV and the message "Battery critical - AUTO EV" says so. This switch used to sit at 3 %, which was never reached because the engine already charged from 8 %: the car drove 45 s on the engine with MAX still on the display. SPORT overrides MAX EV.

### BATTERY CONTROL: save it for later

BATTERY CONTROL charges the battery to a target (default 90 %, adjustable 10-100 %) and then holds it. The default sits above the 80 % spawn charge on purpose: "hold the current level" would make the mode look broken on a fresh car. Recharging starts 3 points below the target.

- **On the move:** load-point raising. The engine works a little harder and the e-machine absorbs the surplus: about 10 kW on the 40e at 85 km/h in 8th, +1.2-1.5 % per minute.
- **P at a standstill:** quiet park charging, engine held at about 2200 rpm against 80 Nm, about +3.7 % in 90 s.
- **N at a standstill:** the fastest charge, about 45-48 kW at 2350-2500 rpm, roughly +6 % per minute on the 35d.

At or above the target the engine carries the car whenever you drive; it switches off when you lift below 8 km/h, at a standstill and while sailing, and apart from EV creep there is no electric driving in this mode. Behaviour very close to a full pack has not been verified. Besides recuperation and the engine, the pack also charges at the game's charging stations (below).

### Who does the work

When both machines drive, the split follows the Driving Experience. In COMFORT the engine leads and is blended in gently. In ECO PRO the e-machine carries up to 80 % of its capacity so the engine works less, fading out between 35 and 20 % charge and between 105 and 120 km/h. In SPORT the engine carries the base load and the e-machine fills turbo lag and shift gaps and boosts on top. Below 20 % charge every mode leads with the engine.

The total is one jerk-limited torque ([chapter 3b](3b-Engine-start-without-a-jolt-torque-coordinator-fill-loop-and-switching-off)) under the system torque cap ([chapter 1b](1b-P2-hybrid-drivetrain-power-limits-and-engines)). The electric share is trimmed first, so reaching the cap feels like boost tapering off, not a hole. Whatever the e-machine cannot deliver goes to the engine.

Above the EV zone, with the engine coupled, the pedal is read as a wheel-torque request: at low revs the delivered torque is raised by up to 1.8 times, so the early upshifts of the torque-first shift maps cost no acceleration ([chapter 6a](6a-8-speed-shift-program-programs-maps-and-torque-first)). Inside the EV zone it does nothing.

### EV creep with standstill hold

With the engine off, the car creeps in D, S, M (1st and 2nd) and R like an automatic with an idling engine, at about 6 km/h (measured 5.75 / 6.19 km/h, 40e / 35d). Hold the brake or the handbrake at a standstill, and after 0.3 s the e-machine stands completely still: no current, no whine at the lights. Lifting off in OFF, LOW or MED rolls you smoothly into creep; going forward, HIGH stays one-pedal with hold (in R the car also creeps in HIGH).

![EV creep control loop and state machine](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-ev-creep.png)

*EV creep with a virtual idle: the e-machine holds the converter pump at idle speed so the car creeps like an automatic with the engine off; HOLD at a standstill on the brake.*

I wanted the car to creep like any automatic. Before my third round of test drives it crept only through the idling engine, so the strategy kept the engine running near a standstill whenever in doubt. Now the e-machine acts as the idle governor and holds the converter pump at engine idle speed (35d 700 rpm, 40e and 30e 650 rpm). Creep torque and speed come out of the game's own converter physics, exactly as with the engine. The hold copies the standstill decoupling of production 8-speed automatics, and the engine is never kept running just to creep.

Limits: no hold when the car points uphill in the direction of travel on a grade above 5 % (the e-machine then keeps idle speed, about 3 kW while braked) and no EV creep with the arcade gearbox. The automated creep test passes on both test engines (on the 35d in a re-run after a test-start fix). Switch it off under Hybrid System > E-Machine > "EV Creep (0 = Off, 1 = On)".

### Battery bands

The 13.5 kWh pack spawns at 80 % ("Battery SOC" slider in the Chassis tuning). Electric power falls below 20 % (half at 10 %, none at 5 %), recuperation tapers off above 95 %, the engine is forced on below 8 %, sailing needs at least 10 %, and below 5 % electric driving is locked for 30 s. A power reduction in cold weather is planned but not active: the battery gives full power at any outside temperature. Graded bands keep the drive smooth as the pack empties, and the forced start at 8 % sits above the 5 % lockout, so the engine is already charging before electric drive is cut.

### Charging at a station

![Charge port flap and charging display](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/charging-view.jpg)

*The charge port on the left front wing and the charging display at 7.2 kW*

The game's charging stations have always worked with this car, but they fill the pack in a single step. I wanted to see it charge. Since 1.2.0 every model has a charge flap on the left front wing, painted in the body colour, and a parked car charges like a real plug-in wagon of this class.

Park at a station in freeroam, switch the car off and start charging as usual. For 3 s the centre screen shows CONNECTING, then CHARGING with the power, the charge, the time remaining and the time of day when it will be done. The power is 7.2 kW and tapers off above 90 % charge. The cluster shows its own charging view and the HUD a chip ([chapter 11b](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls)). A full charge from 20 % takes about 97 minutes in real time.

You do not have to wait. As soon as you switch the car on or it rolls, the missing rest is credited at once, so you never get less energy than the station would have given you without the mod.

**Limits:** the charging session exists in freeroam only; in career mode the stations work exactly as in the base game. With the car switched on, a station fills the pack at once, as before. The flap does not open and there is no cable. With the wide front wing, choose the part "Charge Port Flap (Left Front Wing, Flared)", or the flap sits too deep in the metal.

### Fuel consumption

The base game's burn-efficiency tables peak at 0.51 (petrol) and 0.49 (diesel), which no production engine reaches; with them a hybrid's fuel saving would mean little. The mod's own engine computers keep the shape of each table but scale the level to a modern turbo six, about 0.38 petrol and 0.43-0.44 diesel. Steady cruise with the engine held on, flat road:

| l/100 km | 100 km/h | 130 km/h |
|---|---|---|
| 35d | 5.5 | 6.8 |
| 40e | 8.4 | 10.6 |
| 30e | 6.6 | 9.8 |

The diesel is close to the premium diesel wagon it is modelled on (about 5.8 / 7.5). The 40e is about 20 % thirstier than the real car it is modelled on (about 7.0 / 9.0). The 30e uses the base game's engine computer and table, so its figures are plausible but come from an optimistic table. The Performance models have not been measured since I raised their full-load efficiency (a cooling measure). Mixed-cycle consumption and electric range are not measured yet. The on-board computer shows instantaneous and average consumption and the fuel range.

### Using and tuning it

`Alt+B` selects BATTERY CONTROL, `Alt+PgUp` / `Alt+PgDn` move the target by 10 points, and the Actions app's SOC row moves it by 5. The HUD marks the target on the battery bar. Tuning: "EV Creep", "Battery SOC" and "Fuel Volume" (0-50 l); the e-boost stage is chosen in the E-Boost Stage slot.

### What changed during development

- **September 2026 fixes:** the MAX EV switch-over moved from 3 to 8 %. The BATTERY CONTROL load calculation had read K0 torsional ringing as load; after the fix and a doubled charge gain the 40e charges 10 kW instead of 5 kW at 85 km/h.
- **Test drives, round 2:** pedal as a wheel-torque request in ECO PRO and COMFORT.
- **Test drives, round 3:** EV creep with standstill hold, the ECO PRO e-machine share fixed to fade at 105-120 km/h, demandComp for SPORT at light pedal ([chapter 6a](6a-8-speed-shift-program-programs-maps-and-torque-first)), higher full-load efficiency for both Performance engine computers.
- **v1.0.0:** the target keys `Alt+PgUp` / `Alt+PgDn` did not work in v0.9.1; they do now.
- **1.2.0:** charge flap and charging session. The charge display on a nearly empty battery is right again: below 1.5 % the HUD could read 100-150 %.

![Hybrid instrument cluster in the cockpit](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/cluster-overview.jpg)

*The hybrid instrument cluster: READY needle, battery, EV range and on-board computer*

![Centre screen energy-flow page](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/cluster-centre-screen.jpg)

*Energy flow on the centre screen with the xAllrad front axle and a 15-minute energy history*

---

[← 2a. Operating strategy: two mode axes, engine start and stop](2a-Operating-strategy-two-mode-axes-engine-start-and-stop) · [3a. Engine start without a jolt: the start sequence →](3a-Engine-start-without-a-jolt-the-start-sequence)
