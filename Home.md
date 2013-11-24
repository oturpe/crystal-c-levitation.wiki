# Crystal C levitation machine

This is the project page for [Crystal C][crystalc] levitation machine. Project is still ongoing and this Wiki updated according to (mostly) needs of the project. When finished, this Wiki will stabilize and act as technical documentation of the machine.

[crystalc]:http://jasha.org

## Description

The levitation machine is responsible for hanging the levitating object in air. Levitation is to achieved by electromagnets. Magnets are to be positioned either below or above the levitating object.

For magnet-above configuration, levitation is achieved by feedback loop involving electromagnet creating the uplifting force and a sensor providing position input. This design requires the levitating object (or parts of it) to be either ferromagnetic or permanent magnets.

For magnet-below configuration, levitation is achieved by putting electromagnets in ring shape. Then varying push from different magnets could conceivably help prevent the levitating object from tipping over. It seems that some form of control is required even in this case. How such a design could be made to work is unknown.

This machine is built using the magnet-above configuration as it is known to work and seems to be easier to implement than magnet-below.

The object is described as follows (more details to be added later):

> Specially designed bottle made of crystal glass (app. 10x10cm big) with specially designed drug inside.

The machine will be controlled by a microcontroller. This is especially important for magnet-above configuration as it involves a feedback loop.

Additional magnets may be added for enabling some kind of movement for the object. Desirable characteristics of movement were described as follows:

> Shaking with power of what is inside

## Prior work

### Own

In 2012, a machine with similar properties was successfully constructed in magnet-above style. It was constructed with low-level and mostly recycled technology, i.e. without using a microcontroller. It could levitate a small object of dimensions approximately 1 cm × 1 cm × 1 cm weighing no more than a few grams. Air gap between lowest part of the machine and the object was about 2 cm. Levitation could last for hours uninterrupted without requiring any human action.

It is expected that the new machine performs better than the old one due to following reasons:

4. Using magnet-below configuration presumably allows supporting greater weight as it is not a sensitive control system.
1. Control in magnet-above will be implemented in software, presumably allowing more appropriate reactions to changes in position.
2. Power supply and usage will be designed more carefully, presumably allowing better utilization of electromagnet.
3. Experience from already building a working machine speeds up construction, leaving more time for experimentation and optimization.

### Others

Tesla Downunder has built and documented a [machine][tdu] capable of lifting things of weights attempted in this project using only magnet-above. It can be used as a reference for selecting part values.

[tdu]: http://tesladownunder.com/Magnetic%20levitation.htm#Magnetic%20Levitation%20Mk%20II

Different levitation projects collected by Hack N Mod [here][hacknmolev].

[hacknmodlev]:http://hacknmod.com/hack/how-to-controlled-levitation-using-magnets-microcontrollers/

## System description

The whole system consists of following subsystems: [[magnet-above]] and [[power supply]]. Note that there is only one microcontroller serving all components.
