A mostly software component of [[magnet-above]] responsible for collecting position readings and determining the best amount of pull to extorted on [[levitating object]]. These values are output as duty cycle values, i.e. a 8-bit value (0..255) representing the pull to be used.

In initial design, this component was planned as PID controller. Currently, it is a simple position controller. Some experimentation was done on adding integration, but results were disappointing.

As tuning of the controller is not trivial and dependent on levitating object and such, it has interface with two potentiometers. They affect position of levitating object and coefficient of P-controller, to be tuned to achieve the best levitation for conditions.

## Schematic

TODO