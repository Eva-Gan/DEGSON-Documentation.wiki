<html>
<body>
<!--StartFragment--><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 5px; color: rgb(0, 0, 0) !important; border-bottom: 3px solid rgb(89, 173, 24); padding: 0px 0px 11px; line-height: 15px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The harness layout of two-wheelers has distinct constraints: harness runs are short, much of the routing is on the outside of the frame, and the overall vehicle package is highly sensitive to cost and assembly efficiency. Each additional independent connector housing adds a set of mating interfaces and a sealing surface, which in turn introduces additional failure risk points; it also increases cable length, since cables must avoid moving components such as the swinging swingarm and suspension, raising the complexity of routing design and increasing overall vehicle material and assembly labor costs. This is the underlying reason why e-bike and electric motorcycle OEMs tend to reduce the number of connectors.<br style="color: rgb(0, 0, 0) !important;">​<br style="color: rgb(0, 0, 0) !important;"></span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;"><br style="color: rgb(0, 0, 0) !important;">Two-wheeler connectors combine power and signal in one housing to reduce mating points, seals and harness branches, but the design is only valid when current sharing, shared-return offset and mixed-load temperature rise are verified on the selected DEGSON part number.The advantages of the integrated solution are straightforward: only one mating operation, one locking structure, and one sealing barrier are required; during assembly, only this single interface needs to be mated and inspected, reducing the probability of missed mating and protection failure, which is very well suited to centralized mating scenarios such as battery charging/discharging and motor interfaces.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">However, integrating power and signal in the same housing is not without cost. The power circuit and the signal circuit will share the same thermal environment and electric-field environment inside the housing; heat from the high-current power contacts will be conducted to the signal contacts, and voltage fluctuations and current changes in the power circuit will also bring electromagnetic crosstalk risks. This article focuses on the current-sharing mechanism among paralleled power contacts, the impact of 120 A high-current operation on a 2 A signal circuit, and how to select parts based on actual vehicle operating conditions rather than simply choosing a specific part number from nominal datasheet parameters.<br style="color: rgb(0, 0, 0) !important;"></span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What Does a Combined Housing Actually Buy?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">One shell carries the power path and the signal path through a single mating interface, so the vehicle gets one connector pair, one latch and one seal instead of two, at the cost of a shared thermal and electrical environment.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What it saves</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Four things disappear when the two circuits are merged: a second housing pair, a second sealing interface that can leak, a second latch that can be left half-closed, and a second harness branch that has to be routed and strain-relieved around the swingarm. On a vehicle where the battery interface is opened at every swap, those savings are counted per event, not per vehicle.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What it costs</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The signal contacts now sit inside a cavity warmed by the power contacts, and the power contacts lose some of the surface they would have had in a dedicated housing. Neither is fatal; both have to be designed for rather than discovered in validation.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Where the design has to answer</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Three questions decide whether the merged housing is the right choice: how the current divides between the parallel power contacts, how much voltage the signal contact sees across the shared return, and whether the temperature-rise evidence was produced with both circuits energised.</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">How Does Current Share Between Parallel Power Contacts?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Parallel contacts do not divide current equally; they divide it inversely to their resistance, so a small difference in contact resistance or crimp quality moves a disproportionate share of the current into one path.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Why the split is uneven</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Two contacts in parallel carry current in inverse proportion to their path resistance, and path resistance is dominated by the contact interface plus the crimp joint. A 15 percent higher resistance on one side does not produce a 15 percent lower current on that side at equal voltage drop across the pair; it produces a redistribution that also changes with temperature, because the hotter path rises in resistance and pushes current to the cooler one. The process is stable but not equal, and the worst case is the moment before thermal equilibrium.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What it means for the rating</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The rating of a two-contact power path is not twice the rating of one contact. It is the current at which the hotter of the two paths still stays inside the permitted rise, which is why the condition behind the number matters more than the number itself.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What controls it in production</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Crimp height and pull-off value on both sides, terminal plating from the same batch, and a connector body that keeps both contacts at the same depth in the housing. One under-crimped side is enough to make the pair behave like a single contact with a hot neighbour.</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What Does the Signal Contact See While Power Flows?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The signal contact sees three things it would not see alone: a warmer cavity, a shared return path, and a small voltage offset produced by the current flowing through the common return and the contact resistance of the power pair.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The shared return</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">A 2 A signal is small, but the return conductor it shares is carrying the power current. Any resistance in that shared path appears as a DC offset in series with the signal, and that offset moves when the load changes. For a current-sense or thermistor line this offset is a measurement error; for a digital line it is usually harmless until the threshold is reached.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The thermal side</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Signal contacts sit close to the power contacts inside the same cavity. The 2 A current adds almost nothing, but the cavity temperature is set by the power pair, so the signal contact runs at the cavity temperature rather than at ambient. Insulation resistance falls with temperature, which is why the insulation figure is quoted at 500 V DC after the thermal and humidity tests rather than before.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The design answer</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Keep the signal return on its own contact rather than borrowing the power return, place the signal pair away from the hottest power contact, and treat the shared cavity temperature as the signal contact operating temperature.</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Which Part number Fits a Mixed Power and Signal Interface?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><br style="color: rgb(0, 0, 0) !important;"></p><div style="overflow-wrap: break-word; color: rgb(0, 0, 0) !important; text-align: center;"><img src="https://oss.degson.com/upload/image/20261204/20261204130449_85514.jpg" data-ke-src="https://oss.degson.com/upload/image/20261204/20261204130449_85514.jpg" alt="" style="border: 0px; color: rgb(0, 0, 0) !important; font-size: 14px;"></div><span style="color: rgb(0, 0, 0) !important; font-size: 14px;"><br style="color: rgb(0, 0, 0) !important;">The following table compares DEGSON integrated solutions with industry-standard requirements for 120A/50A classes; each code is then stated with its condition in the paragraphs that follow, so a candidate can be checked without a second enquiry.</span><p style="overflow-wrap: break-word; margin: 5px 0px; color: rgb(0, 0, 0) !important;"><br style="color: rgb(0, 0, 0) !important;"></p>
Part number | Power path | Signal path | Temperature-rise condition | IP condition | Mechanical endurance | Operating temperature
-- | -- | -- | -- | -- | -- | --
PM-EBBH-2006-M | 120 A at 72 V AC | 2 A | 50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1) | IP67 on mated pair and socket side, 1 m / 30 min (GB/T 4208-2017) | 3000 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a) | -40 to +105 °C
SA-EBBL-2105-F | 50 A at 110 V DC | 2 A | 50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1) | IP67 on mated pair and socket side | 3000 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a) | -40 to +105 °C
RA-EBBFA-2010-M | 50 A at 72 V DC | 5 A | 50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1) | IP67 both ends | 5000 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a) | -40 to +105 °C
PM-EBM-3006-M | 15 A at 60 V AC | 2 A | 50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1) | IP67 mated | 100 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a) | -40 to +80 °C
PM-EBIC-2003-M | 20 A at 48 V DC | 2 A | 50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1) | IP67 mated | 200 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a) | -40 to +105 °C

