# 1c. P2 hybrid drivetrain: power curves, before and after

![ETK 854 ActiveHybrid 40e Performance Plus on a race track](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/plus-model.jpg)

*40e Performance Plus: 834 PS, all-wheel drive, rear-axle steering, 19-inch wheels*

This is what the hybrid does to each engine, compared with the stock ETK 800 engine it replaces. The curves are the static torque curves the game itself reports for each engine (crankshaft torque including friction, read in game in 50 rpm steps). The system curve adds the e-machine of the fitted e-boost stage and is limited by the system torque cap ([chapter 1b](1b-P2-hybrid-drivetrain-power-limits-and-engines)). It is not a dyno run and not power at the wheels, but it shows exactly what the drivetrain is allowed to deliver at every rpm.

![Torque and power curves of the five ETK 854 ActiveHybrid calibrations](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/chart-power-lineup.png)

*System torque and power of the five calibrations (engine + e-machine at e-boost stage 0, limited by the electronic system torque cap): 30e 627 Nm / 271 kW, 40e 680 Nm / 302 kW, 40e Performance 820 Nm / 498 kW, 35d 680 Nm / 313 kW, 35d Performance 950 Nm / 450 kW. The two Performance Plus models (e-boost stage 3) are not in the chart: 1190 Nm / 613 kW as 40e and 1320 Nm / 568 kW as 35d.*

### The line-up

All five calibrations at e-boost stage 0. The flat tops are the system torque cap at work: 680 Nm on the 40e and the 35d, 820 Nm on the 40e Performance and 950 Nm on the 35d Performance. The 30e tops out at 627 Nm, below its cap. The curves peak at 271, 302, 498, 313 and 450 kW. That is a few kW below the nominal sums in the line-up table (303 and 452 kW for the 40e and the 35d Performance), because engine and e-machine reach their peaks at different revs. The Rear Steer, Hauling and Offroad models use the Performance calibrations unchanged, so each has the curve of the Performance model it is based on. The two Plus models have the same engines but e-boost stage 3; their system curve is not in these charts.

Since 1.2.0 there are fifteen models:

| Model | Drive | System output (nominal) | What sets it apart |
|---|---|---|---|
| 30e | rear | 368 PS / 630 Nm | four-cylinder petrol, the entry model |
| 40e | rear | 412 PS / 680 Nm | six-cylinder petrol |
| 35d | rear | 426 PS / 680 Nm | six-cylinder diesel |
| 40e Performance | rear | 678 PS / 820 Nm | bigger turbo, carbon-ceramic brakes, Performance cooling package |
| 35d Performance | rear | 615 PS / 950 Nm | the same for the diesel |
| 40e Performance xAllrad | all | 678 PS / 820 Nm | all-wheel drive with a 2WD switch |
| 35d Performance xAllrad | all | 615 PS / 950 Nm | the same, plus the heavy-duty hitch |
| 40e / 35d Perf. xAllrad Rear Steer | all | 678 PS / 820 Nm, 615 PS / 950 Nm | active rear-axle steering ([chapter 8b](8b-Chassis-active-rear-axle-steering)) |
| 40e (new) / 35d Perf. xAllrad Hauling | all | 678 PS / 820 Nm, 615 PS / 950 Nm | rear-axle steering, heavy-duty hitch with ball and pintle hook, trunk compressor ([chapters 9b](9b-Towing-tow-hitches-workshop-cargo-and-trailer-air-supply) and 9c) |
| 40e / 35d Perf. xAllrad Offroad (both new) | all | 678 PS / 820 Nm, 615 PS / 950 Nm | rear-axle steering, offroad level, underbody protection, 17-inch tyres ([chapter 8c](8c-Chassis-offroad-level-underbody-protection-and-hill-descent-control)); steel brakes |
| 40e / 35d Perf. Plus (both new) | all | 834 PS / 1190 Nm, 772 PS / 1320 Nm | e-boost stage 3, rear-axle steering, offroad level with hill descent control, heavy-duty hitch, 19-inch wheels, sport bumpers and seats |

