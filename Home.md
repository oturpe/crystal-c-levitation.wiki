# Crystal C levitation machine

This is the project page for [Jaša][jasa]'s [Crystal C][crystalc] project's levitation machine. Levitation machine was constructed in November 2013 and diplayed first in February 2014 in [Tobačna 001][t001] and later in New York edition of Crystal C.

[crystalc]:http://www.crystal-c.org/
[jasa]: http://jasha.org/
[t0001]: http://www.mgml.si/kulturni-center-tobacna-001/

This wiki was used for taking notes during the project. Now it serves as technical and historical documentation.

## Description

The levitation machine is responsible for hanging the levitating object in air. Force required for levitation is created by an electromagnet. The magnet is positioned above the levitating object. Operation is based on a feedback loop involving the electromagnet to create the force and a sensor to provide position input. Stability in directions perpendicular to the axis is automatically conferred by hanging-in-a-string nature of the scheme.

The design requires the levitating object (or parts of it) to be either ferromagnetic or permanent magnets. It was chosen it is known to work and seems to be easier to implement than the other option of placing electromagnets below the levitating object (see [Unimplemented ideas](#unimplemented-ideas)).

The object was initially described as follows:

> Specially designed bottle made of crystal glass (app. 10x10cm big) with specially designed drug inside.

The final levitating object was actually tall, thin glass vial filled with the Crystal C elixir.


The machine is controlled by an [Arduino][arduino] microcontroller.

[arduino]: http://arduino.cc/

## System description

The whole system consists of following subsystems: [[magnet-above]] and [[power supply]]. Note that there is only one microcontroller serving all components.

*TODO: Describe ventilation, lights and other externalities.*

## Prior work

### Own

In 2012, a machine with similar properties and retroactively named as [version 1](version-numbering#1) of this project was successfully constructed using similar design. It was constructed with low-level and mostly recycled technology, i.e. without using a microcontroller. It could levitate a small object of dimensions approximately 1 cm × 1 cm × 1 cm weighing no more than a few grams. Air gap between lowest part of the machine and the object was about 2 cm. Levitation could last for hours uninterrupted without requiring any human action.

It was expected that the new machine performs better than the old one due to following reasons:

1. Control in magnet-above will be implemented in software, presumably allowing more appropriate reactions to changes in position.
2. Power supply and usage will be designed more carefully, presumably allowing better utilization of electromagnet.
3. Experience from already building a working machine speeds up construction, leaving more time for experimentation and optimization.

### Others

Tesla Downunder has built and documented a [machine][tdu] capable of lifting things of weights attempted in this project using only magnet-above. It can be used as a reference for selecting part values.

[tdu]: http://tesladownunder.com/Magnetic%20levitation.htm#Magnetic%20Levitation%20Mk%20II

Different levitation projects collected by Hack N Mod [here][hacknmodlev].

[hacknmodlev]:http://hacknmod.com/hack/how-to-controlled-levitation-using-magnets-microcontrollers/

## Unimplemented ideas

In the beginning of the project there were some ideas that did not make it to the final machine. These are listed below with a short discussion of related problems.

### Magnet below

For magnet-below configuration, levitation is achieved by putting electromagnets in ring shape. Then varying push from different magnets could conceivably help prevent the levitating object from tipping over. It seems that some form of control is required even in this case. [Earnshaw's theorem][earnshaw] even mathematically rules out many passive configurations.

[earnshaw]: http://en.wikipedia.org/wiki/Earnshaw%27s_theorem

Such design was attempted in the initial phases of the project, but abandoned because risk of trying to create control system for it was deemed too high relative to available time. The [old wiki page](magnet-below) for it still remains.

### Shaker

In the planning phase, visible movement of the object was put forth as desirable characteristic of the final piece. The plan was to add additional electromagnets to create the movement. Desired type of movement were described as follows:

> Shaking with power of what is inside

This plan was never put into effect, mainly because getting even the basic construction consumed all the planned time for the project. There were also a concern that intentionally subjecting the levitating object would make it less stable, thus more prone to fall.

To some degree, the movement is present in final product in the form of somewhat unpredictable oscillation the levitating object experiences when in the machine. 
