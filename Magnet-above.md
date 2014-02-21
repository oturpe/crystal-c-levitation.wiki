Magnet-above design is composed of the multiple parts, each possibly containing both software and hardware sub-components. This page describes the whole construction as a whole, with a schematic. Finally there is a part by part discussion.

## Feedback loop

The design in based in a feedback loop. This is the easiest and only way to exactly balance pull by electromagnet and gravity.

Feedback loop is as follows:

2. [Position sensor](#position-sensor), passing levitating object's _position values_ to
3. [Controller](#controller), calculating desirable _duty cycle_ for
4. [Switching circuit](#switching-circuit), which controls _current_ through
5. [Upper electromagnet](#upper-electromagnet), which closes the loop by exerting _force_ on
6. [Levitating object](#levitating-object) whose _magnetic field strength_ is read by position sensor, completing the loop.

Supporting components include:

1. Simple network of passive components called [magic circuit](#magic-circuit) added to the feedback loop. It has such funny name because at the time of construction, it was not known what it does, except that it reduces oscillation.

## Schematic

Here will be the schematic of the whole thing as soon as it exists.

### Switching circuit and upper electromagnet

Schematic for switching circuit and upper electromagnet.

**D1** - [SR560](http://www.eicsemi.com/datasheet/SR520_6.pdf)<br>
**Q1** - [PN2222A](http://www.fairchildsemi.com/ds/PN/PN2222A.pdf)<br>
**Q2** - [TIP41C](http://www.st.com/web/en/resource/technical/document/datasheet/CD00142950.pdf)<br>
**R2** - 4.7 kΩ<br>

![switching circuit schematic](https://raw.github.com/oturpe/crystal-c-levitation/master/resources/wiki/schematics/driver.jpg)

### <<< To be removed! >>>

_NOTE: Schematic below is out of date, has not been tested and probably does not work.

![magnet-above schematic](https://raw.github.com/oturpe/crystal-c-levitation/master/resources/wiki/schematics/magnet-above-feedback.jpg)

**L1** - Electromagnet<br>
**D1** - 1N4148<br>
**Q1** - PN2222A<br>
**Q2** - TIP41C<br>
**R1** - 10 kΩ(?)<br>
**R2** - 1 Ω / 10 W<br>
**C1** - 10 nF(?)<br>

**U1** - SS49E<br>
**R3** - 10 kΩ(?)<br>
**U2** - LM324<br>
**R4** - 100 kΩ(?)<br>
**R5** - 150 kΩ(?)<br>

## Parts

Here are detailed discussions of each part.

### Position sensor

This part reacts to object position by sensing changes in magnetic field strength. These changes are caused by movement of magnet contained in the [levitating object](#levitating-object). The simple solution is to use a linear Hall effect sensor,  a single component that nees few externals. 

To keep sensor close to permanent magnet in the levitating object, the best position for the sensor is right below the [upper electromagnet](#upper-electromagnet). 

At least when using SS49E sensor, voltage must be developed over e.g. 10 kΩ resistor. Otherwise voltage floats and reading are very inaccurate.

Voltage requirements may differ from other components, being +5 V. This in fact makes things easier as the microcontroller also runs on 5 V, so output is compatible with microcontroller input.

When deciding on the exact way to read position from sensor-developed voltage to microcontroller, the PWM frequency issue described in [[tradeoffs]] page had to be taken into account. Solution is to perform smoothing by reading sensor five times with 10 ms delays and using the rolling average.

### Controller

A software-only component responsible for collecting position readings and determining the best amount of pull to extorted on [levitating object](#levitating-object). These values are output as duty cycle values, i.e. a 8-bit value (0..255) representing the pull to be used.

In initial design, this component was planned as PID controller. Currently, it is a simple position controller. Some experimentation was done on adding integration, but results were disappointing.

As tuning of the controller is not trivial and dependent on levitating object and such, it has interface with two potentiometers. They affect position of levitating object and coefficient of P-controller, to be tuned to achieve the best levitation for conditions.

### Switching circuit

Translates duty cycle values to current variation. Consists of microcontroller output driving a Darlington pair of bipolar NPN transistors, each capable of controlling successively larger currents until required amperage is reached. Two discrete transistors are used, but an integrated power Darlington component could be used as well.

Microcontroller output is pulse width modulated. As described [[tradeoffs]] page, the frequency was finally selected to be 244 Hz, despite tests in tradeoffs section indicate higher values.

Although most power seems to be dissipated in the [upper electromagnet](#upper-electromagnet) coil, to ensure safe operation for extended periods of time the power transistor is connected to a heat sink. For extra dissipation, the sink is ventilated with a fan.

4,7 kΩ resistor is placed in series with microcontroller output to limit current drain as a common-emitter transistor switch will happily drain as much base current as is supplied.

### Upper electromagnet

Upper electromagnet creates the force lifting [levitating object](#levitating-object).

Electromagnets can be acquired factory-made, but as determining good values was difficult, the decision was to build one. This was by far the most time-consuming part of the project. Electrical characteristics of this component were quite difficult to find out and understand, resulting in large amount of experimentation.

In addition to electromagnet coil itself, a flyback diode is required to handle voltage surges caused when power is switched off (by disconnecting [[power supply]] or by the [switching circuit](#switching-circuit)). The diode has to be capable of letting the 3 A current of the electromagnet through. Some sources also say that a power resistor helps to dissipate currents when switching, but this application works well without it.

As power dissipation in the electromagnet may get quite high (Tesla Downunder quotes 240 W!), cooling is needed.

Measurements and material of electromagnet core have effect on strength achievable. Lamination is supposed to reduce eddy currents and thus reduce losses. It remains unknown how big a difference that would cause in this application. Probably high frequency PWM control causes at least some amount of eddy currents. In the end, core used was an iron rod without laminations, mainly due to availability of materials.

Another possible problem is core saturation. Some [test results][sattest] seem to indicate that saturation was indeed occurring with some magnets used, leading to adoption of larger cores.

[sattest]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/field_strength.ods

After [many experiments][magnets] the resulting magnet was as follows:

<table>
  <tr>
    <th>Attribute</th>
    <th>Value</th>
  </tr>
  <tr>
    <td>Wire diameter</td>
    <td>1,0 mm</td>
  </tr>
  <tr>
    <td>Resistance</td>
    <td>8,1 Ω</td>
  </tr>
  <tr>
    <td>Turns</td>
    <td>2540</td>
  </tr>
  <tr>
    <td>Core material</td>
    <td>some kind of iron</td>
  </tr>
  <tr>
    <td>Core diameter</td>
    <td>10 mm</td>
  </tr>
  <tr>
    <td>Inductance</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Notes</td>
    <td>Core position adjustable</td>
  </tr>
</table>

[magnets]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/magnets.ods

### Levitating object

Levitating object can be anything that is not too heavy, is symmetrical enough and has a permanent magnet on top. Some shapes seem to behave better than others, but no clear rule was found. The piece in exhibition is a long, thing glass vial topped by a stack of permanent magnets weighing about 250 g with the liquid inside.

As a passive addition to feedback system, the bottom of the object can also contain permanent magnets. In this case, if there is a mass of copper below the magnet, they will inhibit object's movement downwards, thus adding to stability of system. It also seems that this kind of arrangement help to kill oscillations that easily develop in the system. Copper should not be more than a few centimeters away from the magnets it is stalling. More is better than less - at least hundreds of grams should probably be used.

### Magic circuit

_TODO!_