<p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px; color: rgb(0, 0, 0) !important;"><br style="color: rgb(0, 0, 0) !important;"></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">PM-EBBH-2006-M</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Part number: PM-EBBH-2006-M</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Power path: 120 A at 72 V AC</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Signal path: 2 A</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Operating temperature: -40 to +105 °C</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">IP condition: IP67 on mated pair and socket side, 1 m / 30 min per GB/T 4208-2017</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Cycle test: 3000 cycles at 8-10/min without load, per GB/T 5095.5-1997 9a</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Wire gauge: 4AWG(Power)+22AWG(Signal ); the rise figure holds for that gauge only</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Mated state: fully mated with the latch engaged</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Product page:</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><a href="https://www.degson.com/product/classify20_3862229.html?lang=en" data-ke-src="https://www.degson.com/product/classify20_3862229.html?lang=en" style="color: rgb(0, 0, 0) !important; caret-color: red; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://www.degson.com/product/classify20_3862229.html?lang=en</span></a></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">SA-EBBL-2105-F</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Part number: SA-EBBL-2105-F </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Power path: 50 A at 110 V DC</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Signal path: 2 A</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Operating temperature:-40 to +105 °C</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">IP condition: IP67 on mated pair and socket side</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Cycle test: 3000 cycles, same method</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Wire gauge: 9AWG(Power)+16AWG(PE)+22AWG(Signal); the rise figure holds for that gauge only </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Mated state: fully mated with the latch engaged</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Product page:</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><a href="https://www.degson.com/product/productlist20_2211979.html?lang=en" data-ke-src="https://www.degson.com/product/productlist20_2211979.html?lang=en" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://www.degson.com/product/productlist20_2211979.html?lang=en</span></a></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">RA-EBBFA-2010-M</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Part number: RA-EBBFA-2010-M</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Power path: 50 A at 72 V DC</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Signal path: 5 A</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Operating temperature: -40 to +105 °C </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">IP condition: IP67 both ends</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Cycle test: 5000 cycles, same method</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Wire gauge: 9AWG(Power)+22AWG(Signal); the rise figure holds for that gauge only</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Mated state: fully mated with the latch engaged</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Product page: </span><a href="https://www.degson.com/product/productlist20_2211961.html?lang=en" data-ke-src="https://www.degson.com/product/productlist20_2211961.html?lang=en" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://www.degson.com/product/productlist20_2211961.html?lang=en</span></a></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">PM-EBM-3006-M</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Part number: PM-EBM-3006-M</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Power path: 15 A at 60 V AC</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Signal path: 2 A</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Operating temperature: -40 to +80 °C</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">IP condition: IP67 mated</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Cycle test: 100 cycles, same method </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Wire gauge: 1.5mm²（Power）+0.14mm²（Signal）; the rise figure holds for that gauge only </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Mated state: fully mated with the latch engaged </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Product page: </span><a href="https://www.degson.com/product/classify20_2211963.html?lang=en" data-ke-src="https://www.degson.com/product/classify20_2211963.html?lang=en" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://www.degson.com/product/classify20_2211963.html?lang=en</span></a></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">PM-EBIC-2003-M</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Part number: PM-EBIC-2003-M</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Power path: 20 A at 48 V DC</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Signal path: 2 A</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Operating temperature: -40 to +105 °C</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">IP condition: IP67 mated</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Cycle test: 200 cycles, same method</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Wire gauge: 14AWG（Power）+26AWG（Signal）; the rise figure holds for that gauge only</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Mated state: fully mated with the latch engaged</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate;</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Measurement basis</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Contact resistance at the termination face is under 10 mΩ for 1.0 mm terminals and under 5 mΩ for 2.4 mm, per GB/T 5095.2-1997 2a; insulation is above 100 MΩ at 500 V DC; dielectric withstand is 500 V AC for 1 min with leakage under 5 mA. Where a field above reads "per this part datasheet", the value is not published in this article and must be read from the code before the number is reused.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Ingress Protection (IP) Testing</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">IP testing follows IEC 60529:2013 (identical to GB/T 4208-2017). The IP rating shall be clearly defined as either receptacle-only or fully mated &amp; locked condition. For DEGSON micro-mobility connectors, published IP ratings are validated under fully mated and locked state.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Certification and material status</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;"> UL94 V-0 describes the housing material, not a product certification; IATF 16949 is a company-level management system and certifies no individual part;</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What Does the Temperature-Rise Test Prove for a Mixed Load?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">It proves one thing only: that at the tested current, with the tested wire, in the tested mated state, the terminal stays inside the permitted rise. It does not prove the same for a different build, and it does not test the two circuits separately when the real load runs them together.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The condition behind the number</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">The rated current is measured with the power current and the signal current energised together for two hours, with a thermocouple on the contact, and the acceptance criterion is a terminal rise of 50 K or less, per GB/T 5095.3-1997 5a and IEC 60512-5-1. A rise figure without the wire gauge, the mated state and the duration is not reproducible, which is why these three travel with the number.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Where the test stops being representative</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Four changes invalidate the result: a different wire gauge, a different crimp on either power contact, an unmated or single-side state, and an added enclosure that removes convection. The last one is the most common mistake on a two-wheeler, because the connector usually ends up inside a battery box or behind bodywork that the bench did not have.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What to add for a mixed load</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Measure both power contacts, not the pair as a single point, so an uneven split shows up; log the signal contact temperature as well, because it runs at cavity temperature rather than at ambient; and repeat after the mechanical endurance test, since 3000 cycles change the contact interface.</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Three Checks Before You Approve a Combined Interface</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px 25px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">1. Check that the current is measured on both power contacts, so an uneven split appears as a temperature difference rather than being averaged away.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px 25px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">2. Check that the signal return is its own contact, not borrowed from the power return, and that the signal pair is placed away from the hottest power contact.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px 25px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">3. Check the temperature-rise figure against your wire gauge, your crimp and your mated state; a 50 K result on another build describes another build.</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Five Common Mistakes</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px 25px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">1. Treating a two-contact power path as twice the rating of one contact.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px 25px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">2. Quoting a rise figure without the wire gauge, duration and mated state that produced it.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px 25px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">3. Measuring the power pair as one point and losing the uneven split between the two contacts.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px 25px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">4. Borrowing the power return for the signal, then reading the resulting offset as sensor drift.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 8px 25px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">5. Validating on a bench and mounting the connector inside an enclosure that removes convection.</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">FAQ</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">[Category] Micro-Mobility Connector &gt; Product specifications | Power and signal integration</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Q1: Why can a two-terminal power path not simply double the rating?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 8px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">A: Because paralleled terminals do not share current equally: they split it in inverse proportion to path resistance, which is dominated by the spring contact interface and the crimp joint. A slightly higher resistance on one side, or an under-crimped joint, pushes far more than its share into the other path, and that split drifts with temperature. The rating is therefore the current at which the hotter side still stays within the allowed terminal rise, measured with both circuits energised for two hours at a 50 K limit. For PM-EBBH-2006-M the 120 A figure is a mixed-load result, not twice a single-terminal value.</span></p><p align="left" style="overflow-wrap: break-word; margin: 4px 0px 13px; color: rgb(0, 0, 0) !important; line-height: 15px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Applicable Models: DEGSON PM-EBBH-2006-M; SA-EBBL-2105-F | Audience: OEM electrical engineers, battery pack designers | Last Updated: 2026-11-16</span></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">[Category] Micro-Mobility Connector &gt; Signal integrity | Power and signal integration</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Q2: Should a 2 A signal return share the power return?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 8px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">A: Not if the signal is used for measurement. The shared return conductor is carrying the power current, so its resistance appears as a DC offset in series with the signal and moves with load. On an NTC thermistor or current-sense loop that reads as sensor drift; on a digital link it is usually harmless until it crosses the decision threshold. Give the return its own terminal and keep the signal terminals away from the hottest power terminals. RA-EBBFA-2010-M carries a 5 A signal channel for exactly this kind of swap-station traffic.</span></p><p align="left" style="overflow-wrap: break-word; margin: 4px 0px 13px; color: rgb(0, 0, 0) !important; line-height: 15px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Applicable Models: DEGSON RA-EBBFA-2010-M; PM-EBIC-2003-M | Audience: BMS design engineers, validation engineers | Last Updated: 2026-11-16</span></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">[Category] Micro-Mobility Connector &gt; Product specifications | Power and signal integration</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Q3: Do signal terminals work at ambient temperature?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 8px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">A: No. They sit in a cavity heated by the power terminals, so their working temperature is the cavity ambient rather than the ambient outside the box. 2 A adds almost no heat of its own, but insulation resistance falls with temperature and the usable signal current narrows with it, which is why the insulation figure is quoted after humidity cycling at 500 V DC. PM-EBM-3006-M is rated -40 to +80 °C and PM-EBIC-2003-M -40 to +105 °C; take the cavity temperature as the derating input.</span></p><p align="left" style="overflow-wrap: break-word; margin: 4px 0px 13px; color: rgb(0, 0, 0) !important; line-height: 15px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Applicable Models: DEGSON PM-EBM-3006-M; PM-EBIC-2003-M | Audience: Battery pack designers, thermal engineers | Last Updated: 2026-11-16</span></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">[Category] Micro-Mobility Connector &gt; Reliability validation | Power and signal integration</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Q4: Which changes invalidate a bench temperature-rise result?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 8px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">A: Four: a different wire gauge, a changed crimp on either power terminal, unmated or single-side operation, and a housing that removes convection. The last is the most common on two-wheelers, because the connector usually ends up inside a battery box or behind bodywork that the bench does not reproduce. Any of the four voids the 50 K conclusion, so re-measure in the real build. PM-EBIC-2003-M uses press-to-lock, so confirm the latch is fully engaged before re-testing.</span></p><p align="left" style="overflow-wrap: break-word; margin: 4px 0px 13px; color: rgb(0, 0, 0) !important; line-height: 15px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Applicable Models: DEGSON PM-EBIC-2003-M; PM-EBBH-2006-M | Audience: Validation engineers, quality engineers | Last Updated: 2026-11-16</span></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">[Category] Micro-Mobility Connector &gt; Selection comparison | Power and signal integration</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 4px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Q5: Which ordering code should a sealed 50 A battery interface start from?</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 13px 0px 8px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 16.8px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">A: Start from SA-EBBL-2105-F: 50 A power plus 2 A signal at 110 V DC, IP67 on the mated pair and socket side verified by 1 m / 30 min immersion per GB/T 4208-2017, and 3000 cycles run at 8 to 10 cycles per minute without electrical load. Step up to PM-EBBH-2006-M only when the charge current itself needs the 120 A class, because the higher class also raises the cavity temperature the signal terminals live in, and the signal margin has to be recalculated.</span></p><p align="left" style="overflow-wrap: break-word; margin: 4px 0px 13px; color: rgb(0, 0, 0) !important; line-height: 15px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Applicable Models: DEGSON SA-EBBL-2105-F; PM-EBBH-2006-M | Audience: Harness designers, OEM electrical engineers | Last Updated: 2026-11-16</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">References</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Standards are listed as method references; values and their conditions are stated in the body text.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Current-carrying and temperature-rise methods: GB/T 5095.3-1997 5a and IEC 60512-5-1</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">(</span></strong><a href="https://iec.ch/dyn/www/f?p=103:38:401062819185151::::FSP_ORG_ID,FSP_APEX_PAGE,FSP_PROJECT_ID:1373,20,10222" data-ke-src="https://iec.ch/dyn/www/f?p=103:38:401062819185151::::FSP_ORG_ID,FSP_APEX_PAGE,FSP_PROJECT_ID:1373,20,10222" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://iec.ch/dyn/www/f?p=103:38:401062819185151::::FSP_ORG_ID,FSP_APEX_PAGE,FSP_PROJECT_ID:1373,20,10222</span></a><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">)</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">These define the two-hour energisation with thermocouple measurement and the terminal rise criterion quoted for the codes above.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Contact resistance method: GB/T 5095.2-1997 2a</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">(</span></strong><a href="https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D7A101D3A7E05397BE0A0AB82A" data-ke-src="https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D7A101D3A7E05397BE0A0AB82A" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D7A101D3A7E05397BE0A0AB82A</span></a><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">)</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Defines the DC measurement at the termination face with limits of 10 mOhm for a 1.0 mm terminal and 5 mOhm for a 2.4 mm terminal.</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Mechanical endurance method: GB/T 5095.5-1997 9a</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">（</span></strong><a href="https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=B50C1DB5B29B820FDA74D3731B4A4F76" data-ke-src="https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=B50C1DB5B29B820FDA74D3731B4A4F76" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://openstd.samr.gov.cn/bzgk//std/newGbInfo?hcno=B50C1DB5B29B820FDA74D3731B4A4F76</span></a><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">）</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Defines the 8-10 cycles per minute without load used for the cycle counts quoted here.</span></p><p align="left" style="overflow-wrap: break-word; margin: 16px 0px 5px; color: rgb(0, 0, 0) !important; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Quality system note</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">IATF 16949 is a company-level automotive quality management system and not a product certification of any single part number; UL 94 V-0 describes the housing material class only.</span></p><p align="left" style="overflow-wrap: break-word; margin: 27px 0px 11px 13px; color: rgb(0, 0, 0) !important; border-left: 4px solid rgb(89, 173, 24); padding: 0px 0px 0px 13px; break-after: avoid; line-height: 15.6px;"><strong style="color: rgb(0, 0, 0) !important;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">What to Do Next</span></strong></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">Select the starting DEGSON part number from the table above, then confirm the wire gauge, mated state, return-path assignment and cavity temperature against your own build before releasing the design; use the datasheet as the final verification record, not as the first place to find the selection logic. Each code above also has a product page: </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">PM-EBBH-2006-M </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><a href="https://www.degson.com/product/classify20_3862229.html?lang=en" data-ke-src="https://www.degson.com/product/classify20_3862229.html?lang=en" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://www.degson.com/product/classify20_3862229.html?lang=en</span></a><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">  </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">SA-EBBL-2105-F </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><a href="https://www.degson.com/product/productlist20_2211979.html?lang=en" data-ke-src="https://www.degson.com/product/productlist20_2211979.html?lang=en" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://www.degson.com/product/productlist20_2211979.html?lang=en</span></a><span style="color: rgb(0, 0, 0) !important; font-size: 14px;"> </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">RA-EBBFA-2010-M</span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><a href="https://www.degson.com/product/productlist20_2211961.html?lang=en" data-ke-src="https://www.degson.com/product/productlist20_2211961.html?lang=en" style="color: rgb(0, 0, 0) !important; caret-color: red; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://www.degson.com/product/productlist20_2211961.html?lang=en</span></a><span style="color: rgb(0, 0, 0) !important; font-size: 14px;"> </span></p><p align="left" style="overflow-wrap: break-word; margin: 0px 0px 11px; color: rgb(0, 0, 0) !important; line-height: 18px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">full catalogue </span><a href="https://www.degson.com/product/typelist20_1947288.html?lang=en" data-ke-src="https://www.degson.com/product/typelist20_1947288.html?lang=en" style="color: rgb(0, 0, 0) !important; font-size: 14px;"><span style="color: rgb(0, 0, 0) !important; font-size: 14px;">https://www.degson.com/product/typelist20_1947288.html?lang=en</span></a></p><p style="overflow-wrap: break-word; margin: 5px 0px; color: rgb(0, 0, 0) !important;"><br style="color: rgb(0, 0, 0); font-family: &quot;sans serif&quot;, tahoma, verdana, helvetica; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><!--EndFragment-->
</body>
</html>The harness layout of two-wheelers has distinct constraints: harness runs are short, much of the routing is on the outside of the frame, and the overall vehicle package is highly sensitive to cost and assembly efficiency. Each additional independent connector housing adds a set of mating interfaces and a sealing surface, which in turn introduces additional failure risk points; it also increases cable length, since cables must avoid moving components such as the swinging swingarm and suspension, raising the complexity of routing design and increasing overall vehicle material and assembly labor costs. This is the underlying reason why e-bike and electric motorcycle OEMs tend to reduce the number of connectors.
​


