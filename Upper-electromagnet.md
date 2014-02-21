Upper electromagnet creates the force lifting [[levitating object]] in [[magnet-above]] system. They can be acquired factory-made, but as determining good values was difficult, the decision was to build one. This was by far the most time-consuming part of the project. Electrical characteristics of this component were quite difficult to find out and understand, resulting in large amount of experimentation.

In addition to electromagnet coil itself, a flyback diode is required to handle voltage surges caused when power is switched off (by disconnecting [[power supply]] or by the [[switching circuit]]). Some sources also say that a power resistor helps to dissipate currents when switching, but this application works well without it.

As power dissipation in the electromagnet may get quite high (Tesla Downunder quotes 240 W!), cooling is needed.

Measurements and material of electromagnet core have effect on strength achievable. Lamination is supposed to reduce eddy currents and thus reduce losses. It remains unknown how big a difference that would cause in this application. Probably high frequency PWM control causes at least some amount of eddy currents. In the end, core used was an iron rod without laminations, mainly due to availability of materials.

Another possible problem is core saturation. Some [test results][sattest] seem to indicate that saturation was indeed occurring with some magnets used, leading to adoption of larger cores.

[sattest]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/field_strength.ods

After [many experiments][magnets] the resulting magnet was as follows:

<table>
  <tr>
    <th>Attribute</th>
    <th>Value</th>
  </tr>
  <tr>
    <td>Wire diameter</td>
    <td>1,0 mm</td>
  </tr>
  <tr>
    <td>Resistance</td>
    <td>8,1 Ω</td>
  </tr>
  <tr>
    <td>Turns</td>
    <td>2540</td>
  </tr>
  <tr>
    <td>Core material</td>
    <td>some kind of iron</td>
  </tr>
  <tr>
    <td>Core diameter</td>
    <td>10 mm</td>
  </tr>
  <tr>
    <td>Inductance</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Notes</td>
    <td>Core position adjustable</td>
  </tr>
</table>

[magnets]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/magnets.ods