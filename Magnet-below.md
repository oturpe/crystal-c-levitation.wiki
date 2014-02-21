_Note: Magnet-below is an abandoned design. This information is only retained for documenting the history of the project._

Magnet-below subsystem consists of a ring of electromagnets that strives to create a magnetic field that supports [[levitating object]] in air due to permanent magnets attached to it. 

A single electromagnet directly below the object will not do. Such arrangement, even though capable of 
generating push away from ground, is not stable: At slightest deviation from the stable position, the levitating object would feel torque *away* from the stable position, eventually (and quickly!) tipping it over. In particular, this reverses the order of magnetic poles in the object. Then it would be attracted to the electromagnet and crash down.

Problems of single magnet as described above can be hopefully avoided by using a ring. Then. each magnet in the ring contributes some push for the object levitating in the center of the ring. They also provide stability, for if the object's stable position is disturbed, one side of it moves nearer to magnets at that side, whereas in the opposite side distance to electromagnets increase. This creates a torque that pushes the object back to stable position.

Anyhow, it seems that this kind of arrangement is not stable. 

## Part listing

Parts of this subsystem are as follows:

1. [Electromagnet ring](#electromagnet-ring) both pushes the levitating object away from ground and stabilizes its axis.
2. (*Optional*) [Ring driver](#ring-driver) controls the current in ring electromagnets.

## Parts

### Electromagnet ring

A group of electromagnets that forms the heart of magnet-below subsystem. Ideally, they are all identical to each other and there are many of them. Experimentation is needed to determine the best amount, though it seems that for a ring of reasonable size (~7 cm in diameter) 8-10 would be a good amount. Of course, correct size of the ring depends on the object also and is subject to experiments.

Construction of magnets is similar to what is described for [[upper electromagnet]]. For good sizing, experimentation is needed. It seems that to levitate bigger objects or to levitate object of known size higher, magnets can be simply made bigger or fed more current (within limits of their maximum power rating, of course).

For adapting to differences between magnets, for limiting current and for creating movement, [ring driver](#ring-driver) can be used to drive the ring magnets. If it is omitted, each magnet in the ring is simply connected to power supply.

### Ring driver

Optional part of magnet-below. It contains a power transistor for each magnet in [[electromagnet ring]] and control input for these transistors. Input can either come from microcontroller as a PWM signal or simple potentiometer or similar current limiter on transistor base. Purpose and construction are similar to [[switching circuit]], a part of [[magnet-above]] design.

If microcontroller-generated input is used, it may happen that there are not enough PWM output pins (Arduino Duemilanove has only six). Possible solutions include:

1. Group magnets in the ring to 'sectors' and use a single input to drive all magnets in a sector.
2. Simulate PWN by switching a non-PWN output pin on and off programmatically. Precision and stability of this solution need to be determined and depend on timing imposed by the rest of the program.

##  Schematic

Schematic for driver circuit of one electromagnet.

**D1** - [SR560](http://www.eicsemi.com/datasheet/SR520_6.pdf)<br>
**Q1** - [PN2222A](http://www.fairchildsemi.com/ds/PN/PN2222A.pdf)<br>
**Q2** - [TIP41C](http://www.st.com/web/en/resource/technical/document/datasheet/CD00142950.pdf)<br>
**R2** - 10 kΩ<br>

![magnet-below schematic](https://raw.github.com/oturpe/crystal-c-levitation/master/resources/wiki/schematics/driver.jpg)

