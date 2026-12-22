# 11b. Cockpit: instrument cluster, centre screen, display views, control panel and controls

In the interior camera the ETK's own cluster has become a hybrid cluster. With the engine off, the rev needle rests on READY. Between the dials: Driving Experience, EV mode, battery, EV range, phase and a tiny energy-flow glyph. Inside the rev counter: a power meter, the engaged gear and status chips. Along the bottom: an on-board computer. The centre screen swaps its map for an energy-flow page. Since 1.1.0 both screens have switchable views, and the centre screen doubles as a clickable control panel.

![Hybrid instrument cluster in the cockpit](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/cluster-overview.jpg)

*The hybrid instrument cluster: READY needle, battery, EV range and on-board computer*

### The idea

Production hybrids put a power meter into the rev counter and the hybrid state where the driver looks anyway. The stock ETK dial faces already print a READY / OFF bracket below 0 rpm, so the cluster reuses the stock dials, the stock 512 x 256 screen texture and its mask: no new meshes or textures, no overridden base-game file. It ships as four parts in the stock "Gauges" slot ("ActiveHybrid Instrument Cluster", km/h or mph, petrol or diesel face), the centre screen as "ActiveHybrid Center Display: Energy Flow" in "Navigation Unit". All models have both. A small cluster module computes what the VCU does not publish (needle, EV range, scales, DSC lamp, engaged gear, shift hint, on-board computer) and also keeps the engine's traction-control group from acting while the K0 is open.

### READY needle

In a P2 hybrid the engine is off most of the time while the car is ready to go; a needle at 0 would look like a stall. Above 150 rpm the needle shows engine revs; with the engine stopped and the ignition on it sits on READY, with the ignition off on OFF. Moves between READY and OFF are rate-limited (1800 rpm/s). A start sweeps the needle out of the bracket, a stop lets it follow the falling revs instead of jumping.

### Power meter

An arc inside the rev counter: green CHARGE left of the zero mark for recuperation, drive power to the right as a blue (e-machine) plus white (engine) bar. Zone rings underneath:

- **EV** (blue): how much you can ask for before the engine starts. It shrinks with a low charge and vanishes in SPORT, in BATTERY CONTROL, when the battery locks out electric driving and in ECO PRO above 120 km/h; in COMFORT it stays visible above the 110 km/h EV limit even though the engine then runs.
- **POWER** (grey): up to the engine's own peak.
- **BOOST** (orange): what only the e-boost adds.

Full scale is the engine peak plus the e-machine peak of the fitted stage (40e: 220 kW + 83 kW = 303 kW), so a full bar is full system power. In ECO PRO a small triangle shows your pedal on the ECO map: it pulses at the EV edge on the full-EV plateau and turns amber while an engine start builds.

![Six instrument cluster states](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/cluster-states.jpg)

*Electric driving, e-boost, recuperation, the shift recommendation, sailing and ECO PRO in the cluster*

### Centre column, gear field, chips

Driving Experience shows in its colour (COMFORT white, ECO PRO teal, SPORT red), the battery bar gets a target marker in BATTERY CONTROL, and the phase adds eBOOST when the e-machine really adds power on top of the engine (more than 10 kW and a quarter of its stage peak; torque fill during shifts does not count). Mode changes pop up here for 1.8 s.

The **EV range** is learned: the charge above 10 % of the 13.5 kWh pack, divided by a consumption measured only with the engine off (over the last 3 km, 12-40 kWh/100 km, start value 21). A full battery at the start value reads about 58 km; a few electric kilometres later the figure is yours.

The **gear field** shows the gear really engaged (P, R, N, or D, S, M with number). If the shift logic would pick another, a triangle with the target appears, e.g. "M3 ▲4" ([chapter 6b](6b-8-speed-shift-program-shift-quality-kickdown-and-the-hybrid-in-the-loop)). The hint waits 0.25 s in D/S (a shift takes about 0.3 s) and 0.10 s in M, so regular shifts never trigger it.

Two **chip slots** show exceptions only, by priority: START, BATT LOW, AIR LOW / TRL BRK, DTC / DSC OFF, LEVEL, HDC, SET with the cruise control speed, HDC OFF, TRAILER, 2WD, ONE PEDAL or the recuperation level (chip "REGEN OFF / LOW / HIGH"), BOOST n, FAN n, air pressure.

