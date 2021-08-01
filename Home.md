# What is a PID controller?
A PID controller takes input from a sensor in order to drive a motor or other device, which in turn changes the sensor. This creates a [closed feedback loop](https://en.wikipedia.org/wiki/Control_theory#Open-loop_and_closed-loop_(feedback)_control) because the output influences the behavior of the input of the system.

PID stands for the three factors used in the calculation of the output. P = proportional, I = integral, D = derivative. The function looks like this: 

`PID = kP * p + kI * i + kD * d`
Where kP, kI, and kD are constant coefficients used to scale the p, i, and d values which are calculated based on the error of the system. The error is simply the difference between the desired location and the actual location. The units used for the measurements do not matter, it could be degrees, radians, rpm, inches, cm etc. However, the units do affect the values of the coefficients. The coefficients are the values we tweak to tune the controller to behavior how we want. [How to tune a PID controller](placeholder URL).
