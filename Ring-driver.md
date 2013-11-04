Ring driver is an optional part of [[magnet-below]] subsystem. It contains a power transistor for each magnet in [[electromagnet ring]] and control input for these transistors. Input can either come from microcontroller as a PWM signal or simple potentiometer or similar current limiter on transistor base. Purpose and construction are similar to [[switching circuit]] (part of [[magnet-above]] subsystem).

If microcontroller-generated input is used, it may happen that there are not enough PWM output pins (Arduino Duemilanove has only six). Possible solutions include:

1. Group magnets in the ring to 'sectors' and use a single input to drive all magnets in a sector.
2. Simulate PWN by switching a non-PWN output pin on and off programmatically. Precision and stability of this solution need to be determined and depend on timing imposed by the rest of the program.
