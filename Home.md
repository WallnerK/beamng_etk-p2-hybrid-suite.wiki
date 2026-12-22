# ETK 854 ActiveHybrid: technical deep dive

Version 1.2.0 for BeamNG.drive 0.41: how every system of the mod works, why it was built that way, and what was measured. New in 1.2.0: five more models (chapter 1c), the offroad level with underbody protection and hill descent control (chapter 8c), charging at a station (chapter 2b), cruise control that holds its speed downhill (chapter 4b), an OFFROAD page, a charging view and a radial menu folder (chapter 11b). Lifting off (chapters 3b and 6b), the engine start out of slow corners (chapter 3a), the early DSC trim (chapter 7a) and manual mode (chapter 6b) are reworked.

## Models in version 1.2.0

15 configurations, tested with BeamNG.drive 0.41: 30e, 40e, 40e Performance, 40e Performance xAllrad, 40e Perf. xAllrad Hauling, 40e Perf. xAllrad Offroad, 40e Perf. Plus, 40e Perf. xAllrad Rear Steer, 35d, 35d Performance, 35d Performance xAllrad, 35d Perf. xAllrad Hauling, 35d Perf. xAllrad Offroad, 35d Perf. Plus, 35d Perf. xAllrad Rear Steer. What changed in each version: [CHANGELOG](https://github.com/WallnerK/beamng_etk-p2-hybrid-suite/blob/main/CHANGELOG.md).

## Chapters

- [1a. P2 hybrid drivetrain: layout and hardware](1a-P2-hybrid-drivetrain-layout-and-hardware)
- [1b. P2 hybrid drivetrain: power, limits and engines](1b-P2-hybrid-drivetrain-power-limits-and-engines)
- [1c. P2 hybrid drivetrain: power curves, before and after](1c-P2-hybrid-drivetrain-power-curves-before-and-after)
- [2a. Operating strategy: two mode axes, engine start and stop](2a-Operating-strategy-two-mode-axes-engine-start-and-stop)
- [2b. Operating strategy: EV modes, torque split, creep and consumption](2b-Operating-strategy-EV-modes-torque-split-creep-and-consumption)
- [3a. Engine start without a jolt: the start sequence](3a-Engine-start-without-a-jolt-the-start-sequence)
- [3b. Engine start without a jolt: torque coordinator, fill loop and switching off](3b-Engine-start-without-a-jolt-torque-coordinator-fill-loop-and-switching-off)
- [4a. Sailing and recuperation: sailing and the four levels](4a-Sailing-and-recuperation-sailing-and-the-four-levels)
- [4b. Sailing and recuperation: one-pedal driving, blended braking and towing](4b-Sailing-and-recuperation-one-pedal-driving-blended-braking-and-towing)
- [5a. Launch control: arming and the preload](5a-Launch-control-arming-and-the-preload)
- [5b. Launch control: release, brake-throttle guard and safeguards](5b-Launch-control-release-brake-throttle-guard-and-safeguards)
- [6a. 8-speed shift program: programs, maps and torque-first](6a-8-speed-shift-program-programs-maps-and-torque-first)
- [6b. 8-speed shift program: shift quality, kickdown and the hybrid in the loop](6b-8-speed-shift-program-shift-quality-kickdown-and-the-hybrid-in-the-loop)
- [7a. Driving dynamics: DSC / DTC with both power sources](7a-Driving-dynamics-DSC-DTC-with-both-power-sources)
- [7b. Driving dynamics: limited-slip differential and xAllrad](7b-Driving-dynamics-limited-slip-differential-and-xAllrad)
- [8a. Chassis: adaptive dampers, springs and steering](8a-Chassis-adaptive-dampers-springs-and-steering)
- [8b. Chassis: active rear-axle steering](8b-Chassis-active-rear-axle-steering)
- [8c. Chassis: offroad level, underbody protection and hill descent control](8c-Chassis-offroad-level-underbody-protection-and-hill-descent-control)
- [9a. Towing: self-leveling, trailer mode and trailer braking](9a-Towing-self-leveling-trailer-mode-and-trailer-braking)
- [9b. Towing: tow hitches, workshop cargo and trailer air supply](9b-Towing-tow-hitches-workshop-cargo-and-trailer-air-supply)
- [9c. Towing: trailer stability](9c-Towing-trailer-stability)
- [10a. Cooling: the uprated package and its PWM fan](10a-Cooling-the-uprated-package-and-its-PWM-fan)
- [10b. Cooling: Performance models and the Performance cooling package](10b-Cooling-Performance-models-and-the-Performance-cooling-package)
- [11a. Cockpit: HUD and Actions app](11a-Cockpit-HUD-and-Actions-app)
- [11b. Cockpit: instrument cluster, centre screen, display views, control panel and controls](11b-Cockpit-instrument-cluster-centre-screen-display-views-control-panel-and-controls)
- [12a. Under the hood: tuning reference](12a-Under-the-hood-tuning-reference)
- [12b. Under the hood: data interface, robustness and testing](12b-Under-the-hood-data-interface-robustness-and-testing)

Back to the [repository](https://github.com/WallnerK/beamng_etk-p2-hybrid-suite) · [download](https://github.com/WallnerK/beamng_etk-p2-hybrid-suite/releases/latest) · [BeamNG repository](https://www.beamng.com/resources/etk-854-activehybrid-p2-plug-in-hybrid-wagon-with-8-speed-automatic-and-xallrad.39713/)
