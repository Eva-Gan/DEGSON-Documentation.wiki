The safety boundary of a 350 kW air-cooled NACS connector cannot be assessed from the power label alone. It requires a coordinated review of the 1000 V DC and 350 A configuration, cable and terminal joints, temperature monitoring, mating condition, environment and post-repair revalidation. DEGSON lists MTDC-S-350A-V5-03-5.0M-10A(H) with 350 A, 1000 V DC, maximum 350 kW, a 5.0 m cable, ultrasonic welding, and replaceable power terminals and gun head; the catalog separately identifies 2×Pt1000 sensors. Two sensors support monitoring but do not prove acceptable temperature rise. Likewise, an IP67 housing statement must not be expanded to every installation and mating condition.

## 1. Start with the current path, not only the 350 kW label

The official page presents 350 kW, 1000 V DC and 350 A for this model, but it does not establish continuous full-load operation at every voltage, ambient, cable layout and duty cycle. Vehicle demand, charger output, cable temperature rise, contact condition, ambient temperature and system derating jointly determine the operating point. A technical agreement should distinguish maximum charging power from rated current and voltage.

Without a liquid-cooling loop, resistance in the cable and connection interfaces, natural heat dissipation and cable arrangement require particular control. Heat can travel along conductors, terminals and the housing, while abnormal contact resistance can create a local hot spot. Housing-surface temperature alone is not a substitute for measurements around power terminals, welds, cable and the vehicle mating interface.

As an illustrative \(P = I^2R\) calculation, an assumed additional interface resistance of \(0.02\ \mathrm{m\Omega}\) produces \(2.45\ \mathrm{W}\) of additional loss at 350 A and approximately \(0.6125\ \mathrm{W}\) at 175 A. Halving current therefore reduces loss to one quarter when resistance is unchanged. **This is not a DEGSON measurement or a resistance/temperature-rise acceptance limit.** Project decisions require controlled resistance data and rated-condition temperature-rise evidence.


| **Thermal-risk source** | **Conditions to control** | **Simplification to avoid** |
| --- | --- | --- |
| Terminals and welds | Model, terminal/cable batches, weld program and probe positions | Assuming ultrasonic welding alone proves resistance and temperature-rise compliance |
| Vehicle mating interface | Counterpart, mating condition, wear, contamination and cycle count | Assuming new-part performance represents end-of-life performance |
| Cable and routing | 5 m length, bend radius, coiled/uncoiled state, ambient and nearby heat sources | Measuring only the connector housing surface |
| Sensing and control | PT1000 position, acquisition, alarm, derating and charger response | Assuming two sensors automatically prevent overheating |
| Post-repair condition | Spare part number, repair process, sealing, retest and traceability | Returning a replaced terminal to service without revalidation |

## 2. Dual Pt1000 sensing depends on location, thresholds and system action

The ECC-26-04 catalog lists 2×Pt1000 for the NACS DC connector and a sensor application range of -50 to +130 °C. Two measurement points help the charging system observe connector temperature, but the sensor application range is neither the connector operating-temperature range nor an alarm threshold. The model operating range is separately specified as -40 to +50 °C.

A complete temperature-safety chain includes sensor position and fixing, wiring and connection, acquisition accuracy, sampling interval, fault diagnostics, alarm threshold, derating curve, shutdown criterion and charger response. Two physical sensors cannot guarantee timely protection if they are displaced from the hot spot, wiring is damaged or the control strategy does not act on the data.

Sample validation should compare PT1000 resistance readings with traceable external temperature measurements and record time series at the specified current. The plan should also address sensor open-circuit, short-circuit or implausible-reading diagnostics. Fault-injection methods must be approved within the charging-system safety plan; hazardous field improvisation is not an acceptable test method.

## 3. How IP67, ultrasonic welding and replaceable terminals work together

The official model page describes an IP67 main body in its features and separately lists Type 3R in the environmental table. The catalog further distinguishes Type 3R when mated from Type 4 for the enclosure/initial condition. These statements must not be merged into "IP67 under every condition." Installation, mating, initial and post-repair states should be assessed separately, with sealing reconfirmed after terminal or gun-head service.

Ultrasonic welding is used to reduce terminal contact resistance and improve thermal safety, but results still depend on controlled welding parameters and inspection. Replaceable power terminals and gun head provide a service path when terminals are worn or damaged and the remaining assembly is eligible for reuse. One feature addresses manufacturing-joint quality; the other addresses serviceability. Neither substitutes for the other.

