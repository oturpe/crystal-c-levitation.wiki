This part of [[magnet-above]] reacts to object position by sensing changes in magnetic field strength. These changes are caused by movement of magnet contained in the [[levitating object]]. The simple solution is to use a linear Hall effect sensor, probably available as a single component with few externals needed. 

To keep sensor close to permanent magnet in the levitating object, the best position for the sensor is right below the [[upper electromagnet]]. As magnet strength varies, this is a source of considerable interference to position signal. To counter this, two sensors are used, one above and one below the magnet. The difference between these signals is then caused by changes in levitating object's position. There is some [initial test data][initialtest] available on how well the two reading cancel each other. A more complese set of [position reading tests][fulltest] also contains info on this. Note that positioning of the two sensors is really delicate. Both should be placed right in the center of (hopefully symmetrical!) electromagnets core.

[initialtest]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/two_sensors.ods
[fulltest]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/field_strength.ods

It also seems that it would be desirable if the levitating object would have a quite strong magnet so that it would be the main influence for Hall effecet sensor readings.

Readings from the sensor component are fed to software, which may perform e.g. normalization of readings. At least when using SE49 sensor, voltage must be developed over e.g. 10 kΩ resistor. Otherwise voltage floats and reading are very inaccurate.

Voltage requirements may differ from other components, expected to be +5 V. This in fact makes things easier as the microcontroller also runs on 5 V, so output is compatible with microcontroller input.

As voltage changes are quite small and microcontroller ADC resolution is finite, it might be beneficial to do analog amplification of the signal first Using two sensors, the best solution would probably be to get the voltage difference between sensors with an opamp circuit. The circuit can be a simple voltage substractor or more advanced instrumentation amplifier depending on quality of sensor output. The same opamp circuit can then also do the amplification.

When deciding on the exact way to read position from sensor-developed voltage to microcontroller, the PWM frequency issue described in [[tradeoffs]] page must be taken into account. Current best understanding is to perform smoothing by reading sensor three times with 10 ms delays and averaging.