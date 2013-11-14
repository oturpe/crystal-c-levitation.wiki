Listing of tradeoffs that must be resolved when designing and building the machine.

# PWM frequency

High frequency of [[switching circuit]] pulse-width modulation gives cleaner output. This is particularly important to [[position sensor]], which supposedly gives more even readings if PWM frequency is high. On the other hand, [[upper electromagnet]] has inductance and thus resists too fast switching. The correct speed PWM frequency must be selected found and possibly other measures be taken to resolve this.

[SS49E][ss49e] sensor reports response time of 3 μs and [Arduino reference reports][arduino] analog read time of 100 μs, much faster than 'hundreds of Hz' suggested in [[switching circuit]] discussion of electromagnet inductance.

[ss49e]: http://sensing.honeywell.com/honeywell-sensing-ss39et-ss49e-ss59et-product-sheet-005850-3-en.pdf
[arduino]: http://arduino.cc/en/Reference/analogRead
Please see the following test reports for details of the situation:

1. [Initial position sensor test](https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/position_2-1.ods)
2. [PWM frequency test](https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/position_pwm.ods)

Possible solutions to this problem include:

1. A value for PWM frequency could be found that balances between both. PWM frequency tests indicate that this value might be 3900 Hz.
2. Sensor readings could be smoothed by reading sensor multiple times in a row and returning the average. This can be combined with small delays between readings. A [test run][avgtest] has been performed showing that this system might have some small merit.

[avgtest]: https://github.com/oturpe/crystal-c-levitation/raw/master/resources/wiki/test-results/position_avg.ods