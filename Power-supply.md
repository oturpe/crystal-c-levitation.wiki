Supplies power for other parts. The main problem here is that different components have very different requirements. The big user is the [[upper electromagnet]], which was after much experimentation found to require 24 V/3 A, provided by a switching mode power supply [RS-150-24].

[RS-150-24]: http://www.meanwell.com/search/RS-150/RS-150-spec.pdf

As Arduino cannot be powered from such source, an additional 12 V supply is needed. It was converted from wall-wart DC adapter found lying around was added. This was also useful for powering the ventilating fans.

Some components require 5 V. This is provided by a pin on Arduino board, which output the same regulated 5 V that goes into microcontroller.

One idea was to add some kind of current limiter to the electromagnet to prevent it from reaching such high currents even in exceptional situations. That kind of circuit has earlier proved useful in solving power supply problems related to stepper motors, which are basically many electromagnets in a ring. In the end it was discovered that as long as the power supply is rated for maximal electromagnet pull, no limiters are needed.