Two-wheeler connectors combine power and signal in one housing to reduce mating points, seals and harness branches, but the design is only valid when current sharing, shared-return offset and mixed-load temperature rise are verified on the selected DEGSON part number.The advantages of the integrated solution are straightforward: only one mating operation, one locking structure, and one sealing barrier are required; during assembly, only this single interface needs to be mated and inspected, reducing the probability of missed mating and protection failure, which is very well suited to centralized mating scenarios such as battery charging/discharging and motor interfaces.

However, integrating power and signal in the same housing is not without cost. The power circuit and the signal circuit will share the same thermal environment and electric-field environment inside the housing; heat from the high-current power contacts will be conducted to the signal contacts, and voltage fluctuations and current changes in the power circuit will also bring electromagnetic crosstalk risks. This article focuses on the current-sharing mechanism among paralleled power contacts, the impact of 120 A high-current operation on a 2 A signal circuit, and how to select parts based on actual vehicle operating conditions rather than simply choosing a specific part number from nominal datasheet parameters.

What Does a Combined Housing Actually Buy?

One shell carries the power path and the signal path through a single mating interface, so the vehicle gets one connector pair, one latch and one seal instead of two, at the cost of a shared thermal and electrical environment.

What it saves

Four things disappear when the two circuits are merged: a second housing pair, a second sealing interface that can leak, a second latch that can be left half-closed, and a second harness branch that has to be routed and strain-relieved around the swingarm. On a vehicle where the battery interface is opened at every swap, those savings are counted per event, not per vehicle.

