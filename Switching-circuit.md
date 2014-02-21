Translates duty cycle values to current variation in [[magnet-above]] subsystem. Consists of microcontroller output driving a Darlington pair of bipolar NPN transistors, each capable of controlling successively larger currents until required amperage is reached. Two discrete transistors are used, but an integrated power Darlington component could be used as well.

Microcontroller output is pulse width modulated. As described [[tradeoffs]] page, the frequency was finally selected to be 244 Hz, despite tests in tradeoffs section indicate higher values.

Although most power seems to be dissipated in the [[upper electromagnet]] coil, to ensure safe operation for extended periods of time the power transistor is connected to a heat sink. For extra dissipation, the sink is ventilated with a fan.

4,7 kΩ resistor is placed in series with microcontroller output to limit current drain as a common-emitter transistor switch will happily drain as much base current as is supplied.

## Schematic

Schematic for switching circuit.

**D1** - [SR560](http://www.eicsemi.com/datasheet/SR520_6.pdf)<br>
**Q1** - [PN2222A](http://www.fairchildsemi.com/ds/PN/PN2222A.pdf)<br>
**Q2** - [TIP41C](http://www.st.com/web/en/resource/technical/document/datasheet/CD00142950.pdf)<br>
**R2** - 4.7 kΩ<br>

![switching circuit schematic](https://raw.github.com/oturpe/crystal-c-levitation/master/resources/wiki/schematics/driver.jpg)
