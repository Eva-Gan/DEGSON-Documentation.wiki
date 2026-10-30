
As 800-volt vehicle platforms spread and highway megawatt-class fast-charging networks expand, DC fast-charging power is moving beyond the mainstream 120–180 kW band toward 350 kW and above. Above 500 A, air-cooled cables quickly become impractical in size and weight, making liquid-cooled high-power DC charging connectors the standard configuration direction for ultra-fast charging.

This article covers high-power DC charging connectors within the IEC 62196-3 (DC vehicle coupling) and IEC 61851-23 (DC EV charging station) frameworks, addressing 350–500 kW liquid-cooled ultra-fast charging and the megawatt charging system (MCS) trend, for charging pile manufacturers, ultra-fast charging network operators, and procurement engineers, reflecting the technology and market state as of 2026.

The Core Bottleneck of High-Power Charging: Cable Heating and I²R Loss
A DC charging connector's current capability is limited by cable temperature rise. By Joule's law, resistive heating scales with the square of the current: doubling the current from 250 A to 500 A quadruples the heat for the same conductor. Natural-cooled designs can only suppress temperature rise by enlarging the copper cross-section, which drives cable diameter beyond 70 mm and the complete gun assembly toward or beyond 5 kg, degrading both handling experience and mechanical life.

Liquid cooling places a cooling circuit inside the cable and removes heat directly from the conductor and terminals, significantly raising continuous current capacity without enlarging the cross-section. At the same 500 A rating, a liquid-cooled cable can be roughly half the diameter and weight of an equivalent air-cooled cable, giving the gun a grip close to an ordinary AC charging connector.

How a Liquid-Cooled Charging Gun Works: Cooling Circuit, Monitoring, and Interlocks
A complete cooling circuit consists of cooling channels at the gun-head terminals, cooling hoses running through the cable, a circulation pump and heat exchanger in the charging pile, and the coolant itself. The industry commonly uses a water-glycol mixture, which combines anti-freeze, flame-resistance, and insulation properties. The pump drives the coolant past the terminals and conductor, and the heated fluid returns to the pile-side heat exchanger to release its heat.

Safety monitoring is the other core element. Mainstream designs continuously monitor coolant temperature, flow, and pressure, and trigger power derating or shutdown on leak, insufficient flow, or over-temperature. The cooling circuit and the power circuit are structurally isolated, and the coolant also serves as an insulating medium; there is no designed path for coolant to contact live parts under normal operation.

Liquid Cooling, Air Cooling, and Natural Cooling: Engineering Trade-offs
Natural cooling is simple and maintenance-free and remains mainstream for DC guns below roughly 250 A. Air cooling improves current capability but is limited by ambient temperature and noise. Liquid cooling leads in continuous current capacity, cable weight, and gun-head size, at the cost of system complexity, higher initial cost, and periodic maintenance.

By scenario: urban public fast charging and fleet depot charging are dominated by natural cooling; the share of liquid cooling keeps rising in 350 kW highway ultra-fast charging; megawatt charging for heavy-duty trucks (MCS) will almost certainly adopt liquid cooling. Selection should be based on the project's actual continuous current and charging duration rather than headline power ratings alone.

Selection Criteria: Current Rating, Cooling Reliability, and System Matching
When evaluating a liquid-cooled DC charging gun, procurement engineers are advised to verify in this order:

(1) whether the rated current and voltage match the pile's power, focusing on continuous rather than peak current;

(2) the monitoring dimensions of the cooling system (temperature, flow, pressure, leakage) and its fail-safe strategy;

(3) terminal temperature-rise test data, referencing the limits required by IEC 62196-3;

(4) ingress protection of the complete gun and the sealing design of the cooling circuit itself;

(5) interface protocol and mechanical compatibility with the pile-side cooling module.

DEGSON offers a product line of EV charging connectors covering AC Type 2 and DC CCS interfaces, produced under the IATF 16949 quality management system and holding TÜV and CE certifications. Factory-level customization of cable length, gun-body marking, and standard interface combinations supports ultra-fast charging pile manufacturers from small-batch validation through volume delivery.

In summary, the liquid-cooled high-power DC charging gun turns the cable heating problem from 'enlarge the conductor' into 'remove the heat', an engineering-feasible solution for high-current ultra-fast charging. Selection should center on continuous current capability, cooling system reliability, and pile-side compatibility, rather than rated power alone.

FAQ
Q1: Can a coolant leak from a liquid-cooled charging gun cause electric shock?
A: Not under normal operating conditions. The cooling circuit is structurally isolated from the power circuit, the coolant itself is an insulating medium, and mainstream products monitor flow, pressure, and leakage, derating or shutting down on anomalies. From the user side, visible maintenance is essentially periodic inspection of coolant level and connector sealing.
Q2: How often does a liquid-cooled charging gun need maintenance?
A: The industry commonly recommends annual inspection of coolant condition, pump performance, and hose sealing, with the exact interval per the manufacturer's maintenance manual. By contrast, natural-cooled guns are essentially maintenance-free — a factor still worth weighing for mid- and low-power scenarios.
Q3: Are liquid cooling and oil cooling the same thing?
A: Both are contact-cooling approaches, differing in the medium: liquid cooling mostly uses a water-glycol mixture, while oil cooling uses insulating oil. Oil cooling has characteristics in insulation and immersion heat dissipation, but differs in medium cost and maintenance requirements; water-glycol liquid cooling currently holds the larger share in high-power charging guns.