# 12a. Under the hood: tuning reference

Everything the mod lets you change without opening a file lives in the game's own Tuning menu, in plain English since v1.0.0. The hybrid sliders sit in a new category, **Hybrid System**; the suspension, differential and cargo sliders slot into the categories you already know from the base game. Change a value, press Apply, drive. Part b is for modders and for the curious: the data interface, the safety net and how the mod was tested.

### The idea

Every slider starts at the value the car was developed and tested with. Where a configuration stores its own value (converter lock-up 1000 rpm on the 35d lines and 1300 rpm on the 40e Performance, toe and camber), resetting the slider returns the base default, not that configuration's value. Some things are deliberately not sliders: the system torque cap, the rev guard and the battery limits. They protect the drivetrain and the control logic, and I did not want the car to be tunable into breaking its own rules. If you want more e-machine power, the e-boost stage parts are the intended way.

### Hybrid System

| Slider | Default (range) | What it does |
|---|---|---|
| E-Boost Stage (Tuning Slider Part Only) | 0 (0-3) | Only with the part "E-Boost: Tuning Slider (Freely Adjustable)"; fixed stage parts override it. 0 = 265 Nm / 83 kW up to 3 = 500 Nm / 200 kW. Can be re-applied mid-session |
| Recuperation Strength | 100 % (50-200 %) | Scales the lift-off levels LOW 0.5 / MED 1.2 / HIGH 2.2 m/s² |
| Sailing (0 = Off, 1 = On) | 1 | 0 keeps the engine coupled when you lift off |
| EV Creep (0 = Off, 1 = On) | 1 | 0 = creep only with the engine coupled, as in v0.9.1 |
| EV Pedal Zone COMFORT | 45 % (30-65 %) | Pedal travel that asks only for the e-machine in AUTO EV |
| EV Pedal Zone ECO PRO | 80 % (40-85 %) | The same for ECO PRO; the 5 % full-EV plateau and the instant-start point follow it, kickdown stays above 95 % |
| Converter Lock-Up Speed | 1200 rpm (700-2500) | With the engine coupled: turbine speed at which the lock-up clutch is fully closed; it opens again 350 rpm lower, but never below 1.3 times idle (35d: about 910 rpm). With the engine off, fixed 800 / 500 rpm apply. The 35d lines ship with 1000, the 40e Performance with 1300 |
| Shift Map Offset (8HP logic) | 0 (-300 to +400 rpm) | Moves all part-load shift points; negative = lower revs, protection limits stay |
| Driving Style Adaptation (8HP logic) | 100 % (0-150 %) | 0 % = fixed shift maps, 150 % = reacts more strongly to a sporty style |
| Downshift / Upshift RPM (Part Load) | 1100 / 1900 rpm | Fallback only, used when the shift logic is not active |
| Launch Control: E-Machine as Load (0 = Off, 1 = On, 2 = Gasoline Only) | 1 | 1 = engine at full load against the brakes while the e-machine absorbs the surplus as a generator, so boost builds; 2 = generator load on petrol engines only; 0 = engine throttled to the holding limit |
| Startup Drive Mode (0 = xAllrad AWD, 1 = 2WD Rear) | 0 | xAllrad configs only; switch in game with `Alt+W` |
| Startup Driving Experience (0 = COMFORT, 1 = ECO PRO, 2 = SPORT) | 0 | Start-Up Modes (new in 1.2.0): the Driving Experience of a freshly spawned car |
| Startup EV Mode (0 = AUTO EV, 1 = MAX EV, 2 = BATTERY CONTROL) | 0 | The same for the EV mode |
| Startup Recuperation Level (0 = OFF, 1 = LOW, 2 = MED, 3 = HIGH) | 2 | The same for recuperation; SPORT uses its own level ([chapter 4a](4a-Sailing-and-recuperation-sailing-and-the-four-levels)) |

The three start-up sliders only count when the car is spawned or when you change them. A reset keeps the modes you are driving in, and so does a reload of the same configuration.

**Chassis > Rear-Axle Steering** (only with the rear-axle steering part, [chapter 8b](8b-Chassis-active-rear-axle-steering)):

| Slider | Default (range) | What it does |
|---|---|---|
| Active Rear-Axle Steering (default at spawn) | 1 (0/1) | Mode at spawn: 1 = on, 0 = OFF (rear wheels straight). Switch in game with the R-STEER row |
| Max. Rear Steering Angle | 3.0° (1.0-3.0°) | Largest opposite-direction angle at low speed and full lock; 3.0° makes the turning circle about 0.6 m smaller. Trailer mode is limited to 1.0° |
| Same-Direction Steering at Speed | 100 % (0-150 %) | Scales the same-direction steering above about 60 km/h (40 km/h in trailer mode); 0 % = rear wheels straight at speed |
| Stability Assist via Rear Steering (default at spawn) | 1 (0/1) | Mode at spawn when the system is on: 1 = ON + DSC, 0 = ON NO DSC. No effect with DSC OFF |

The trailer stability function has no sliders; its calibration sits in the two hitch parts ([chapter 9c](9c-Towing-trailer-stability)).

<details><summary>Suspension, chassis and alignment sliders</summary>

