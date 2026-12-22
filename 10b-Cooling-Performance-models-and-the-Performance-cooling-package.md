# 10b. Cooling: Performance models and the Performance cooling package

The 40e Performance now ships with the game's ttSport turbocharger, the 35d Performance with the Stage 3 turbocharger, and every model with a Performance engine (twelve of the fifteen) gets the Performance cooling package. The power, torque and boost targets are unchanged. What changes is how long the cars can sustain full throttle: the goal was long motorway and track stretches without cooking the turbo or boiling the coolant. The 40e Performance also sounds sportier, with roughly twice the turbo whistle, a louder blow-off and more exhaust pops. The 35d Performance sounds and smokes as it did.

### The idea: the turbo was the symptom

My plan after the third round of test drives was simple: fit the better turbo on the Performance models as standard. Behind it was the impression that they overheated on long full-throttle runs, and the analysis showed the turbo was the symptom, not the cause.

In BeamNG the full-load burn efficiency feeds only two things, fuel use and heat. Every joule that does not become work goes half into the cylinder walls and coolant, half into the exhaust. The tuned ECUs ran 0.21 (40e Performance) and 0.26 (35d Performance) at full load. At full power that put roughly twice the crank output into the cylinder walls on the 40e Performance (about 810 kW) and about one and a half times on the 35d Performance (about 550 kW). The standard radiator sheds only about 4 kW per kelvin, even at 200 km/h. And since the game's turbo temperature is exhaust plus coolant plus oil temperature, a hot engine cooks its turbo too.

A bigger turbo with its higher limit (40e Performance 665 to 800 °C, 35d Performance 720 to 850 °C) alone does not help much: in the thermal model the coolant still passes 120 °C after 5-36 s. So the change went further than my request: bigger turbo, full-load efficiency 0.30, and more cooling exactly where it is needed, at speed.

On the 35d Performance, 0.30 is the standard 35d engine's own full-load value. On the 40e Performance it is a deliberate gameplay lever: a rich-running 550 PS street tune would sit around 0.25-0.26, and even the standard 40e ECU ends at 0.24. Side effect: full-load fuel use drops by about 30 % (40e Performance) and 13 % (35d Performance). The alternative, a more realistic 0.26 with about 8000 W/K of extra cooling, would have been stiffer than the game's race radiator and risked thermostat jitter at low frame rates.

### How it works

The obvious answer, one 10000 W/K radiator, was the wrong one: the base model's no-airflow floor alone would give it 1000 W/K at standstill, so the PWM fan and the steam would practically never run, undoing everything I wanted after the first test drives. Production performance cars solve this with auxiliary radiators in the front air intakes that live on ram air, and that is what the package emulates:

- **Main radiator, PWM fan, thermostat, failsafe and steam:** identical to the standard package, so standstill behaves the same.
- **Auxiliary radiators in the bumper air intakes:** 4600 W/K, ram air only, no floor and no fan. At standstill they do nothing; at speed main plus auxiliary make 10000 W/K, the level of the game's race radiator. At 200 km/h the auxiliary coolers alone remove more than 50 kW.
- **Engine oil cooler:** 240 W/K with a 110 °C oil thermostat, using the base game's oil-cooler values. No ETK six-cylinder has one, and even a 46 kW standstill charge took the oil to 108 °C.

| Road speed | Stock ETK | Uprated package | Performance package |
|---|---|---|---|
| 0 km/h, fan off / full | 444 / 634 | 540 / 1350 | 540 / 1350 |
| 50 km/h | 1889 | 2298 | 4255 |
| 120 km/h | 2842 | 3456 | 6400 |
| 250 km/h | 3496 | 4252 | 7874 |

*Radiator capacity in W/K with the thermostat open.*

The auxiliary coolers use the same trick as the fan: their heat is taken straight out of the coolant. They read the base model's thermostat and coolant state, so a closed thermostat or a leaking circuit cuts them just like the main radiator. They have no mesh of their own and cannot be damaged separately.

<details><summary>Turbo details and 600 s of full throttle in the thermal model</summary>

On the 40e Performance the ttSport part brings half the turbo friction, the higher limit and its own sound; the ECU still sets wastegate, boost map and spool rate. Net effect: about 10 % more net turbine torque at light part load around 1500 rpm (slightly quicker spool), under 1 % at full throttle. On the 35d Performance the ECU cancels the Stage 3 part's extra smoke (41 times stock) and keeps every turbo setting except the temperature limit.

| Variant | 40e Performance | 35d Performance |
|---|---|---|
| Old calibration | turbo over limit after about 2 s, coolant above 120 °C after 5-9 s | turbo over limit after 7-20 s, coolant above 120 °C after 14-36 s |
| Bigger turbo only | coolant above 120 °C after 5-9 s, turbo over its new 800 °C limit after 7-21 s | coolant above 120 °C after 14-36 s |
| + efficiency 0.30 | coolant above 120 °C after 15-47 s | coolant above 120 °C after 23-215 s |
| Full package | no event in 600 s; coolant at most 109 °C up to 30 °C ambient (118 °C at 40 °C) | no event in 600 s; coolant at most 110 °C |

*Offline replica of the game's thermal model at constant rpm and full power, 120 and 250 km/h, 15-40 °C ambient.*

</details>

### Using and tuning it

Vehicle Config > Radiator: "ActiveHybrid Performance Cooling Package (Auxiliary Radiator + Oil Cooler, 850 W PWM Electric Fan)", factory-fitted on every model with a Performance engine. It fits any configuration; putting the uprated package back removes the auxiliary coolers and the oil cooler. The turbos are base-game intake parts (Engine > Intake) and can be swapped back. The efficiency lives in "ECU B58 with Upgrade Turbo (565 PS)" and "ECU N57 with Upgrade Turbos (502 PS)". One catch: a 35d Performance with the stock intake refitted gets a turbo limit of 640 °C, lower than the old 720 °C. There is no HUD chip; modders find `etk854hybrid_auxCoolerKW`, `etk854hybrid_turboTempC`, `etk854hybrid_turboLimitC` and `etk854hybrid_burnEff` in electrics.

### What changed during development

The design went through an investigation, a written specification and a critical review. The review moved the auxiliary coolers out of the shared fan controller into their own controller, declared only by the Performance part, so the standard package stays byte-identical. It caught that the hybrid controller's engine torque and power channels are commanded values, not crank power, which led to a measured crank-power channel for the thermal tests. And it made me rewrite the 40e Performance efficiency rationale as what it is, a gameplay lever.

Status: the package was designed and checked offline against a replica of the game's thermal model. My first drive in the 35d Performance xAllrad behaved as expected, but the systematic in-game full-throttle runs are still pending, so treat the numbers above as design targets. The same model suggests that even the standard 40e's stock turbo can reach its limit after 18-29 s of sustained flat-out running; that is outside this change and not verified in game.

---

[← 10a. Cooling: the uprated package and its PWM fan](10a-Cooling-the-uprated-package-and-its-PWM-fan) · [11a. Cockpit: HUD and Actions app →](11a-Cockpit-HUD-and-Actions-app)
