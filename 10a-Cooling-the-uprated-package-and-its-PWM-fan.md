# 10a. Cooling: the uprated package and its PWM fan

Stop the 40e, choose BATTERY CONTROL, select N and let it fast-charge. The engine settles at about 2500 rpm while the e-machine loads it like a dyno, and for a while nothing happens. Once the coolant passes 105 °C the radiator fan spins up with a clear electric whir, pulls the temperature down to 101 °C within about a minute and runs down again. On the move you will rarely hear it. Push the car really hard while it stands and faint steam drifts out of the gap in front of the bonnet, long before the game's own boil-over.

Fitted on the 30e, 40e and 35d; the Performance models get a stronger version (part b).

![Dark technical schematic, four parts. Main line chart: fan duty (0-100 %) against coolant temperature (95-123 °C). While heating up, the duty is 0 until 105 °C, jumps to 35 %, stays flat to 106.8 °C, then rises 12.5 % per K to 100 % (850 W) at 112 °C. While cooling down, 35 % is held down to 101 °C (after at least 30 s of running), so a shaded band from 101 to 105 °C marks the standstill regulation band. A grey dashed loop shows driving above about 22 km/h: the fan stays off until 110 °C and switches off again below 108 °C. From 114 °C a red-tinted zone marks the base-game fan stage taking over as a failsafe, and above 120 °C the coolant boils over. A strip above the chart shows steam wisps at standstill: faint from 106 °C (fan on), light from 110 °C, heavy from 115 to 119 °C. A right-hand axis maps duty to the HUD chips FAN 1/2/3. White dots mark points measured in game. Top-right panel: measured standstill-charging cycle on the B58 at 15 °C. The fan runs 51 s and pulls the coolant from 106.4 to 101.0 °C, stays off 67 s until 105.0 °C, about 43 % on-time, up to 29.4 kW of extra cooling. Middle-right table for 35/50/75/100 % duty: coolant 105-106.8/108/110/≥112 °C, airflow 2.85/3.35/4.17/5.0 m/s, fan power 158/256/495/850 W, drawn from the battery 176/284/550/944 W, extra cooling at standstill 29.1/41.5/60.4/78.6 kW, HUD FAN 1/1/2/3. Bottom panel on the Performance cooling package. An offline replica of 600 s at full load: with the standard package the coolant passes 120 °C after 15-47 s (B58S) and 23-215 s (N57S); with the Performance package there is no event. The package adds a 4600 W/K auxiliary radiator that uses ram air only and a 240 W/K oil cooler that opens at 110 °C oil. A line chart of radiator capacity against road speed shows Performance 7874, standard 4252 and stock ETK 3496 W/K at 250 km/h, the same at standstill, and +85 % at speed.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-cooling.png)

*The 850 W PWM radiator fan stays off until 105 °C, starts at 35 % straight away and rises steplessly to 100 % at 112 °C. At standstill it holds the coolant between 101 and 105 °C, and on the move it stays off until 110 °C. The Performance models add an auxiliary radiator fed only by the airflow while driving, plus an oil cooler, for long full-throttle runs. These figures come from an offline replica of the game's thermal model; the in-game test is still pending.*

### The idea

A plug-in hybrid creates a cooling problem the standard ETK 800 never faces. When it fast-charges in N, the car stands still while the engine runs at 2200-3000 rpm and the e-machine brakes it with up to 180 Nm: about 46-49 kW of shaft power (measured) with zero ram air. The design heat balance put roughly 50-54 kW through the radiator. With the stock ETK radiator the coolant would settle at 103-109 °C at 25 °C ambient and 113-119 °C at 35 °C, a hair below the 120 °C where the game starts boiling coolant out.

My first feedback was blunt: "Surely the electric fans should run at standstill too, like on the real car [...] At standstill it overheats while charging [...] Fit the better radiator as standard." The charging strategy stayed; the cooling system now behaves like a production car's, with a stronger radiator and a brushless PWM fan (modelled at 850 W) commanded steplessly instead of switched on and off.

The radiator size is a deliberate trade-off: 22 % stronger than stock, but below the game's High Performance, ttSport and race radiators. In the base thermal model a radiator sheds 10 % of its rating even with no airflow and no fan. From about 6000 W/K that floor alone would carry the standstill charge in mild weather and the fan would never run. A real car's fan does run there, so the radiator was sized to need it.

### How it works

The part copies the stock ETK radiator (same mesh and damage group, so a crashed radiator still leaks). Only the thermal values change:

| | Stock ETK | ActiveHybrid package |
|---|---|---|
| Radiator rating | 4440 W/K | 5400 W/K |
| Coolant | 8.5 kg | 9.5 kg |
| Thermostat | 90 °C | 97 °C |
| Base-game fan stage | 2.5 m/s at 100 °C | 5 m/s at 114 °C, failsafe only |
| Standstill capacity, fan off / on | 444 / 634 W/K | 540 / 1350 W/K |

97 °C is a compromise: a production map thermostat runs cooler at full load and hotter at part load, but the base model has one fixed opening point.

The fan had to be emulated: the base game has one on/off fan stage whose values have no setters. In its model a fan only raises the air speed across the radiator. So a controller computes how much more heat the radiator would shed at the emulated fan's air speed than at the air speed the base model actually used, and removes exactly that energy from the coolant. The comparison is against the higher of ram air and the base fan, so nothing is counted twice: at speed, or while the failsafe runs, the extra term is zero.

The fan law:

