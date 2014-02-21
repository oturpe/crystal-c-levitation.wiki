This part of [[magnet-above]] reacts to object position by sensing changes in magnetic field strength. These changes are caused by movement of magnet contained in the [[levitating object]]. The simple solution is to use a linear Hall effect sensor, probably available as a single component with few externals needed. 

To keep sensor close to permanent magnet in the levitating object, the best position for the sensor is right below the [[upper electromagnet]]. 

At least when using SS49E sensor, voltage must be developed over e.g. 10 kΩ resistor. Otherwise voltage floats and reading are very inaccurate.

Voltage requirements may differ from other components, expected to be +5 V. This in fact makes things easier as the microcontroller also runs on 5 V, so output is compatible with microcontroller input.

When deciding on the exact way to read position from sensor-developed voltage to microcontroller, the PWM frequency issue described in [[tradeoffs]] page must be taken into account. Solution is to perform smoothing by reading sensor five times with 10 ms delays and using the rolling average.

## Two sensors

_Note: This idea was abandoned as not performing well. Is retained here as additional, historical information._

Strength of magnetic field generted by the electromagnet varies, which is a source of considerable interference to position signal. To counter this, two sensors are used, one above and one below the magnet. The difference between these signals is then caused by changes in levitating object's position. This difference is calculated by opamp acting as voltage subtractor. At the same time, signal is amplified so that microcontroller analog-to-digital conversion resolution is better used.

Note that positioning of the two sensors is really delicate. Both should be placed right in the center of (hopefully symmetrical!) electromagnets core. It also seems that it would be desirable if the levitating object would have a quite strong magnet so that it would be the main influence for Hall effect sensor readings.

### Test data

1. There is some [initial test data][initialtest] available on how well the readings from two sensors cancel each other.
2. A more complete set of [position reading tests][fulltest] also contains info on this.

[initialtest]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/two_sensors.ods
[fulltest]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/field_strength.ods

### Schematic

_Note:This schematic is for two-sensor version. It did not function well and probably the readings should be subtracted using more precise method like [instrumentation amplifier][ia].

[ia]: http://en.wikipedia.org/wiki/Instrumentation_amplifier

![Position sensor schematic](https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/schematics/sensor.jpg)

**Sensor_top**, **Sensor_bottom** - [SS49E](http://sensing.honeywell.com/honeywell-sensing-ss39et-ss49e-ss59et-product-sheet-005850-3-en.pdf)<br>
**LM324** - [LM324](http://www.ti.com/lit/ds/symlink/lm324.pdf)