What it costs

The signal contacts now sit inside a cavity warmed by the power contacts, and the power contacts lose some of the surface they would have had in a dedicated housing. Neither is fatal; both have to be designed for rather than discovered in validation.

Where the design has to answer

Three questions decide whether the merged housing is the right choice: how the current divides between the parallel power contacts, how much voltage the signal contact sees across the shared return, and whether the temperature-rise evidence was produced with both circuits energised.

How Does Current Share Between Parallel Power Contacts?

Parallel contacts do not divide current equally; they divide it inversely to their resistance, so a small difference in contact resistance or crimp quality moves a disproportionate share of the current into one path.

Why the split is uneven

Two contacts in parallel carry current in inverse proportion to their path resistance, and path resistance is dominated by the contact interface plus the crimp joint. A 15 percent higher resistance on one side does not produce a 15 percent lower current on that side at equal voltage drop across the pair; it produces a redistribution that also changes with temperature, because the hotter path rises in resistance and pushes current to the cooler one. The process is stable but not equal, and the worst case is the moment before thermal equilibrium.

What it means for the rating

The rating of a two-contact power path is not twice the rating of one contact. It is the current at which the hotter of the two paths still stays inside the permitted rise, which is why the condition behind the number matters more than the number itself.

What controls it in production

Crimp height and pull-off value on both sides, terminal plating from the same batch, and a connector body that keeps both contacts at the same depth in the housing. One under-crimped side is enough to make the pair behave like a single contact with a hot neighbour.

