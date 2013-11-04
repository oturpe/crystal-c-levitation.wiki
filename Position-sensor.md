This part of [[magnet-above]] reacts to object position by sensing changes in magnetic field strength. These changes are caused by movement of magnet contained in the [[levitating object]]. The simple solution is to use a linear Hall effect sensor, probably available as a single component with no externals needed.

Readings from the sensor component are fed to software, which may perform e.g. normalization of readings.

Voltage requirements may differ from other components, expected to be +5 V. If this substantially differs from scale expected by microcontroller analog inputs, prescaling by e.g. opamp noninverting amplifier circuit may be required.

Sensor is subject to notable interference by at least the [[upper electromagnet]], whose strength also varies. This has to be taken into account in construction. It seems that it would be desirable if the levitating object would have a quite strong magnet so that it would be the main influence.