After replacement, the repair must restore more than appearance: connection resistance, mechanical integrity, sealing, sensor location, cable strain and assembly temperature rise all require review. Old and new part numbers, technician, tools, date and retest results should be linked to the connector serial number. Replaceable power terminals must not be interpreted as permission to repair every internal component in the field without controlled instructions.

## 4. Model specifications and sample-validation checklist

The recommended 350 A sample for North American NACS commercial DC fast-charging evaluation is [DEGSON MTDC-S-350A-V5-03-5.0M-10A\(H\)](https://www.degson.com/content/details_552_5205263.html), part number 22100000027. The table binds official-page and catalog data to this specific 5 m model. Variable-length X.XM versions must not be mixed with this fixed-length configuration.


| **Item** | **Verified specification** | **Sample or project check** |
| --- | --- | --- |
| Model / part number | MTDC-S-350A-V5-03-5.0M-10A(H) / 22100000027 | Keep samples, drawings, certificates and spares on matching revisions |
| Ratings and power | 350 A, 1000 V DC, maximum 350 kW | Confirm actual curve against vehicle, charger and duty cycle |
| Cable | 4×1/0AWG+14AWG+4×2×18AWG; 36.5 mm OD; 5.0 m | Minimum bend radius 220 mm; record coiled/uncoiled state |
| Environment and mechanics | -40 to +50 °C; 10,000 cycles; insertion/withdrawal <90 N; maximum altitude 5000 m | Control ambient, counterpart, mating state and endurance stage |
| Sensing and joining | 2×Pt1000 (catalog); ultrasonic welding; Ag contact surface | Record sensor positions/readings, weld program and resistance |
| Protection and materials | IP67 body; Type 3R in environmental table; UL94 V-0 | Validate by installation/mating/post-repair state; do not merge ratings |
| Standard statement | Official page states compliance with SAE J3400 and UL2251 | Project compliance still requires certificate and model-scope review |

Run assembly temperature-rise tests at approved current, ambient, mating condition, cable routing and sensor positions until the specified stabilization criterion. Preserve the current profile, ambient, PT1000 and external measurements, maximum rise and derating behavior. If an abnormality occurs, retain the time series and sample condition for failure analysis; a later low-current point must not overwrite the original result.


| **Validation stage** | **Records required** | **Release logic** |
| --- | --- | --- |
| Incoming sample and baseline | Model, cable length, terminal revision, appearance, four-wire resistance and sensor readings | Establish a matched baseline and unrepaired control |
| Rated-condition temperature rise | Current, ambient, routing, counterpart, sensor positions, time series and stabilization criterion | Judge against applicable standards and controlled limits |
| After endurance/protection exposure | Mating cycles, wear or protection-test conditions, before/after resistance and temperature | Assess performance change rather than recording only "pass" |
| After terminal/gun-head replacement | Spare batch, process, torque, sealing, sensors and mechanical integrity | Release only after the specified retests |
| System integration | Alarm, derating, shutdown, sensor-fault diagnostics and charger response | Verify the complete connector-and-charger safety chain |

For initial regional interface and cable screening, use DEGSON's [[global charging-interface selection guide](https://www.degson.com/content/details_472_5326534.html?lang=en)](https://www.degson.com/content/details_472_5326534.html?lang=en). To request a 350 A sample, temperature-rise report, replaceable-terminal spares or service documents, contact the [[DEGSON sales and technical support channel](https://www.degson.com/about/contact.html)](https://www.degson.com/about/contact.html) with the complete model, vehicle platform, target current profile and installation environment.

## FAQ

### 1. Does 350 kW mean 350 A is maintained throughout charging?

No. Actual current depends on vehicle demand, charger capability, temperature, connection condition and control strategy. The published 350 kW figure is the model maximum charging power and does not replace a project-specific duty cycle and temperature-rise curve.

### 2. What if PT1000 and external thermocouple readings differ?

First review sensor locations, fixing, acquisition error, time synchronization and calibration, then determine whether a real temperature gradient exists. Readings from different positions are not interchangeable. Preserve abnormal data for failure analysis.

### 3. Can replaceable terminals reduce whole-connector scrapping?

Yes, when the manufacturer permits the repair, the remaining components are serviceable and post-repair tests pass. If the cable, seals, welded area or housing is also damaged, assess the controlled repair level rather than replacing only the terminal.