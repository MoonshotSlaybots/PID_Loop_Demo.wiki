# What is a PID controller?
A PID controller takes input from a sensor in order to drive a motor or other device, which in turn changes the sensor. This creates a [closed feedback loop](https://en.wikipedia.org/wiki/Control_theory#Open-loop_and_closed-loop_(feedback)_control) because the output influences the behavior of the input of the system.

TODO: explain software loop. explain that each loop sets the speed

PID stands for the three factors used in the calculation of the output. P = proportional, I = integral, D = derivative. The function looks like this: 

`PID = kP * p + kI * i + kD * d`
Where kP, kI, and kD are constant coefficients used to scale the p, i, and d values which are calculated based on the [error](Error) of the system. The error is simply the difference between the desired location and the actual location. The units used for the measurements do not matter, it could be degrees, radians, rpm, inches, cm etc. However, the units do affect the values of the coefficients. The coefficients are the values we tweak to tune the controller to behavior how we want. [How to tune a PID controller](Tuning).

## More on the p, i, and d variables

These values change between each iteration of the control loop. They are calculated based on the error in the system, which is also calculated at the beginning of each iteration.

### Proportional
P stands for proportional, meaning the larger the [error](Error), the larger the p value. This is the base of a PID controller, the further away from the desired location, the setpoint, the faster the controller commands the motor to move. In the case of the controller on this repository, and likely others, the p value is exactly the current error. This simplifies calculations and is easy to understand. 

Note that [error](Error) can be both negative and positive, changing the direction of travel for a position PID controller.

### Integral
I stands for [integral](https://en.wikipedia.org/wiki/Integral). All this means is after each iteration of the control logic, the [error](Error) is accumulated into the i value. This has the effect of counteracting constant resistance. If the motor doesn't quite make it to the setpoint with just the proportional factor, the i value will continue to grow until the motor begins moving again and reaches the setpoint.

### Derivative
D stands for [derivative](https://en.wikipedia.org/wiki/Derivative). A derivative is simply a rate of change in a value. So the d variable is measuring the rate of change in the error. This controller does this by simply subtracting the last error measurement from the current one, giving the change between one iteration. 

