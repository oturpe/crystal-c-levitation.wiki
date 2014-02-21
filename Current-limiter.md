_Note: This subsystem was never implemented as the problem it was intented to solve did not surface. Adjusting the duty cycle of microcontroller PWM and implementing setpoint for [[controller]] was enough to solve this problem. The page is retained as historical document._

Part of [[magnet-above]] subsystem that sets the 'average' pull of [[upper electromagnet]] in a way that is easily adjustable. This is somewhat similar to what [[controller]] does. It may even happen that making the controller adjustable removes the need for this component. Still, it is conceivable that the required adjustments would take controller to its operational limits, causing it to work badly. In such case, a current limiter can be added, moving the controller back to effective area of operation.

# Problem description

There are two separate problems that may require additional current controls in addition to the controller: electromagnet time constant and microcontroller PWM output resolution.

The current limiter overcomes these restrictions by instituting a lower maximal current than the one determined by voltage and electromagnet alone. Then, larger duty cycle values can be used to achieve the same pull. Ideally, stable position should be at 50 % duty cycle, giving maximal freedom to increase or decrease it.

## Time constant

Without extra measures, the current passing through the electromagnet is determined by details of feedback loop:

1. Supply voltage and resistance of the electromagnet determine maximum current passing through.
2. Inductance of the electromagnet determines the time is takes for current to move from zero to maximum or vice versa.
3. Frequency of controller's pulse width modulation determines the duty cycle range where a single _on_ or _off_ phase of duty cycle is long enough to cause maximum transformation.

For linear relationship between duty cycle change and electromagnet pull, duty cycle has to be within limits mentioned. As usable duty cycle values are thus limited, electromagnet pull cannot be set arbitrarily close to zero in this way. It may happen that for components used, desirable pull would be less than achievable in these conditions.

## Output resolution

Even if time constant is small enough relative to controller PWM frequency, it is not desiable to operate with very small (or big) duty cycles. As the micro-controller has only 8-bit resolution on output PWM, operating on e.g. stable value of 10/255 means that there are only 10 steps between completely shut magnet and the stable position, whereas with optimal value of 128/255 there are 128 values, allowing much more fine-grained control.

# Designs

In addition to simply working with the [[controller]], there are at least two ways to create a separate current limiter, component and software based. For better adjustability and easier construction, software based design is preferred.

## Controller-integrated

As mentioned in introduction, the simplest solution is to adjust [[controller]] in such a way that is gives lower duty cycles for the same position input.

## Software based

A current limit can be created by a software component interacting with the [[controller]] system component. In essence, a software limiter modifies the _on_ phase of duty cycle by adding another pulse width modification on top of it. A simple design would be to allow the current limiter use the microcontroller's own PWN facilities (A) and make controller implement another, lower frequency PWM (B). Frequency of B should be at least tens of times lower than A's so that it really acts as PWM signal. As the levitating object is a physical object with inertia, supposedly B frequency can be as low as some hundred cycles per second. Considering that Arduino's microcontroller's PWM frequency seems to be 62.5 kHz, this seems perfectly doable.

This approach can be created purely in software. If better control on current limit is desired, a current sense resistor can be added in series with the electromagnet.

## Component based

A simple current limiter circuit consists of current sense resistor and limiting transistor as explained [here](http://www.physics.unlv.edu/~bill/PHYS483/current_lim.pdf). Wikipedia article on [current limiting](http://en.wikipedia.org/wiki/Current_limiting) has also some nice and simple designs. The main weakness of this approach is that the limit is not easy to adjust, requiring switching sense resistor values for different limits.