The Plus models are meant as the fully equipped road cars. They do not have the trunk compressor, the steel underbody protection or the offroad tyres. Measured in the game on 0.41 in SPORT, full throttle from rest and without launch control: 0-100 km/h in 3.0 s and 0-200 km/h in about 8.1 s for the 40e Perf. Plus, 3.1 s and about 8.7 s for the 35d Perf. Plus.

### What the e-machine does to each engine

![Torque and power: stock 2.0 four-cylinder vs. the 30e system curve](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/chart-power-30e.png)

*The 30e keeps the stock ETK 844 250 engine calibration (362 Nm / 188 kW); the e-machine lifts the system curve to 627 Nm / 271 kW.*

**30e:** the stock ETK 844 250 engine calibration, unchanged (362 Nm, 188 kW). The e-machine lifts the system curve to 627 Nm from about 2000 rpm and 271 kW, so the four-cylinder pulls like a much bigger engine.

![Torque and power: stock 3.0 petrol six vs. 40e and 40e Performance](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/chart-power-40e.png)

*Stock ETK 846 340 engine (464 Nm / 258 kW) vs. the 40e (engine 447 Nm / 219 kW, system 680 Nm / 302 kW) and the 40e Performance (engine 704 Nm / 415 kW, system 820 Nm / 498 kW).*

**40e:** the engine alone sits below the stock ETK 846 340 (447 instead of 464 Nm, about 220 instead of 258 kW). It runs a plug-in calibration with a 6300 rpm limiter, like the real car it is modelled on. The e-machine more than makes up for it: the system delivers its full 680 Nm from 1600 rpm, where the stock engine is still building boost, and peaks at 302 kW. This is the idea of the whole mod in one picture: the e-machine is not there to save fuel but to reshape the engine's curve. The 40e Performance's bigger turbo gives 704 Nm and 415 kW from the engine alone; the system holds 820 Nm from 1700 rpm and peaks at 498 kW.

![Torque and power: stock 3.0 diesel six vs. 35d and 35d Performance](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/chart-power-35d.png)

*Stock ETK 846 310d engine (619 Nm / 233 kW) vs. the 35d (engine 637 Nm / 230 kW, system 680 Nm / 313 kW) and the 35d Performance (engine 887 Nm / 369 kW, system 950 Nm / 450 kW).*

**35d:** the twin-turbo diesel matches the stock ETK 846 310d closely (637 Nm and 230 kW against 619 Nm and 233 kW). With the e-machine the system reaches 680 Nm at 1200 rpm and 313 kW. The 35d Performance makes 887 Nm and 369 kW from the engine; the system holds 950 Nm from about 1450 rpm and peaks at 450 kW.

![E-machine torque and power per e-boost stage](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/chart-eboost-stages.png)

*E-machine torque and power at the gearbox input shaft per e-boost stage: 265 Nm / 83 kW, 320 / 110, 400 / 150, 500 / 200 (stage 3 = full hardware envelope). The Performance Plus models carry stage 3, all others stage 0. Each stage also raises the system torque cap: 680 / 780 / 900 / 1050 Nm on the 680 Nm base, up to 1190 Nm on the 40e Perf. Plus and 1320 Nm on the 35d Perf. Plus.*

### E-boost stages

The e-machine curve per e-boost stage at the gearbox input: 265 Nm / 83 kW, 320 Nm / 110 kW, 400 Nm / 150 kW and 500 Nm / 200 kW (stage 3 is the full hardware envelope). Each stage also raises the system torque cap by 100, 220 or 370 Nm, so the extra e-torque is not simply trimmed away at full load. On the 680 Nm models that means 680, 780, 900 and 1050 Nm. The two Plus models ship with stage 3 and reach 1190 Nm (40e) and 1320 Nm (35d).

---

[← 1b. P2 hybrid drivetrain: power, limits and engines](1b-P2-hybrid-drivetrain-power-limits-and-engines) · [2a. Operating strategy: two mode axes, engine start and stop →](2a-Operating-strategy-two-mode-axes-engine-start-and-stop)
