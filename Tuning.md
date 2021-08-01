# How to Tune a PID Controller

This page talks about tuning a PID controller for holding a position. A PID controller can also be used for holding a velocity or acceleration, so long as the appropriate sensor and units are used. The process for tuning a velocity PID controller is slightly different and outside the scope of this wiki.

Tuning a PID controller is the process of changing the kP, kI, and kD coefficients, to change how the system behaves. As a reminder, this is the equation for calculating the output from the controller. 

`PID = kP * p + kI * i + kD * d`

## What Each Coefficient Controls

### kP
The kP coefficient controls the P value. The p value changes proportionally to the current [error](../error). If the current position is far away from the setpoint, the P value will be larger. 

A higher kP value will mean the controller is more aggressive and moves the motor at a higher speed. However, this also means the motor will likely overshoot the setpoint, causing oscillations around the setpoint.