| Slider | Default (range) | Notes |
|---|---|---|
| Front / Rear Spring Rate | 30000 / 37000 N/m (24000-40000 / 30000-48000) | Stock 26000 / 33000; preload follows, ride height stays |
| Front / Rear Ride Height (vs. Stock) | -0.010 m each (-0.030 to +0.015 / +0.020) | About -0.030 front / -0.020 rear matches ttSport |
| Front / Rear Bump Damping (Base) | 5300 / 5000 (3500-9000) | Base = 100 % (the ECO PRO level; COMFORT runs 90 %, SPORT 140 %); stock 4000 |
| Front / Rear Rebound Damping (Base) | 8000 / 7700 (5000-12000 / 5000-11000) | Stock 6900 / 6800 |
| Front / Rear Anti-Roll Spring Rate | 52600 / 20360 N/m (36000-68000 / 10000-28000) | 29 / 16 mm bars, stock 27 / 14 mm |
| Damping COMFORT / ECO PRO / SPORT / Trailer Mode | 90 / 100 / 140 / 115 % (80-150 %) | Share of the base damping; the trailer value is a floor |
| Rear Self-Leveling | 1 | 0 = static spring preload |
| Max. Leveling Lift | 0.055 m (0-0.060) | Covers about 250-270 kg in the boot |
| Trailer Mode Lift | 0 m (0-0.020) | Extra rear lift in trailer mode |
| Leveling Rate at Standstill | 4 mm/s (1-10) | Fixed 1 mm/s while driving |
| Offroad Level Lift | 0 m (0-0.075) | New in 1.2.0; the Offroad and Plus models ship with 0.065. 0 = no offroad level ([chapter 8c](8c-Chassis-offroad-level-underbody-protection-and-hill-descent-control)) |
| Rebound Travel | 0.08 m (0.08-0.10) | New in 1.2.0; the Offroad and Plus models ship with 0.10 |
| Steering Wheel Angle to Full Lock | 450° (380-540) | Stock 510°; lower = more direct |
| Fuel Volume / Battery SOC | 50 l / 80 % | Spawn values, restored by a reset |
| Toe Adjust, Toe Left/Right Trim | stock sliders | The configs ship 0.9993 toe instead of 0.9997 |

</details>

<details><summary>Differential and cargo sliders</summary>

| Slider | Default (range) | Notes |
|---|---|---|
| Power / Coast Lock Rate (SPORT / DTC) | 60 / 20 % (0-100 %) | Rear multi-plate LSD; 100 % = locked under load |
| Power / Coast Lock Rate (DSC OFF, SPORT, RWD) | 100 / 70 % | The drift setting, also with xAllrad in 2WD |
| Pre-load Torque (DSC OFF, SPORT, RWD) | 150 Nm (0-400) | Locking torque without drive torque |
| Slip Hold Lock (Drift) | 1 | Up to 1000 Nm extra lock at high slip, held through a brief lift |
| Full Lock on Slip in DTC Too (RWD/2WD) | 1 | Opens at once when DSC brakes a wheel, then waits 0.5 s |
| Compressor / Hydraulic Unit / Toolbox Mass | 60 / 120 / 40 kg | Workshop cargo only |
| Initial Air Pressure | 8.5 bar (0-8.8) | Reservoir at spawn; compressor cuts in at 7.2, out at 8.6 bar |
| Compressor Power | 1.5 kW (0.5-3.0) | Drawn from the HV battery |

</details>

### Using and tuning it

- **More EV in COMFORT:** raise "EV Pedal Zone COMFORT". You give up torque per centimetre of pedal, not top end: full throttle stays full throttle.
- **Stronger lift-off braking:** "Recuperation Strength" scales all three levels at once; 200 % doubles them.
- **Calmer automatic:** a negative "Shift Map Offset"; "Driving Style Adaptation" at 0 % stops the gearbox from reading your mood.
- **Drift setup:** the DSC OFF lock rates only apply in SPORT with DSC OFF and rear drive.
- **Engine-only launch:** "E-Machine as Load" = 0. Softer, because the turbo has little boost at the release.
- Launch control's brake guard and auto-arm are jbeam controller arguments, not menu sliders.
- **Known effect of the torque cap:** on the 35d at low revs the last part of the pedal travel adds no torque ([chapter 2a](2a-Operating-strategy-two-mode-axes-engine-start-and-stop)). That is the cap at work, not a slider you missed.

### What changed during development

My first test drives added the two EV pedal zones (ECO PRO then defaulted to 55 %). The second round added "E-Machine as Load" and the air-supply sliders. The third brought "EV Creep", the seven LSD sliders and the new ECO PRO pedal map with its 80 % zone. v0.9.0 and v0.9.1 still had German titles; v1.0.0 translated them all but kept every internal variable name, so saved configs keep their values. 1.1.0 added the four Rear-Axle Steering sliders. Since the R-STEER selector exists, two of them only set the mode at spawn, and the assist defaults to on (it started as an experimental option, off by default). 1.2.0 added the three start-up modes, the offroad level lift and the rebound travel.

---

[← 11b. Cockpit: instrument cluster, centre screen, display views, control panel and controls](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls) · [12b. Under the hood: data interface, robustness and testing →](12b-Under-the-hood-data-interface-robustness-and-testing)