The DSC chip, the stock ESC/TCS telltales and the game's DSC button all follow one qualified DSC lamp computed by the cluster module, so they light only for a noticeable intervention ([chapter 7a](7a-Driving-dynamics-DSC-DTC-with-both-power-sources)).

### On-board computer

Tank contents, fuel range, instantaneous consumption ("EV" in blue with the engine off, l/h below about 5 km/h), the trip-average fuel consumption and the learned electric consumption (the same rolling 3 km value that drives the EV range). The fuel range uses consumption learned only while the engine runs, so electric kilometres cannot inflate it. Units follow the game settings (l/100 km or mpg, litres or gallons, km or mi), next to odometer, game-time clock and outside temperature.

### Centre screen: Energy Flow

![Centre screen energy-flow page](https://raw.githubusercontent.com/WallnerK/beamng_etk-p2-hybrid-suite/main/docs/images/cluster-centre-screen.jpg)

*Energy flow on the centre screen with the xAllrad front axle and a 15-minute energy history*

A top view of engine, K0, e-machine, gearbox, propshaft, rear diff, tank and battery with moving flows; on the xAllrad models the front axle lights up whenever it carries more than 5 Nm. Beside it sit the phase, battery, EV range and ENGINE / E-MOTOR / SYSTEM power; below it, a 15-minute energy history in 30-second bars with EV SHARE, AVG ELECTRIC and AVG FUEL. An empty slot brings the stock screen back; the game's map is also available as a view of the mod's own page (below).

### Display views

Since 1.1.0 both screens have views of their own:

| Screen | Views | Switch |
|---|---|---|
| Centre screen | **ENERGY** (the energy-flow page above; it switches to the trailer page and the offroad page by itself, [chapters 9c](9c-Towing-trailer-stability) and 8c), **MAP** (the game's own navigation map, restyled to the page), **TRAILER** (the trailer page pinned; offered only on cars with the trailer stability function), **OFFROAD** (new in 1.2.0, the offroad page pinned; offered only on cars with the offroad level), plus the **MENU** overlay, the control panel | `Alt+V`, panel tab DISPLAY, Actions app |
| Instrument cluster | **HYBRID** (the layout described above, unchanged), **EFFICIENCY** (EV range and consumption first, a larger ECO caret, accent teal), **SPORT** (large gear with shift hint, shift program, system power with the engine / e-machine split and a peak hold, accent red), **MINIMAL** (gear, charge, EV range, clock and warnings only); **AUTO** follows the Driving Experience: COMFORT → HYBRID, ECO PRO → EFFICIENCY, SPORT → SPORT | `Alt+C`, panel tab DISPLAY, Actions app |

The defaults are ENERGY and AUTO, and both choices survive R and a vehicle reload. The views only switch groups of elements on and off, with no animation, so the rule that keeps the vehicle screens from freezing still holds.

**The OFFROAD page (1.2.0)** replaces the energy-flow picture while the offroad level is on; the right-hand column stays. It shows two inclinometers with the car from the side (PITCH) and from behind (ROLL), amber from 25 and 20 degrees, the torque split between front and rear, the level and the body lift, the rear lock and the preload of the centre clutch, the steering angle front and rear, and hill descent control. If a trailer is coupled at the same time, the offroad page wins, because you switched the level on yourself; pin TRAILER if you prefer that page.

**The charging view (1.2.0)** appears by itself while the parked car charges at a station ([chapter 2b](2b-Operating-strategy-EV-modes-torque-split-creep-and-consumption)). The cluster shows CHARGING, a large charge figure, the time left, the power and the EV range. The centre screen shows a full-page card with the target and the time when it will be done. Both show the same minutes. With the ignition completely off the cluster stays dark, as on every ETK; switch it to the first position to see the charging view there.

### Control panel on the centre screen

More than 20 functions sit in the Actions app, and in the interior camera that app is out of sight. So the centre screen doubles as a touch panel with nearly everything the app offers (except the offroad level and hill descent control), plus three extras the app does not have (shift program AUTO, trailer mode AUTO and the trip reset).

| Tab | Rows |
|---|---|
| DRIVE | Driving mode COMFORT / ECO PRO / SPORT · recuperation OFF / LOW / MED / HIGH · gearbox program AUTO / ECO / COMF / SPORT / MAN · launch control |
| EV | EV mode AUTO EV / MAX EV / BATTERY · battery target −5 / +5 % |
| CHASSIS | DSC / DTC / OFF · xAllrad AWD / 2WD (xAllrad models) · rear-axle steering OFF / ON + DSC / ON - DSC (with the part) |
| TRAILER | trailer mode AUTO / ON / OFF · air compressor ON / OFF (with the compressor) |
| DISPLAY | centre screen ENERGY / MAP / TRAILER / OFFROAD (as far as the car has them) · cluster AUTO / HYBRID / EFFIC. / SPORT / MINIMAL · trip computer RESET |

Rows for hardware the car does not have are not shown. Every button calls the same function as the Actions app, and every highlight comes from the car's own channels; the panel stores no vehicle mode of its own.

**How a click reaches the car.** BeamNG cannot pass mouse events into a vehicle screen, and no stock screen has buttons. What the game does have are clickable zones in the cockpit, the way hazard lights and ignition work. The panel puts 26 of them over the glass, one per slot of a fixed grid (CLOSE, five tabs, 4 × 5 tiles). A click sends the camera ray to the car, the car intersects it with the screen plane (from three dashboard nodes) and tests it against the layout it computed itself. The page only draws, so what you see and what you hit can never disagree. In game, aimed and hit points were within 3 page pixels (for example 256 / 128 → 253.2 / 126.8 at 2560 × 1440), and every button did the right thing. The glass is tilted, so the tab zones are 33 px high with 10 px gaps; offline, none of 205,540 test clicks from 21 head positions up to ±10 cm away hit a different button than the one that lit up.

**Without the mouse.** A rotary-controller scheme works the same panel from the keyboard or a gamepad binding: `Alt+H` opens and closes it, `Alt+,` / `Alt+.` rotate, `Alt+J` presses, `Alt+Backspace` goes back (a middle click on the screen does too). The panel closes after 30 s without input and when the ignition goes off, and it keeps working while the game is paused. The Actions app gets a DISPLAY row with CLUSTER, CENTRE and MENU.

### When a screen stops drawing: the web-view watchdog

After the vehicle selector's "replace vehicle", BeamNG 0.39.4 often stopped drawing the mod's two screen pages about 0.6 s after creating them: the script and the data kept running, but no new frame came, and the texture kept its first picture (charge "--"). Stock screens, `Ctrl+R` and a fresh game start were not affected, and reloading the page in the same view fixed it.

Both pages now load a small watchdog. If data arrives but no frame is drawn in two windows of 700 ms in a row, it reloads the page. The cluster's one-time setup (units, mode) is carried across the reload, and there are at most three reloads per minute. In game every frozen page was live again after about 2.1 s, each with a single reload; `Ctrl+R` and an 8-s pause caused no reload.

### Keys, radial menu, messages

None of the shortcuts clashes with a base-game key while driving. To change them, open Options > Controls and search for "ETK 854". Everything except the presets and the return to the AUTO shift program is also a click in the Actions app (there the target charge moves in 5 % steps).

| Key | Function |
|---|---|
| Alt+1 / 2 / 3 | COMFORT / ECO PRO / SPORT |
| Alt+F | cycle Driving Experience |
| Alt+5 / Alt+4 / Alt+B | AUTO EV / MAX EV / BATTERY CONTROL |
| Alt+E | cycle EV mode |
| Alt+PgUp / PgDn | target charge +10 / -10 % |
| Alt+R | recuperation OFF / LOW / MED / HIGH |
| Alt+K | launch control on / off |
| Alt+G | shift program AUTO, ECO, COMFORT, SPORT, MANUAL |
| Alt+M | presets AUTO / HYBRID / EV / HOLD / SPORT |
| Alt+T | trailer mode |
| Alt+W | xAllrad AWD / 2WD |
| Alt+I | hill descent control on / off (new in 1.2.0, with the offroad level on) |
| Ctrl+Q (game) | DSC, DTC, DSC OFF |
| Alt+H | control panel on the centre screen open / close |
| Alt+, / Alt+. | control panel: rotate left / right (opens it when closed) |
| Alt+J / Alt+Backspace | control panel: press / back |
| Alt+V | centre-screen view ENERGY / MAP / TRAILER / OFFROAD (the last two only if the car has them) |
| Alt+C | cluster view AUTO / HYBRID / EFFICIENCY / SPORT / MINIMAL |

Available but unbound by default: each preset on its own, xAllrad AWD and 2WD. The rear-axle steering selector has no key; it lives in the Actions app, on the control panel and in the radial menu. The offroad level has no key either: Actions app or radial menu.

The radial menu (`E`) holds the DSC modes under Vehicle Features and, on the xAllrad models, "xAllrad: AWD" (orange) or "xAllrad: 2WD". Since 1.2.0 there is also a folder **ETK 854**, made for driving with a gamepad or a wheel. It shows only what the car has:

| Entry | Choices |
|---|---|
| Driving Experience | ECO PRO, COMFORT, SPORT |
| EV Mode | MAX EV, AUTO EV, BATTERY CONTROL |
| Recuperation Level | OFF, LOW, MED, HIGH |
| Trailer Mode | on / off |
| Rear-Axle Steering | OFF, ON + DSC, ON NO DSC |
| Offroad Level | on / off |
| Hill Descent Control | on / off |

Every entry has a fixed place on the ring, so your thumb learns it, and the active choice is orange. You pick a mode directly instead of cycling through SPORT on the way, which would start the engine.

The game's powertrain controls show the DSC button blue, red or grey, blinking only during real interventions.

Every change is confirmed in the message area, e.g. "ETK 854 recuperation: OFF (sailing allowed)" or "LC READY - release brake", and the car explains when it overrules you: "Battery critical - AUTO EV" when it leaves MAX EV below 8 % charge, "Offroad level lowered - speed" above 140 km/h, or why it refuses launch control.

### What changed during development

- **v0.9.0:** cluster and centre screen built and verified offline (unit test, renders through the stock mask), then accepted in game. The first key scheme used function keys, Alt+A, Alt+Up/Down and Alt+L, which collided with the game's own keys (Alt+L unlocks couplers, [chapter 5b](5b-Launch-control-release-brake-throttle-guard-and-safeguards)).
- **Test drives, round 1:** "gear shown wrong" and "DSC flashes all the time" had one main cause: in 0.39.4 an endless CSS animation freezes a vehicle screen. Once the flow arrows moved, the cluster stopped updating and kept the gear from pulling away plus a blinking DSC chip. All motion is script-driven now, the gear field reads the engaged gear instead of the gearbox logic's next decision, and the qualified lamp arrived.
- **Test drives, round 2:** on-board computer, because the hybrid cluster page had replaced the stock average consumption.
- **Test drives, round 3:** ECO caret.
- **v1.0.0:** seven input actions that did nothing in v0.9.1 now work, among them Alt+PgUp/PgDn, Alt+G, Alt+T and Alt+W. BeamNG only enables vehicle actions that the car's parts list as enabled ([chapter 12b](12b-Under-the-hood-data-interface-robustness-and-testing)).
- **1.1.0:** display views, the control panel with its keys, and the web-view watchdog. The panel first had one big click zone over the whole glass, which lit up the whole screen on hover; I wanted one zone per button, hence the fixed grid of 26.
- **1.2.0:** OFFROAD page, charging view, SET and HDC chips, the radial menu folder and `Alt+I`. The cluster follows a change of units at once instead of after a reload. Both screens have their proper typeface back: the game had moved the font file in 0.40, and the pages had fallen back to a substitute.

**Known limits:**

- The layout stays after switching vehicles, and every ActiveHybrid spawn (also a second or AI car) loads it again.
- Two cluster chips only, no LSD chip there; the ECO caret is small.
- The centre screen draws six cylinders on the 30e, shows the PC clock and forgets its history.
- The click zones only work with the mouse cursor visible, and a UI app lying over the screen blocks them. Hovering lights up the zone in green, also over empty slots and value fields, where a click does nothing.
- After a watchdog reload the MAP view shows no road network until `Ctrl+R`.
- The fuel trip average and trip distance reset from the console only; the electric average is a rolling value and does not reset.

---

[← 11a. Cockpit: HUD and Actions app](11a-Cockpit-HUD-and-Actions-app) · [12a. Under the hood: tuning reference →](12a-Under-the-hood-tuning-reference)