- **On at 105 °C**, straight to 35 %. A PWM fan starts at its minimum duty, never creeping up from zero, which is also why you hear it.
- **35 % up to 106.8 °C**, then 12.5 % per kelvin to **100 % at 112 °C**.
- **Off below 101 °C**, and only after at least 30 s of running.
- **Full speed** whenever the oil reaches 125 °C.
- **Speed gate:** above about 22 km/h the fan stays off, because the airflow already cools more than the fan could. It may run again below about 18 km/h, and from 110 °C it runs at any speed until the coolant drops below 108 °C.
- **Failsafe:** from 114 °C the game's own fan stage takes over at the same 5 m/s.

<details><summary>Rotor inertia, power draw and a measured cycle</summary>

A simulated rotor follows the command with inertia (0 to 35 % in 2 s, 35 % to stop in 7 s, 100 % to stop in 20 s); airflow, power and sound follow the rotor. Power is 850 W x (airspeed / 5 m/s)³, drawn from the HV battery via a 90 % DC/DC converter:

| Duty | Coolant (rising) | Fan / from battery | Extra cooling at standstill |
|---|---|---|---|
| 35 % | 105-106.8 °C | 158 / 176 W | 29 kW |
| 50 % | 108 °C | 256 / 284 W | 41.5 kW |
| 75 % | 110 °C | 495 / 550 W | 60 kW |
| 100 % | 112 °C and up | 850 / 944 W | 79 kW |

*Extra cooling at 15 °C ambient versus fan off.*

QA test T25, 40e, 15 °C, fast charge at about 48.7 kW: pinned at 104 °C the fan stayed off. Set to 106.5 °C, it started instantly at 35 % and pulled the coolant to 101.0 °C in 51 s, then stopped. The coolant crept back and the fan restarted at 105.0 °C after 67 s: about 43 % on-time, up to 29.4 kW extra cooling. The 35d's diesel heats its coolant less: a 600 s fast charge at 25 °C on West Coast USA never needed the fan.

</details>

### Sound and steam

In round 1 I asked for a fan you can hear. The controller plays the game's own electric-fan sample at the radiator, volume rising with the square root of rotor speed (0.53 at 35 %, 0.9 at full), pitch 0.75 to 1.0, so you hear it spin up and run down. The base fan stage got the same volume, so the hand-over at 114 °C is seamless.

The base game shows nothing until the coolant boils over at 120 °C. Real cars at the limit of their cooling visibly vent vapour around the nose, so the mod adds a graded warning in between, with stock particles only:

- **faint** from 106 °C, only while the fan runs or after you switch off (heat soak), so the first thing you see normally coincides with the first thing you hear;
- **light** from 110 °C, getting denser up to 115 °C;
- **heavy** steam from 115 °C;
- **none** from 119 °C, because the game's own boil-over steam starts above 120 °C.

The wisps rise from the front crossmember through the bonnet/grille gap, not through the closed bonnet. They stop above about 11 km/h, when less than half the coolant is left, with a leaking radiator or with a blown head gasket, so nothing doubles the stock effects. Measured: 4 particles in 15 s at 108 °C, 210 in 60 s at 116 °C.

### Using and tuning it

Vehicle Config > Radiator: "ActiveHybrid Uprated Cooling Package (850 W PWM Electric Fan)". Stock ETK radiators stay selectable, but without PWM fan and steam. It is fully automatic: no key, no slider. The HUD shows a light-blue **FAN 1-3** chip (1 below 60 % fan speed, 2 up to 90 %, 3 above or failsafe); the cluster shows it from FAN 2. Launch control will not arm at 112 °C or more ("engine too hot"). Ambient temperature comes from the level (15 °C on maps without a temperature curve), so a desert map runs hotter.

<details><summary>For modders: jbeam keys, telemetry and a test hook</summary>

Every threshold is a jbeam key in the radiator part's cooling controller block (`fanOnTemp`, `fanOffTemp`, `dutyMin`, `minOnTime`, `wispsEnabled` ...). Electrics: `etk854hybrid_fanDuty`, `etk854hybrid_fanStage`, `etk854hybrid_coolingExtraKW`. To see fan and steam without a heatwave, use the vehicle Lua console: `controller.getController('etk854hybrid_cooling').debugSetCoolant(116, 60)` (°C, hold time in s). If a game update ever hides the coolant value the emulation writes to, the part falls back to a 5400 W/K radiator with one 5 m/s fan stage at 114 °C.

</details>

### What changed during development

- **Before v0.9.0:** the first fan law switched on at 100.5 °C with 20 %, reached 100 % at 107 °C and ran at 30 % in advance under engine load. It ran during practically every standstill charge, so quietly that nobody noticed.
- **v0.9.1 (feedback round 1):** I wanted the fan to come on "only later, when it is clearly too hot", and audibly. Result: 105 / 101 °C, 35 % minimum, rotor inertia, speed gate, failsafe 110 to 114 °C, louder sound and the steam wisps. The load pre-control was removed; the fan reacts to temperature only. A rewritten QA test T25 passes on 40e and 35d.
- **Rounds 2 and 3:** the standard package is unchanged, byte for byte.

**Known limits:** one fixed thermostat point, so no hotter part load and cooler full load as with a real map thermostat; the emulated fan cools the coolant only, not the oil.

---

[← 9b. Towing: tow hitches, workshop cargo and trailer air supply](9b-Towing-tow-hitches-workshop-cargo-and-trailer-air-supply) · [10b. Cooling: Performance models and the Performance cooling package →](10b-Cooling-Performance-models-and-the-Performance-cooling-package)
