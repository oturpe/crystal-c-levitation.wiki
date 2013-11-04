Magnet-above subsystem is composed of the multiple parts, each possibly containing both software and hardware sub-components. Complexity of the circuit depends on whether magnet-above is responsible for actually levitating the whole object or if it is just a supporting component supporting some of the weight and enabling movement.

## Feedback loop

In case magnet above is actually responsible for keeping the object levitating, it must have a feedback loop. This is the easiest and only way to exactly balance pull by electromagnet with gravity.

Feedback loop is as follows:

2. [[Position sensor]], passing levitating object's _position values_ to
3. [[Controller]], calculating desirable _duty cycle_ for
4. [[Switching circuit]], which controls _current_ through
5. [[Upper electromagnet]], which closes the loop by exerting _force_ on
1. [[Levitating object]] whose _magnetic field strength_ is read by

Supporting components include:

1. [[Power supply]]
2. [[Current limiter]] for easy adjustment of electromagnet pull (_optional?_)
3. The previous machine would not work without additional part called [[magic circuit]] added to the feedback loop. _TODO: Find out if the new plans require this component, find its standard name and find out what it does and how._

## Open loop

In open loop desing, magnet-above can carry some of the weight of [[levitating object]] but depends on [[magnet-below]] doing the actual balancing. Part differences from feedback loop variant are as follows:

1. Position sensor is optional as there is no need for careful control of electromagnet pull. The sensor can still be used as safety to implement e.g. cutting of current to electromagnet completely in case levitating object gets too close. It seems that it is not too difficult to develop a system where levitating object keeps its distance even without safety, though.
2. [[Controller]] is really not needed. A similar component can be used to limit current to electromagnet and make movement of levitating object possible.
3. [[Current limiter]] is not needed as any possible need is covered by the simplified controller mentioned in previous item.
4. [[Magic circuit]] is not needed.

In general, creating a working open loop is much easier than a feedback loop.

## Schematic

Following schematic is good for feedback loop version.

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
