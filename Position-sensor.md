This part of [[magnet-above]] reacts to object position by sensing changes in magnetic field strength. These changes are caused by movement of magnet contained in the [[levitating object]]. The simple solution is to use a linear Hall effect sensor, probably available as a single component with few externals needed. 

Readings from the sensor component are fed to software, which may perform e.g. normalization of readings. At least when using SE49 sensor, voltage must be developed over e.g. 10 kΩ resistor. Otherwise voltage floats and reading are very inaccurate.

Voltage requirements may differ from other components, expected to be +5 V. This in fact makes things easier as the microcontroller also runs on 5 V, so output is compatible with microcontroller input.

Prescaling by e.g. opamp noninverting amplifier circuit may be required.

To keep sensor close to permanent magnet in the levitating object, the best position for the sensor is right below the [[upper electromagnet]]. As magnet strength varies, this is a source of considerable interference to position signal.. This has to be taken into account in construction. It seems that it would be desirable if the levitating object would have a quite strong magnet so that it would be the main influence. Some designs also try to cancel interference by the electromagnet by using two Hall effect sensors, one above and one below the magnet and use the difference as input to next stages. This approach may be followed in this project also if needed.

When deciding on the exact way to read position from sensor-developed voltage to microcontroller, the PWM frequency issue described in [[tradeoffs]] page must be taken into account.