What Does the Signal Contact See While Power Flows?

The signal contact sees three things it would not see alone: a warmer cavity, a shared return path, and a small voltage offset produced by the current flowing through the common return and the contact resistance of the power pair.

The shared return

A 2 A signal is small, but the return conductor it shares is carrying the power current. Any resistance in that shared path appears as a DC offset in series with the signal, and that offset moves when the load changes. For a current-sense or thermistor line this offset is a measurement error; for a digital line it is usually harmless until the threshold is reached.

The thermal side

Signal contacts sit close to the power contacts inside the same cavity. The 2 A current adds almost nothing, but the cavity temperature is set by the power pair, so the signal contact runs at the cavity temperature rather than at ambient. Insulation resistance falls with temperature, which is why the insulation figure is quoted at 500 V DC after the thermal and humidity tests rather than before.

The design answer

Keep the signal return on its own contact rather than borrowing the power return, place the signal pair away from the hottest power contact, and treat the shared cavity temperature as the signal contact operating temperature.

Which Part number Fits a Mixed Power and Signal Interface?





The following table compares DEGSON integrated solutions with industry-standard requirements for 120A/50A classes; each code is then stated with its condition in the paragraphs that follow, so a candidate can be checked without a second enquiry.


Part number

Power path

Signal path

Temperature-rise condition

