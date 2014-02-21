Magnet-above design is composed of the multiple parts, each possibly containing both software and hardware sub-components.

## Feedback loop

The design in based in a feedback loop. This is the easiest and only way to exactly balance pull by electromagnet and gravity.

Feedback loop is as follows:

2. [[Position sensor]], passing levitating object's _position values_ to
3. [[Controller]], calculating desirable _duty cycle_ for
4. [[Switching circuit]], which controls _current_ through
5. [[Upper electromagnet]], which closes the loop by exerting _force_ on
1. [[Levitating object]] whose _magnetic field strength_ is read by

Supporting components include:

1. Simple network of passive components called [[magic circuit]] added to the feedback loop. It has such funny name because at the time of construction, it was not known what it does, except that it reduces oscillation.

## Schematic

_NOTE: This schematic is out of date, has not been tested and probably does not work.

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
