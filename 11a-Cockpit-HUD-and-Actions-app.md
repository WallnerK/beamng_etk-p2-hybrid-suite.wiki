# 11a. Cockpit: HUD and Actions app

Most of us drive BeamNG from the chase camera, where a car's own displays are invisible, and a P2 hybrid makes many decisions you can neither see nor hear: is the engine coupled, which unit is pulling, is energy flowing into the battery or out of it? So the ActiveHybrid brings its own cockpit. Spawn any config and the UI switches to the "ETK 854 ActiveHybrid" layout: hybrid HUD bottom right, the clickable Actions app next to it, plus the game's tachometer, powertrain controls, damage app and input hints. In the interior camera the instrument cluster and the centre screen take over (part b).

![Block diagram on a dark background. The top panel, labelled 'VCU · hybridControl', holds 14 numbered steps arranged as a snake. Row 1, left to right: 1 Inputs, 2 Battery monitor (SOC bands, EV lockout below 5 %), 3 E-machine envelope (stage caps 265/320/400/500 Nm, rev guard), 4 Pedal map (ECO PRO EV zone 80 % plus a full-EV plateau), 5 Sportiness index. Row 2, right to left: 6 Start/stop policy, 7 Sailing (25-160 km/h, SOC at least 10 %), 8 ICE arbiter + start sequencer (CRANK, SYNC, ENGAGE, BLEND; sole owner of K0, ignition and starter), 9 Launch control (generator load up to 290 Nm, brake-throttle guard), 10 Torque coordinator. Row 3, left to right: 11 EV creep, 12 Recuperation (OFF/LOW/MED/HIGH = 0/0.5/1.2/2.2 m/s², cruise hold, hill descent control), 13 BATTERY CONTROL (default target 90 %, up to 25 kW on the move, P quiet / N fast), 14 Outputs (launch hold outputs written last, display channels at 20 Hz). A dashed red failsafe box says that if step 8 or 10 fails to load, the engine runs, K0 stays closed and the e-machine leads under the system cap. Coloured side strips mark the domain: electric blue, engine orange, recuperation green, sailing light blue. Below it a blue bar is labelled 'electrics data bus · electrics.values · about 300 etk854hybrid_* channels'. The VCU reads pedal, brake, wheel speed, rpm and the shift torque factor from the bus and writes actuator channels to it. Under the bus sit three groups. Powertrain devices (physics, 2 kHz): Engine, K0 clutch, E-machine (own device with a per-tick fill loop and creep floor), Converter + 8-speed, HV battery. Satellite controllers: Shift logic, DSC parts, LSD lock scheduler, xAllrad mode, Self-leveling + offroad level, Adaptive dampers, Rear-axle steering, Trailer stability, Cooling, Air compressor, Charge port, Display data. Displays: HUD app, Actions app, Control panel, Instrument cluster (four views + AUTO), Centre screen (ENERGY, MAP, TRAILER, OFFROAD). Arrows run from Display data to the cluster and centre screen. Dashed command arrows run from the Actions app back to the satellites and to the VCU.](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/schematic-software.png)

*Inside the hybrid control software: the VCU runs 14 steps in a fixed order every frame, from inputs to outputs, and shares about 300 channels on the electrics bus with the powertrain devices, the satellite controllers (from the shift logic to rear-axle steering, trailer stability and the charge port) and the HUD, cluster, centre screen and control panel.*

### The idea: one picture, one colour code

Production plug-in hybrids teach their drivers the energy flow with a fixed schematic and fixed colours. I copied that grammar instead of inventing a style per screen: the same battery - e-machine - wheels picture, with the engine above the K0 clutch, appears in the HUD, as a glyph in the cluster and as a top view on the centre screen.

| Colour | Meaning | Examples |
|---|---|---|
| Blue | electric drive | e-machine ring, EV zone, ELECTRIC |
| Amber | combustion engine | engine ring, HYBRID, ENGINE |
| Green | energy into the battery | recuperation ring, CHARGE, CHARGING |
| Light blue | sailing, READY, engine start | SAILING, START, ICE SYNC |
| Orange | e-boost beyond the engine's power | BOOST zone, eBOOST |
| Red | warning, DTC | battery below 12 %, DTC |

All displays read the same published data (the VCU sends its display values at 20 Hz). The one exception is the cluster's data module: it also keeps traction control from trimming an engine that idles behind an open K0, and it drives the stock DSC/TCS telltales. Every flow arrow is derived from the measured power figures, not from the phase label, so the picture can never contradict the kW readout beside it.

### The HUD

![HUD showing ELECTRIC phase with K0 open and the engine off](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-electric.jpg)