IP condition

Mechanical endurance

Operating temperature

PM-EBBH-2006-M

120 A at 72 V AC

2 A

50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1)

IP67 on mated pair and socket side, 1 m / 30 min (GB/T 4208-2017)

3000 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a)

-40 to +105 °C

SA-EBBL-2105-F

50 A at 110 V DC

2 A

50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1)

IP67 on mated pair and socket side

3000 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a)

-40 to +105 °C

RA-EBBFA-2010-M

50 A at 72 V DC

5 A

50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1)

IP67 both ends

5000 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a)

-40 to +105 °C

PM-EBM-3006-M

15 A at 60 V AC

2 A

50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1)

IP67 mated

100 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a)

-40 to +80 °C

PM-EBIC-2003-M

20 A at 48 V DC

2 A

50 K limit, 2 h, power and signal energised together (GB/T 5095.3-1997 5a / IEC 60512-5-1)

IP67 mated

200 cycles, 8-10/min, no load (GB/T 5095.5-1997 9a)

-40 to +105 °C



PM-EBBH-2006-M

Part number: PM-EBBH-2006-M

Power path: 120 A at 72 V AC

Signal path: 2 A

Operating temperature: -40 to +105 °C

IP condition: IP67 on mated pair and socket side, 1 m / 30 min per GB/T 4208-2017

Cycle test: 3000 cycles at 8-10/min without load, per GB/T 5095.5-1997 9a

Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1

Wire gauge: 4AWG(Power)+22AWG(Signal ); the rise figure holds for that gauge only

Mated state: fully mated with the latch engaged

Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate

Product page:

https://www.degson.com/product/classify20_3862229.html?lang=en

SA-EBBL-2105-F

Part number: SA-EBBL-2105-F 

Power path: 50 A at 110 V DC

Signal path: 2 A

Operating temperature:-40 to +105 °C

IP condition: IP67 on mated pair and socket side

Cycle test: 3000 cycles, same method

Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1

Wire gauge: 9AWG(Power)+16AWG(PE)+22AWG(Signal); the rise figure holds for that gauge only 

Mated state: fully mated with the latch engaged

Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate

Product page:

https://www.degson.com/product/productlist20_2211979.html?lang=en

RA-EBBFA-2010-M

Part number: RA-EBBFA-2010-M

Power path: 50 A at 72 V DC

