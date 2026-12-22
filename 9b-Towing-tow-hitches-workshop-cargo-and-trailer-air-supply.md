# 9b. Towing: tow hitches, workshop cargo and trailer air supply

The wagon can carry a small workshop in the boot and pull anything from a box trailer to the game's air-braked dolly. The compressor in the boot runs on the hybrid battery, even with the engine off, and its air releases the dolly's spring brakes.

![Block diagram on a dark background. Top row, left to right: HV battery (13.5 kWh, converter efficiency 0.95, 1579 W draw at full load measured, 51 Wh for a full fill, compressor off below 8 % SOC and back on at 10 %) -> electric air compressor (1.5 kW, adjustable 0.5-3.0 kW, about 120 L/min of free air at 8 bar, cut-in 7.2 bar, cut-out 8.6 bar, relief valve 8.9 bar, runs with the engine off and in EV mode, switched with the COMPR button in the Actions app) -> 40 L reservoir (start pressure 8.5 bar, AIR LOW below 4.14 bar, fills from 0 to 8.6 bar in 122 s, tops up from 7.2 to 8.6 bar in 27-29 s) -> trailer supply protection valve (opens at 6.0 bar or more, shuts below 3.4 bar after 0.5 s; while it is shut the trailer keeps its own air, its spring brakes apply and its service brake still works) -> pintle hook or tow ball coupler (one air-braked trailer at a time) -> air-braked trailer such as the base-game dolly (50 L tank; spring brakes forced on while the supply is below 2.76 bar / 40 psi, fully released from 4.14 bar / 60 psi; the service brake follows the pedal 1:1, measured 0.63 bar at 15 % pedal and 2.04 bar at 50 %). A dashed return line shows that the trailer's air use is taken from the reservoir (8 full brake applications cost about 1.5 bar). Dashed signal lines run from the driver controls to the trailer (parking brake to the spring brakes, brake pedal to the service brake with no recuperation blending while a trailer is coupled) and from the trailer back to the HUD chips AIR, AIR LOW and TRL BRK. Bottom panel: two to-scale strips from 0 to 9.5 bar. The car reservoir strip shows supply shut below 3.4, a hysteresis band up to 6.0, supply open above 6.0, and markers for cut-in 7.2, default start 8.5, cut-out 8.6, relief 8.9 and AIR LOW 4.14. The trailer strip shows spring brakes forced on below 2.76, partly released up to 4.14 and fully released above that, with a margin of about 0.6 bar between 2.76 and the 3.4 bar shut-off.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-air-supply.png)

*Trailer air supply: an electric compressor on the HV battery fills a 40 L reservoir (cut-in 7.2 / cut-out 8.6 bar). A protection valve opens at 6.0 bar, shuts below 3.4 bar and passes the air through the ball or pintle coupler to an air-braked trailer. The pressure-band strip below shows every threshold to scale.*

### Tow hitches

![Ball and pintle hook with trailers and the trunk air compressor](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hitch-compressor.jpg)

*My own 3D models: the ball and pintle hook, solo and with a caravan or dolly, and the trunk compressor*

A plug-in wagon is a natural tow car, and the real one offers a detachable ball hitch rated for about 2 t. The heavy-duty receiver is a deliberate extra for BeamNG's heavier trailers, pintle trailers and the dolly. Both use the stock tow-hitch slot, so nothing in the base game is overridden. All nodes have the mod's own names, so stock ball mounts do not fit and the mod brings its own.

| | EU detachable | HD 2" riser | HD 4" riser | HD ball + pintle |
|---|---|---|---|---|
| Rating (recommended) | 2.0 t | 3.5 t | 3.5 t | 3.5 t |
| Coupler strength (N) | 2,001,000 | 3,001,000 | 3,001,000 | 3,001,000 |
| Coupling height (node z) | 0.465 m | 0.435 m | 0.490 m | 0.435 / 0.545 m |
| Mass | ~28 kg | ~44 kg | ~44 kg | ~48 kg |
| Good for | box and cargo trailers up to ~2 t, caravan | heavy tandems, 22 ft tilt deck | high tongues | dolly, 30 ft pintle tilt deck |

The EU hitch matches the stock part exactly in geometry and stiffness. Empty its "Tow Ball (empty = removed)" sub-slot and the ball is off. The HD receiver really is stronger. The car-side coupler strength decides when a trailer tears off, and it is 50 % higher here. The body mounts more than double in beam strength (283000 → 650000) and get extra load paths into the rear sill and floor cross member, so the body does not give way before the coupler. Heavier nodes keep the physics as stable as stock. The pintle eye sits 0.11 m above the ball because stock pintle tongues carry their eye that much higher; otherwise the trailer nose would hang about 0.25 m low. Up to 1.1.0 a shackle from the shared assets stood in for the hook. Since 1.2.0 the ball and pintle mount has my own 3D model; I checked it in the game with the caravan on the ball and the dolly in the hook. Since v1.0.0 the ball and the pintle eye double as air couplings.

Couple with `L` or the interaction icon. Five models ship with a hitch, all with the HD receiver: the 35d Performance xAllrad and the two Plus models with the 2" riser, and the two Hauling models (the 40e is new in 1.2.0) with ball + pintle, the air compressor in the boot and the rear-axle steering. Both hitches carry the trailer stability function ([chapter 9c](9c-Towing-trailer-stability)). The ratings are recommendations: the physics will pull more until something breaks, and the heavy-load tests from the design plan are still open.

### Workshop cargo

I wanted a compressor or a hydraulic pump as optional boot load. The stock trunk-load slot holds one item, so "ETK 854 Workshop Cargo (Compressor / Hydraulics / Tools)" opens three slots: the air compressor (60 kg, 30-90), a hydraulic power unit (120 kg, 60-180) and a toolbox (40 kg, 10-60), 220 kg in total. Masses are set under Tuning > Cargo, and you remove an item by emptying its slot. These are real masses on real nodes, bolted down harder than the stock cargo straps, and they only tear loose in a heavy crash. The air compressor has my own 3D model since 1.2.0; the hydraulic unit and the toolbox are still stand-ins from the shared assets. The hydraulic unit overlaps the stock N2O bottle visually. Only the two Hauling models have the cargo part fitted, with the air compressor alone.

### Trailer air supply

My note from the second round of test drives: "the dolly does not release its brake, probably because there is no air." The game's dolly takes its supply air from the tow vehicle, and its stock air brakes force the spring brakes on while that supply is below 40 psi (2.76 bar). The ETK had no air system, so the dolly stayed braked. The fix uses only stock mechanisms: a stock pressure tank in the car, set as the primary supply, exports its pressure to the trailer, just as the game's trucks do.

Until then the compressor had been 60 kg of dead weight. It is electric and runs from the HV battery, so it also works at a standstill and in EV mode with the engine off; ignition READY is enough. At 1.5 kW it delivers about 120 l/min of free air at 8 bar and draws 1579 W from the battery (measured). The model uses the same energy bookkeeping as the game's own mechanical compressor, plus a pressure switch at 7.2 / 8.6 bar, relief valve at 8.9 bar, soft start, a 3 s restart delay and an air-dryer purge sound. Filling the empty 40 l receiver takes about 122 s and 51 Wh in simulation, roughly 0.4 % of the battery. Below 8 % charge it stops and waits until 10 %. Your parking brake controls the dolly's spring brakes and your brake pedal its service brakes. In the live test the dolly released 0.95 s after coupling. Eight full brake applications at a standstill took the receiver from 8.28 to 6.82 bar, and refilling to cut-out took 77.9 s. If the unit is torn off the floor, the hose goes with it and the receiver is empty in about 3 s.

<details><summary>After my third round of test drives: the trailer supply protection valve</summary>

The first live run also showed a nasty loop. The dolly compares the pressure the car sends with 40 psi. Fed right at that level, its spring chambers fill from its own tank faster than the car's compressor can keep up (about 0.9 kW against 0.35 kW of pneumatic power). The pressure sync pulls the car's receiver back below 40 psi, the chambers vent, and the cycle starts again. The car's receiver stayed pinned at 2.76 bar for 150 s with the compressor flat out, and the dolly never released.

Trucks avoid feeding a trailer from a half-empty system with a protection valve whose trailer circuit only opens above a set pressure. The mod copies that idea. The supply opens at 6.0 bar receiver pressure and shuts below 3.4 bar (after 0.5 s). While it is shut, the trailer keeps its own air, its spring brakes apply (fail-safe) and its service brake still works from its own tank. When the valve opens, the trailer gets a step to about 4.6 bar, above its 4.14 bar release point.

The thresholds come from a simulation that runs the game's own pressure-tank and air-brake scripts. Opening at 6.0 bar frees the dolly about 55 s after the compressor restarts (5.5 bar: 46.5 s, 6.5 bar: 63.5 s). Closing at 3.4 bar is 0.6 bar above the 40 psi band. It is also below the roughly 3.8 bar that an empty dolly pulls a full receiver down to, so charging an empty trailer does not make the valve chatter. A first draft that closed at 4.5 bar with the compressor off was dropped: 3.4 bar allows 32 instead of 23 full trailer brake applications before the spring brakes come on. The price is that with the compressor off, the spring brakes apply at about 3.4 bar receiver pressure instead of 2.76 bar. The simulation reproduces the earlier live run (refill 79.2 s against 77.9 s measured), but a live run with the valve is still to come.

</details>

### Using and tuning it

1. Fit the HD hitch with "ETK 854 HD Combination Ball + Pintle Hook (3.5 t)" and the workshop cargo with "ETK 854 Air Compressor 1.5 kW + 40 L Reservoir (Trailer Air Supply)".
2. Ignition on, spawn the dolly as an extra vehicle, and couple it at the pintle with `L`.
3. Release the parking brake (pulling away does that too). The dolly is free once TRL BRK disappears.

Under Tuning > Cargo > Air Supply you get "Initial Air Pressure" (8.5 bar, 0-8.8; 0 = empty receiver) and "Compressor Power" (1.5 kW, 0.5-3.0). COMPR in the Actions app switches the compressor; there is no key for it. HUD and cluster show:

- **AIR 8.4**: receiver pressure. The light-blue dot means the compressor is running, a blue outline (HUD only) means a trailer is on the air line, and an amber outline means the valve is shut.
- **AIR LOW**: receiver below 4.14 bar.
- **TRL BRK**: the trailer's spring brakes are still on even though your parking brake is off.

One air-braked trailer at a time. Every stock air-braked trailer couples at the pintle or a fifth wheel (the ball coupling is there for mod trailers). Below 30 fps, coupling an empty trailer can make the pressure sync oscillate for a few frames.

![HUD air supply chips](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-air-chips.jpg)

*Air supply chips: reservoir pressure, AIR LOW, the shut protection valve and the compressor (COMPR) in the Actions app*

---

[← 9a. Towing: self-leveling, trailer mode and trailer braking](9a-Towing-self-leveling-trailer-mode-and-trailer-braking) · [9c. Towing: trailer stability →](9c-Towing-trailer-stability)
