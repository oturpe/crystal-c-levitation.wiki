# Crystal C levitation machine

## Index

Links to other pages in this wiki:

[[Parts list]]

## Description

The levitation machine is responsible for hanging the levitating object in air. Levitation is to achieved by feedback loop involving electromagnet creating the uplifting force and magnetic field sensor providing position input. This design requires the levitating object (or part of it) to be magnetic. The usual design for this kind of machine puts the levitating object hanging below the machine as this is easier to balance than the opposite orientation of sustaining the object above the machine.

The object is described as follows (more details to be added later):

> Specially designed bottle made of crystal glass (app. 10x10cm big) with specially designed drug inside.

The machine will be built around microcontroller, probably an Arduino board.

## Prior work

In 2012, a machine with similar properties was successfully constructed. It was constructed with low-level and mostly recycled technology, i.e. without using a microcontroller. It could levitate a small object of dimensions approximately 1 cm × 1 cm × 1 cm weighing no more than a few grams. Air gap between lowest part of the machine and the object was about 2 cm. Levitation could last for hours uninterrupted without requiring any human action.

_TODO: Add links to web sites that were referenced while this first machine was built._

It is expected that the new machine performs better than the old one due to following reasons:

1. Control will be implemented in software, presumably allowing more appropriate reactions to changes in position.
2. Power supply and usage will be designed more carefully, presumably allowing better utilization of electromagnet.
3. Experience from already building a working machine speeds up construction, leaving more time for experimentation and optimization.

## System description

The whole machine is composed of the multiple parts, each possibly containing both software and hardware sub-components. They can be divided into the main feedback loop and supporting parts. Below, components are first named and then described.

Feedback loop is as follows:

1. **Levitating object** whose _magnetic field strength_ is read by
2. **Position sensor**, passing _position values_ to
3. **Controller**, calculating desirable _duty cycle_ for
4. **Switching circuit**, which controls _current_ through
5. **Electromagnet**, which closes the loop by exerting _force_ on the levitating object

Supporting components include:

1. **Power source**
2. The previous machine would not work without additional part called **magic circuit** added to the feedback loop. _TODO: Find out if the new plans require this component, find its standard name and find out what it does and how._

### The levitating object

As the levitation machine exists to levitate this object, its characteristics are mostly defined externally. The only known requirement is that is must be reactive to magnetic field. Probably the best way to achieve this is to put a permanent magnet in.

Capabilities of the levitation machine also put limits to weight and size of this object. What is achievable is not yet knows.

### Position sensor

This component reacts to object position by sensing changes in magnetic field strength. These changes are caused by movement of magnet contained in the object. The simple solution is to use a Hall effect sensor, probably available as a single component with no externals needed.

Readings from the sensor component are fed to software, which may perform e.g. normalization of readings.

Voltage requirements may differ from other components, expected to be +5 V.

Sensor is subject to interference by at least the electromagnet, whose strength also varies. This has to be taken into account in construction. It seems that it would be desirable if the levitating object would have a quite strong magnet so that it would be the main influence.

### Controller

A software-only components responsible for collecting position readings and determining the best amount of pull to extorted on the levitating object. These values are output as duty cycle values, i.e. a relative value within interval (0...1) representing fraction of maximal pull to be exerted.

This software component has not yet been designed, but it will probably be a PID controller or some variant of them.

### Switching circuit

Translates duty cycle values to current variation. Consists of microcontroller output driving a sequence of (probably two) transistors, each capable of controlling successively larger currents until required amperage is reached.

Transistors probably require heat sinks and some external resistors.

### Electromagnet

Electromagnet creates the force lifting the levitating object. It is either self-build by wrapping copper wire around ferrous core or acquired ready-made. Electrical characteristics of this component seem to be the most difficult to find out and understand, putting large weight to experimentation. This supports the idea of having various types of wire and ferrous rods available and constructing different versions.

In addition to electromagnet itself, at least a flyback diode is required to handle voltage surges caused when power is switched off (by disconnecting power supply or by the switching circuit). Some sources also say that a power resistor helps to dissipate currents when switching, but whether it is really needed has not yet been determined.

### Power source

Supplies power for other parts. The main problem here is that different components have very different requirements. The big user is electromagnet, probably to be driven from 12 V. If so, the same voltage can feed Arduino microcontroller board, which in turn output 5 V for components with possible lower requirements.

Required amperage remains to be determined. The previous machine operated properly only with power sources with amperage of more than 4 A. It remains to be seen if such high values are required for this one, too. One idea is to add some kind of current limiter to the electromagnet to prevent it from reaching such high currents even in exceptional situations. That kind of circuit has earlier proved useful in solving power supply problems related to stepper motors, which are basically many electromagnets in a ring.

### Magic circuit

TODO