*Electric driving: K0 open, engine off (40e Performance xAllrad)*

The 320 x 220 px panel shows the DSC badge and the phase, the battery charge as number and bar, a chip row, two half-ring power gauges around the total system power, kW and Nm per unit, the recuperation level and the energy flow with a K0 clutch whose plates visibly open and close. The status line reads e.g. "COMFORT · AUTO EV" and "K0 CLOSED / SLIP / OPEN"; SPORT with DSC OFF and rear drive reads SPORT DRIFT ([chapter 4a](4a-Sailing-and-recuperation-sailing-and-the-four-levels)).

Phases: ELECTRIC, HYBRID, ENGINE, SAILING, RECUPERATION, CHARGING (the HUD shows ELECTRIC at a standstill too and READY only briefly after a spawn or reset; the cluster and centre screen show READY at a standstill). HYBRID becomes HYBRID BOOST only when both units deliver more than 1 kW; with an e-boost stage fitted, ELECTRIC and HYBRID also carry the suffix S1-S3. HYBRID appears only once the K0 really carries the engine (from BLEND on); during a start the engine node is amber while cranking, then turns light blue and reads START from firing until the hand-over is complete, so START briefly overlaps with HYBRID.

**Scales that mean something.** A full ring means "at the limit". The e-machine ring is scaled to the boost stage (83 / 110 / 150 / 200 kW for stages 0-3), its green recuperation part to the stage's recuperation limit (55 / 65 / 80 / 95 kW). The engine ring learns: it starts at 220 kW, jumps to the engine's full-load potential at the current rpm whenever it runs and decays back with a ten-minute time constant, so it finds its true scale the first time the engine revs out.