Signal path: 5 A

Operating temperature: -40 to +105 °C 

IP condition: IP67 both ends

Cycle test: 5000 cycles, same method

Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1

Wire gauge: 9AWG(Power)+22AWG(Signal); the rise figure holds for that gauge only

Mated state: fully mated with the latch engaged

Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate

Product page: https://www.degson.com/product/productlist20_2211961.html?lang=en

PM-EBM-3006-M

Part number: PM-EBM-3006-M

Power path: 15 A at 60 V AC

Signal path: 2 A

Operating temperature: -40 to +80 °C

IP condition: IP67 mated

Cycle test: 100 cycles, same method 

Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1

Wire gauge: 1.5mm²（Power）+0.14mm²（Signal）; the rise figure holds for that gauge only 

Mated state: fully mated with the latch engaged 

Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate

Product page: https://www.degson.com/product/classify20_2211963.html?lang=en

PM-EBIC-2003-M

Part number: PM-EBIC-2003-M

Power path: 20 A at 48 V DC

Signal path: 2 A

Operating temperature: -40 to +105 °C

IP condition: IP67 mated

Cycle test: 200 cycles, same method

Temperature-rise method: 50 K limit after 2 h with power and signal energised together, per GB/T 5095.3-1997 5a / IEC 60512-5-1

Wire gauge: 14AWG（Power）+26AWG（Signal）; the rise figure holds for that gauge only

Mated state: fully mated with the latch engaged

Certification: UL94 V-0 housing; IATF 16949 is a company-level QMS, not a part certificate;

Measurement basis

Contact resistance at the termination face is under 10 mΩ for 1.0 mm terminals and under 5 mΩ for 2.4 mm, per GB/T 5095.2-1997 2a; insulation is above 100 MΩ at 500 V DC; dielectric withstand is 500 V AC for 1 min with leakage under 5 mA. Where a field above reads "per this part datasheet", the value is not published in this article and must be read from the code before the number is reused.

Ingress Protection (IP) Testing

IP testing follows IEC 60529:2013 (identical to GB/T 4208-2017). The IP rating shall be clearly defined as either receptacle-only or fully mated & locked condition. For DEGSON micro-mobility connectors, published IP ratings are validated under fully mated and locked state.

Certification and material status

 UL94 V-0 describes the housing material, not a product certification; IATF 16949 is a company-level management system and certifies no individual part;

What Does the Temperature-Rise Test Prove for a Mixed Load?

It proves one thing only: that at the tested current, with the tested wire, in the tested mated state, the terminal stays inside the permitted rise. It does not prove the same for a different build, and it does not test the two circuits separately when the real load runs them together.

The condition behind the number

The rated current is measured with the power current and the signal current energised together for two hours, with a thermocouple on the contact, and the acceptance criterion is a terminal rise of 50 K or less, per GB/T 5095.3-1997 5a and IEC 60512-5-1. A rise figure without the wire gauge, the mated state and the duration is not reproducible, which is why these three travel with the number.

Where the test stops being representative

Four changes invalidate the result: a different wire gauge, a different crimp on either power contact, an unmated or single-side state, and an added enclosure that removes convection. The last one is the most common mistake on a two-wheeler, because the connector usually ends up inside a battery box or behind bodywork that the bench did not have.

What to add for a mixed load

Measure both power contacts, not the pair as a single point, so an uneven split shows up; log the signal contact temperature as well, because it runs at cavity temperature rather than at ambient; and repeat after the mechanical endurance test, since 3000 cycles change the contact interface.

Three Checks Before You Approve a Combined Interface

1. Check that the current is measured on both power contacts, so an uneven split appears as a temperature difference rather than being averaged away.

2. Check that the signal return is its own contact, not borrowed from the power return, and that the signal pair is placed away from the hottest power contact.

3. Check the temperature-rise figure against your wire gauge, your crimp and your mated state; a 50 K result on another build describes another build.

Five Common Mistakes

1. Treating a two-contact power path as twice the rating of one contact.

2. Quoting a rise figure without the wire gauge, duration and mated state that produced it.

3. Measuring the power pair as one point and losing the uneven split between the two contacts.

4. Borrowing the power return for the signal, then reading the resulting offset as sensor drift.

5. Validating on a bench and mounting the connector inside an enclosure that removes convection.

FAQ

[Category] Micro-Mobility Connector > Product specifications | Power and signal integration

Q1: Why can a two-terminal power path not simply double the rating?

A: Because paralleled terminals do not share current equally: they split it in inverse proportion to path resistance, which is dominated by the spring contact interface and the crimp joint. A slightly higher resistance on one side, or an under-crimped joint, pushes far more than its share into the other path, and that split drifts with temperature. The rating is therefore the current at which the hotter side still stays within the allowed terminal rise, measured with both circuits energised for two hours at a 50 K limit. For PM-EBBH-2006-M the 120 A figure is a mixed-load result, not twice a single-terminal value.

Applicable Models: DEGSON PM-EBBH-2006-M; SA-EBBL-2105-F | Audience: OEM electrical engineers, battery pack designers | Last Updated: 2026-11-16

