# Crystal C levitation machine

## Index

Links to other pages in this wiki:

[[Parts]]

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

1. [[Levitating object]] whose _magnetic field strength_ is read by
2. [[Position sensor]], passing _position values_ to
3. [[Controller]], calculating desirable _duty cycle_ for
4. [[Switching circuit]], which controls _current_ through
5. [[Electromagnet]], which closes the loop by exerting _force_ on the levitating object

Supporting components include:

1. [[Power supply]]
2. [[Current limiter]] for easy adjustment of electromagnet pull (_optional?_)
3. The previous machine would not work without additional part called [[magic circuit]] added to the feedback loop. _TODO: Find out if the new plans require this component, find its standard name and find out what it does and how._