The DSC badge shows the armed state (DSC blue, DTC red, OFF grey, like the game's own DSC button) and flashes amber only while the stability control really intervenes (the qualified lamp, [chapter 7a](7a-Driving-dynamics-DSC-DTC-with-both-power-sources)).

<details><summary>HUD details for modders</summary>

- One SVG root, presentation attributes only (nothing leaks into other apps), click-through, memoised DOM writes.
- Power smoothing 0.35 s for the engine (hides driveline torsional ripple), 0.12 s for the e-machine.
- The Nm readouts are the torque coordinator's commanded split, not measured shaft torque.
- K0 amber while slipping (0.1-0.9) or carrying the engine, grey when closed without engine power, dark when open.

</details>

### Status chips

![HUD status chips row](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-chips.jpg)

*Status chips: shift program with gear, xAllrad AWD / 2WD, rear LSD lock, trailer mode and engine start*

A row of chips covers systems that are not always relevant. A chip appears only while its system is fitted and has something to report (the LSD chip hides while the diff is open, FAN shows only while the fan runs); widths are fixed per chip, and a chip that no longer fits is skipped, while a narrower one behind it may still show.

| Chip | Shows |
|---|---|
| CHG n kW | charging power at a station, only while parked and switched off; first in the row; CHARGING while it connects |
| Program | shift program, engaged gear, recommendation, e.g. "SPORT+ · S3▲4" |
| AWD / 2WD | xAllrad drive mode |
| LSD nn% | rear diff lock (blue 60, amber 80, red 100 %, green in the offroad preset); dot = slip hold |
| TRAILER | trailer mode, or TRL RAISE / LOWER / MAX / FAULT; TSA while the trailer stability function acts (amber in stage 1 and K1, red with the DSC lamp), TSA FAULT ([chapter 9c](9c-Towing-trailer-stability)) |
| AIR x.x | trailer air reservoir in bar; dot = compressor; amber outline = protection valve shut (opens at 6.0 bar); AIR LOW / TRL BRK = trailer spring brakes cannot release / still applied |
| ICE | CRANK / SYNC / ENGAGE light blue, BLEND / ON amber, IDLE during the decoupled run-on, OFF grey |
| OFFROAD | offroad level on; with arrows while it rises or lowers, SPD while lowered for speed, FLT on a fault ([chapter 8c](8c-Chassis-offroad-level-underbody-protection-and-hill-descent-control)) |
| HDC | hill descent control: green = holding, dot = wheel brakes help, dimmed = armed; HDC OFF = switched off |
| FAN n | cooling fan stage 1-3 |

While the car is held at a standstill the diff is deliberately opened, so the chip then reads "LSD 0%".

### ECO PRO pedal ruler

![HUD pedal ruler in ECO PRO with EV, EV FULL and HYBRID zones](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-eco-ruler.jpg)

*ECO PRO pedal ruler: EV zone, full-EV plateau (EV FULL) and the hybrid band before the engine joins*

In ECO PRO with AUTO EV a thin ruler lays your pedal travel over the ECO map: blue EV zone to 80 %, light-blue full-EV plateau to 85 %, white hybrid band to 90 %, an amber zone with an immediate engine start, red kickdown above 95 %. The label says EV, EV FULL, HYBRID, ICE or KICKDOWN.

In the hybrid band the engine start depends on sustained demand (a load integral), which feels arbitrary without feedback. The band fills amber as the integral builds, so you see the start coming and can back off. The caret shows the pedal value the VCU actually maps, after the game's input curve, which also exposes gamepad dead zones. Above 120 km/h (the ECO PRO EV ceiling) the EV segments turn grey. The slider "EV Pedal Zone ECO PRO" (40-85 %) moves the EV edge; plateau and kick point follow.

### Actions app

![Actions app with drive, EV, charge, recuperation, DSC, gearbox, chassis, rear-steering and display rows](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/actions-app.jpg)

*The Actions app: every hybrid function at a click*

More than 20 functions, and gamepad players have no buttons left. The Actions app puts all of them one click away: DRIVE (COMFORT / ECO PRO / SPORT), EV (AUTO / MAX / BATTERY CONTROL), SOC (target charge in 5 % steps), RECUP (from OFF = sailing allowed to HIGH = one-pedal), DSC (DSC / DTC / OFF), GEARBOX (ECO / COMF / SPORT / MAN plus LAUNCH) and CHASSIS (AWD / 2WD, TRAILER, COMPR, since 1.2.0 also OFFROAD and HDC). Since 1.1.0 two more rows: R-STEER (OFF / ON + DSC / ON NO DSC, only with the rear-axle steering part, [chapter 8b](8b-Chassis-active-rear-axle-steering)) and DISPLAY (cluster view, centre-screen view, MENU for the control panel, [chapter 11b](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls)).

The app keeps no state of its own; the highlight only mirrors the car. The VCU changes modes by itself (a low battery ends MAX EV, SPORT re-arms DTC and selects its own recuperation level), so a local copy would lie. Buttons for optional hardware appear only when it is fitted, and with a non-hybrid vehicle in focus the app dims and ignores clicks. The LAUNCH cell follows launch control: LC ARMED, LC PRELOAD, LC READY, LC GO, or LC GUARD when the brake-throttle guard acts without a launch.

### Using and tuning it

- The layout loads on every spawn. Your own changes are kept, "reset" in the layout editor restores the mod's layout, and both apps can be re-added from the app menu (Dashboard) and resized freely.
- The e-boost stage sets the HUD ring scales.
- There is no AUTO button for the shift program: `Alt+G` cycles back to AUTO.

### What changed during development

- **August 2026:** first HUD with charge, power per unit and energy flow.
- **v0.9.0:** the engine ring had a fixed 220 kW scale and sat at its stop on the 35d and both Performance engines, so it learned to scale itself. The layout moved to the game's "original layouts" folder because a player's saved layout hid the new Actions app.
- **Test drives, round 1:** after "DSC flashes all the time" the badge follows the qualified DSC lamp ([chapter 7a](7a-Driving-dynamics-DSC-DTC-with-both-power-sources)) instead of the game's raw flag; the program chip gained gear and recommendation.
- **Test drives, round 2:** AIR chip and COMPR button; LAUNCH shows PRELOAD and GUARD.
- **Test drives, round 3:** ECO PRO ruler and LSD chip.
- **v1.0.0:** the power readings no longer lag at high frame rates ([chapter 12b](12b-Under-the-hood-data-interface-robustness-and-testing)); all texts English, a developer button removed.
- **1.1.0:** rows R-STEER and DISPLAY in the Actions app; the trailer chip shows TSA.
- **1.2.0:** cells OFFROAD and HDC in the Actions app, chips OFFROAD, HDC and CHG in the HUD.

![HUD showing HYBRID BOOST with both power rings full](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-hybrid-boost.jpg)

*Hybrid boost: engine and e-machine pulling together*

![HUD showing SAILING with K0 open](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-sailing.jpg)

*Sailing: engine decoupled and off, the car coasts freely*

![HUD air supply chips](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/hud-air-chips.jpg)

*Air supply chips: reservoir pressure, AIR LOW, the shut protection valve and the compressor (COMPR) in the Actions app*

---

[← 10b. Cooling: Performance models and the Performance cooling package](10b-Cooling-Performance-models-and-the-Performance-cooling-package) · [11b. Cockpit: instrument cluster, centre screen, display views, control panel and controls →](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls)
