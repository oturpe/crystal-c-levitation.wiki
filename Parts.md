This page lists required components and rationale for their choice.

## Listing

The below list contains components that were used to construct the machine. Below there is a rationale section, written during initial design phase and discussing options. It is quite heavily behind the time and of little interest, but retained for historical documentation.

Parts in this list represent actual components used in the project, sometimes different from what is listed in rationale below. Differences are the result of availability of components, search for quick delivery times and revising design.

Note that list only includes parts that are part of the electronics. Encasing and other construction work requires more parts. Especially the electromagnet is difficult to build.

1. 1x [SS49E](http://sensing.honeywell.com/honeywell-sensing-ss39et-ss49e-ss59et-product-sheet-005850-3-en.pdf) Hall effect sensor
2. 1x [PN2222A](http://www.fairchildsemi.com/ds/PN/PN2222A.pdf) transistor
3. 1x [TIP41C](http://www.st.com/web/en/resource/technical/document/datasheet/CD00142950.pdf) transistor
4. 1x heat sink for TO-220
5. 1x [LM324](http://www.ti.com/lit/ds/symlink/lm324.pdf) opamp
6. 1x [RS-150-24](http://www.meanwell.com/search/RS-150/RS-150-spec.pdf) power supply
7. 1x [SR560](http://pdf.datasheetcatalog.com/datasheet/bytes/SR530.pdf) diode

And following generic components in additions:

* A range of resistors from 1 kOhm to 1 MOhm
* A range capacitors with values from 1 nF to 10 uF
* More than one 1N4148 diode (or similar)

_NOTE: Parts for electromagnet construction are missing._

## Rationale 

Arguments for choices of parts by system component. To simplify getting the parts, [Mouser](http://mouser.com) catalogue was used when selecting parts, so that everything can be ordered from one place.

### Position sensor

By top-level design, position sensing is done by magnetic field sensor. Previous machine used a linear Hall effect sensor and it worked OK, so it is sensible to use the same approach. Key word here is linear, Hall effect switches are not good for this application.

There are many different linear Hall effect sensors available. Going through their datasheets it seems that the best practice is quite stabilized and most of them operate similarly. Thus, exact choice of the component is probably not important.

The main differences between sensors are supply voltage, temperature coefficients, maximum allowable magnetic field strength and sensitivity. List of suggested component below, followed by analysis of each of the parameters.

#### Suggested components

1. *SS49E* - Advocates slightly higher magnetic field values than others. Low sensitivity.
2. *SS495* and *SS496* - Sibling components quite representative of the whole offering, with different sensitivities.
3. *AD22151* - High-end sensor with adjustable temperature coefficient. 
4. *TS324CD* - Just a quad opamp. This component needs one of the four channels.

#### Supply voltage

For this application, anything with supply voltage from 5 V is ok. This only leaves out some parts expecting 3 V supply. These are usually surface mounted anyway and thus (for our working habits and tools) harder to work with.

If microcontroller and sensor end up using different voltages, there may be need to do an analogue voltage conversion between sensor output and microcontroller input. This is a simple noninverting amplifier application, realizable with any operational amplifier.

#### Temperature coefficient

Temperature coefficient seems to be complicated issue and is sometimes explained in somewhat fuzzy way in datasheets. This is unfortunate as the previous machine apparently suffered from instability when the room temperature was high. Some datasheets claim that the part has some kind of internal automatic compensation, a few advanced models have separate pins that can be used to configure response.

Suggested way forward is to begin with the simple parts and, in case of problems, have a compensated part ready at hand.

#### Maximum allowable magnetic field strength

Looking at the datasheets, it seems that this issue is minor. Many do not even give any value. It seems that this characteristic is usually not the limiting factor.

Suggested approach is to select parts without paying too much attention to this parameter, but have one spare component ready at hand that has an exceptionally high value.

#### Sensitivity

Sensitivity varies between different sensors from 1.4 mV/G to 3.3 mV/G. This value has direct effect on the operation: too high value might mean that sensor reading reaches a minumum or maximum value at positions where the rest of the system could still react if it only got meaningful sensor readings. On the other hand, a low values means that granularity of position information is low and thus any reaction to position is less precise.

It is unknown what is the optimal sensitivity for this application, thus it makes sense to have different options available. 

### Controller

Software only, no parts related to this component.

### Switching circuit

The switching circuit is relatively simple part of the system, requiring only typical transistor application. Frequencies, voltages and amperage are all well within usual application conditions, so any standard parts can be used. The greatest concern is to amplify microcontroller output current (~ 20 mA) to value high enough to drive the electromagnet.

Power transistor probably needs cooling, so a heat sink is required, too. Can be anything as long as it is suitable for encasing of the power transistor.

#### Suggested components

1. *PN2222* - Small signal transistor capable of unusually high collector current.
2. *D44H8* - Power transistor with 10 A collector current and good current multiplication.
3. *530613B00000G* - A heat sink for TO-220 encasing used for D44H8.

### Electromagnet

Electromagnets seem somewhat difficult to find on the Internet and their specifications are unclear. So it is maybe better to create our own from a steel bolt and coil wire.

The electromagnet needs a flyback diode. It can be totally ordinary, but needs to have quite high current rating.

#### Suggested components

1. *1N4148* - Flyback diode

### Magic circuit

This part is assembled of resistors, capacitors and operational amplifiers. Resistors and capacitors come from generic components, operational amplifiers. Opamps' only function is to amplify the signal to counter attenuation from other parts of magic circuit, so basically any model do. Note that this function may possibly be combined with amplification needed in position sensor, either by using two channels of the same opamp IC or by even doing both at the same time using only one channel.

#### Suggested parts

1. *TS324CD* - Just a quad opamp. This application needs one channel.

### Power supply

The previous machine had problems with power source being too weak. Use a powerful one this time. Proper operating voltage for electromagnet is 12 V and Arduino can handle that too. Electromagnets required amperage is not known, but to be on the safe side 5 A is assumed.

#### Suggested parts

1. *RS-75-12* - Switching 12 V power supply giving up to 6 A (72 W).

### Current limiter

This plan in based on the software option. Then, only required component is the current sense resistor. Requirements are that is should have clearly less resistance than the electromagnet and be able to dissipate heat generated.

Assuming maximum continuous current of 2.5 A and resistor value of 0.5 Ohm, P=RI² gives limit of P>3.125 W.

#### Suggested parts

1. *CP0010R5000KB14* - 500 mOhm 10 W current sense resistor