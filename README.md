# MagLev PID Controller

<img src="images/vi-icon.png" alt="Our VI icon, a falling apple" width="120">

We used an electromagnet and a PID controller to float a ball in the air. This was our final project for ME 344 (Control Systems) at Duke in Fall 2026.

By John Hu, Suhayb Ali, and Mac Brooks.

## The problem

A ball held up by an electromagnet is naturally unstable. The magnet pulls harder when the ball is close and weaker when it is far, so there is only one height where the pull balances gravity. If the ball rises above that height, it gets pulled into the magnet. If it sinks below that height, it falls. To keep it floating, the controller has to measure the ball's position and adjust the coil current many times a second.

## How it works

Each pass through the loop has three steps:

1. A light sensor reads the ball's position as a voltage.
2. The PID controller compares that voltage to the target and calculates a correction.
3. The DAQ card sends the correction to the coil, limited to ±10 V.

The loop repeats about every 4 ms. We ran it in LabVIEW with DAQmx, using a PCI-6221 DAQ card and a Feedback Instruments maglev unit.

## Model

Two forces act on the ball, gravity and the magnet:

$$m\ddot{x} = mg - k\frac{i^2}{x^2}$$

The magnet term is nonlinear, so we linearized the equation around the height where the two forces balance:

$$\frac{Y(s)}{U(s)} = \frac{2gb\gamma / i_0}{s^2 - 2g/x_0}$$

This transfer function has a positive pole, which confirms that the ball is unstable without feedback.

The constant γ converts position to sensor voltage. To find it, we held an index card at four known distances, recorded the voltages, and fit a line, which gave about 0.215 V/mm.

## Tuning

We chose PID because each term solves a different problem:

- **Proportional** pushes the ball back toward the target.
- **Integral** removes the steady error that is left over.
- **Derivative** damps the motion so the ball doesn't oscillate.

We tuned the terms by hand, one at a time. For the proportional gain, we moved in steps of 0.3 to find the lowest and highest values that kept the ball up, then used the middle of that range, -3.4. Next, we added a small amount of integral to reduce the steady error while keeping the output inside ±10 V. Last, we added derivative to steady the ball.

## LabVIEW

The front panel is where we set the target and the gains:

![Front panel](images/front-panel.png)

The block diagram reads the sensor, runs the PID, and drives the coil:

![Block diagram](images/block-diagram.png)

When the VI stops, it writes 0 V to turn the coil off.

## How it did

We tested four targets: constant, sine, square, and random. In lab, the ball followed the constant, sine, and random targets well. It struggled with the square wave, where the target jumps instantly, and only tracked it at small amplitudes.

There are no plots here because our data didn't export correctly.

## What we'd change

- Try a lead-lag controller to track the square wave better.
- Run finer gain sweeps to find better PID values.

The LabVIEW files aren't posted because this was a class project.
