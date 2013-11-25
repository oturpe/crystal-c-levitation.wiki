Translates duty cycle values to current variation in [[magnet-above]] subsystem. Consists of microcontroller output driving a Darlington pair of bipolar NPN transistors, each capable of controlling successively larger currents until required amperage is reached. Two discrete transistors are used, but an integrated power Darlington component could be used as well.

Microcontroller output is pulse width modulated. As electromagnet is primarily inductive load, PWM frequency has to be low enough to give time for coil current rise and fall. However, as length of single PWM cycle is the fastest response time of the system, there is a trade-off. Default 65000 or 32500 Hz is probably too much. Correct value is to found experimentally, probably in range of hundreds of Hz.

Another (and maybe more important) trade-off related to lowering PWM frequency is [[position sensor]] pickup. Lower PWM frequency increases the chance that the values read by the sensor are affected by the phase of PWM during the time reading is taken. See relevant section in [[tradeoffs]] page for details.

Although most power seems to be dissipated in the [[upper electromagnet]] coil, for safety it is best to connect the power transistor to some kind of heat sink. Resistor (1 kΩ ... 10 kΩ) should be placed in series with microcontroller output to limit current drain as a common-emitter transistor switch will happily drain as much base current as is supplied.

## Schematic

Schematic for switching circuit.

**D1** - [SR560](http://www.eicsemi.com/datasheet/SR520_6.pdf)<br>
**Q1** - [PN2222A](http://www.fairchildsemi.com/ds/PN/PN2222A.pdf)<br>
**Q2** - [TIP41C](http://www.st.com/web/en/resource/technical/document/datasheet/CD00142950.pdf)<br>
**R2** - 4.7 kΩ<br>

![switching circuit schematic](https://raw.github.com/oturpe/crystal-c-levitation/master/resources/wiki/schematics/driver.jpg)
