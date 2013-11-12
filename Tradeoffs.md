Listing of tradeoffs that must be resolved when designing and building the machine.

# PWM frequency

High frequency of [[switching circuit]] pulse-width modulation gives cleaner output. This is particularly important to [[position sensor]], which supposedly gives more even readings if PWM frequency is high. On the other hand, [[upper electromagnet]] has inductance and thus resists too fast switching. The correct speed PWM frequency must be selected found and possibly other measures be taken to resolve this.

[SS49E][ss49e] sensor reports response time of 3 μs and [Arduino reference reports][arduino] analog read time of 100 μs, much faster than 'hundreds of Hz' suggested in [[switching circuit]] discussion of electromagnet inductance.

Test results for tests run for this case can be found at ??? (_TODO: Add test results to Git_).

Possible solutions to this problem include:

1. Sensor readings could be smoothed by reading sensor multiple times in a row and returning the average. This can be combined with small delays between readings.

[ss49e]: http://sensing.honeywell.com/honeywell-sensing-ss39et-ss49e-ss59et-product-sheet-005850-3-en.pdf
[arduino]: http://arduino.cc/en/Reference/analogRead