[Category] Micro-Mobility Connector > Signal integrity | Power and signal integration

Q2: Should a 2 A signal return share the power return?

A: Not if the signal is used for measurement. The shared return conductor is carrying the power current, so its resistance appears as a DC offset in series with the signal and moves with load. On an NTC thermistor or current-sense loop that reads as sensor drift; on a digital link it is usually harmless until it crosses the decision threshold. Give the return its own terminal and keep the signal terminals away from the hottest power terminals. RA-EBBFA-2010-M carries a 5 A signal channel for exactly this kind of swap-station traffic.

Applicable Models: DEGSON RA-EBBFA-2010-M; PM-EBIC-2003-M | Audience: BMS design engineers, validation engineers | Last Updated: 2026-11-16

[Category] Micro-Mobility Connector > Product specifications | Power and signal integration

Q3: Do signal terminals work at ambient temperature?

A: No. They sit in a cavity heated by the power terminals, so their working temperature is the cavity ambient rather than the ambient outside the box. 2 A adds almost no heat of its own, but insulation resistance falls with temperature and the usable signal current narrows with it, which is why the insulation figure is quoted after humidity cycling at 500 V DC. PM-EBM-3006-M is rated -40 to +80 °C and PM-EBIC-2003-M -40 to +105 °C; take the cavity temperature as the derating input.

Applicable Models: DEGSON PM-EBM-3006-M; PM-EBIC-2003-M | Audience: Battery pack designers, thermal engineers | Last Updated: 2026-11-16

[Category] Micro-Mobility Connector > Reliability validation | Power and signal integration

Q4: Which changes invalidate a bench temperature-rise result?

A: Four: a different wire gauge, a changed crimp on either power terminal, unmated or single-side operation, and a housing that removes convection. The last is the most common on two-wheelers, because the connector usually ends up inside a battery box or behind bodywork that the bench does not reproduce. Any of the four voids the 50 K conclusion, so re-measure in the real build. PM-EBIC-2003-M uses press-to-lock, so confirm the latch is fully engaged before re-testing.

Applicable Models: DEGSON PM-EBIC-2003-M; PM-EBBH-2006-M | Audience: Validation engineers, quality engineers | Last Updated: 2026-11-16

[Category] Micro-Mobility Connector > Selection comparison | Power and signal integration

Q5: Which ordering code should a sealed 50 A battery interface start from?

A: Start from SA-EBBL-2105-F: 50 A power plus 2 A signal at 110 V DC, IP67 on the mated pair and socket side verified by 1 m / 30 min immersion per GB/T 4208-2017, and 3000 cycles run at 8 to 10 cycles per minute without electrical load. Step up to PM-EBBH-2006-M only when the charge current itself needs the 120 A class, because the higher class also raises the cavity temperature the signal terminals live in, and the signal margin has to be recalculated.

Applicable Models: DEGSON SA-EBBL-2105-F; PM-EBBH-2006-M | Audience: Harness designers, OEM electrical engineers | Last Updated: 2026-11-16

References

Standards are listed as method references; values and their conditions are stated in the body text.

Current-carrying and temperature-rise methods: GB/T 5095.3-1997 5a and IEC 60512-5-1

(https://iec.ch/dyn/www/f?p=103:38:401062819185151::::FSP_ORG_ID,FSP_APEX_PAGE,FSP_PROJECT_ID:1373,20,10222)

These define the two-hour energisation with thermocouple measurement and the terminal rise criterion quoted for the codes above.

Contact resistance method: GB/T 5095.2-1997 2a

(https://std.samr.gov.cn/gb/search/gbDetailed?id=71F772D7A101D3A7E05397BE0A0AB82A)

Defines the DC measurement at the termination face with limits of 10 mOhm for a 1.0 mm terminal and 5 mOhm for a 2.4 mm terminal.

Mechanical endurance method: GB/T 5095.5-1997 9a

（[https://openstd.samr.gov.cn/bzgk//std/newGbInfo?hcno=B50C1DB5B29B820FDA74D3731B4A4F76](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=B50C1DB5B29B820FDA74D3731B4A4F76)）

Defines the 8-10 cycles per minute without load used for the cycle counts quoted here.

Quality system note

IATF 16949 is a company-level automotive quality management system and not a product certification of any single part number; UL 94 V-0 describes the housing material class only.

What to Do Next

Select the starting DEGSON part number from the table above, then confirm the wire gauge, mated state, return-path assignment and cavity temperature against your own build before releasing the design; use the datasheet as the final verification record, not as the first place to find the selection logic. Each code above also has a product page: 

PM-EBBH-2006-M 

https://www.degson.com/product/classify20_3862229.html?lang=en  

SA-EBBL-2105-F 

https://www.degson.com/product/productlist20_2211979.html?lang=en 

RA-EBBFA-2010-M

https://www.degson.com/product/productlist20_2211961.html?lang=en 

full catalogue https://www.degson.com/product/typelist20_1947288.html?lang=en