Magnet-below subsystem consists of a ring of electromagnets that strives to create a magnetic field that supports [[levitating object]] in air due to permanent magnets attached to it. 

A single electromagnet directly below the object will not do. Such arrangement, even though capable of 
generating push away from ground, is not stable: At slightest deviation from the stable position, the levitating object would feel torque *away* from the stable position, eventually (and quickly!) tipping it over. In particular, this reverses the order of magnetic poles in the object. Then it would be attracted to the electromagnet and crash down.

Problems of single magnet as described above can be hopefully avoided by using a ring. Then. each magnet in the ring contributes some push for the object levitating in the center of the ring. They also provide stability, for if the object's stable position is disturbed, one side of it moves nearer to magnets at that side, whereas in the opposite side distance to electromagnets increase. This creates a torque that pushes the object back to stable position.

Anyhow, it seems that this kind of arrangement is not stable. 

Parts of this subsystem are as follows:

1. [[Electromagnet ring]] both pushes the levitating object away from ground and stabilizes its axis.
2. (*Optional*) [[Ring driver]] controls the current in ring electromagnets.

##  Schematic

Schematic for driver circuit of one electromagnet.

**D1** - [SR560](http://www.eicsemi.com/datasheet/SR520_6.pdf)<br>
**Q1** - [PN2222A](http://www.fairchildsemi.com/ds/PN/PN2222A.pdf)<br>
**Q2** - [TIP41C](http://www.st.com/web/en/resource/technical/document/datasheet/CD00142950.pdf)<br>
**R2** - 10 kΩ<br>

![magnet-below schematic](https://raw.github.com/oturpe/crystal-c-levitation/master/resources/wiki/schematics/driver.jpg)

