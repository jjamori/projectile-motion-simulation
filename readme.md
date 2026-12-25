# Projectile Motion with Linear Air Resistance

## 1. Project overview

This project simulates the two-dimensional motion of a ball launched from ground level. Explicit Euler integration is used to investigate how linear air resistance changes the projectile's trajectory and landing conditions.

Two cases are compared:
- With air resistance: $b = 0.05\ \text{kg/s}$.
- Without air resistance: $b = 0$.

## 2. Problem statement

A ball is launched from the ground with an initial speed of $30\ \text{m/s}$ at an angle of $45^\circ$ above the horizontal. Its mass is $0.2\ \text{kg}$, and gravitational acceleration is $9.81\ \text{m/s}^2$.

The drag force is proportional to velocity and opposite to the direction of motion:

$$
\mathbf{F}_d = -b\mathbf{v}
$$

The simulation calculates maximum height, horizontal range, total flight time, horizontal and vertical landing velocities, and landing speed. It repeats the simulation with zero drag for comparison.

## 3. Physical model

Newton's second law gives the velocity equations:

$$
m\frac{dv_x}{dt}=-bv_x
$$

$$
m\frac{dv_y}{dt}=-mg-bv_y
$$

The position equations are:

$$
\frac{dx}{dt}=v_x,\qquad \frac{dy}{dt}=v_y
$$

The initial velocity components are:

$$
v_{x0}=u\cos\theta,\qquad v_{y0}=u\sin\theta
$$

### Model assumptions

- The ball is treated as a point projectile and the motion is two-dimensional.
- Gravity is constant and acts vertically downward.
- Air resistance is linear in velocity, with constant coefficient $b$.
- The projectile starts at ground level and lands when its height returns to zero.
- Wind and changes in air density are not included.

## 4. Numerical method

The equations are solved using the explicit Euler method with a time step of:

$$
\Delta t = 0.001\ \text{s}
$$

The velocity updates are:

$$
v_{x,n+1}=v_{x,n}-\frac{b}{m}v_{x,n}\Delta t
$$

$$
v_{y,n+1}=v_{y,n}-\left(g+\frac{b}{m}v_{y,n}\right)\Delta t
$$

The position updates use the velocity at the beginning of the time step:

$$
x_{n+1}=x_n+v_{x,n}\Delta t
$$

$$
y_{n+1}=y_n+v_{y,n}\Delta t
$$

When the projectile crosses below ground level, linear interpolation within the final time step estimates the landing time and position. The same interpolation fraction is applied to the velocity components to estimate the landing velocity.

## 5. Python implementation

The implementation is in `projectile_motion.ipynb`. Its main steps are:

1. Import NumPy, Matplotlib, and `math`.
2. Define the physical constants, initial conditions, and time step.
3. Calculate the initial velocity components.
4. Use `vel_pos_next()` to perform one Euler update.
5. Use `projectile_motion(b)` to simulate the motion for a specified drag coefficient and stop at landing.
6. Run the simulation with $b=0.05\ \text{kg/s}$ and $b=0$.
7. Extract position and velocity components and calculate the requested quantities.
8. Plot the two trajectories.
9. Use `position_at_time()` and `numpy.interp()` to estimate position at a selected time.

## 6. Results

| Quantity | With air resistance | Without air resistance |
|---|---:|---:|
| Maximum height (m) | 17.0274 | 22.9464 |
| Horizontal range (m) | 51.6165 | 91.7643 |
| Flight time (s) | 3.7486 | 4.3258 |
| Horizontal velocity at landing (m/s) | 8.3091 | 21.2132 |
| Vertical velocity at landing (m/s) | -15.5608 | -21.2230 |
| Speed at landing (m/s) | 17.6403 | 30.0069 |

The negative vertical landing velocities indicate that the projectile is moving downward when it reaches the ground.

### Trajectory comparison

![Trajectory comparison](trajectory_comparison.png)

The trajectory with air resistance reaches a lower maximum height and a shorter horizontal range than the trajectory without air resistance.

## 7. Discussion and interpretation

### Maximum height

With air resistance, the maximum height is lower. During ascent, both gravity and drag act downward. The projectile therefore loses upward velocity more quickly and reaches its highest point at a lower height.

### Horizontal range

The horizontal range is substantially reduced by air resistance. Without drag, horizontal velocity remains constant. With drag, horizontal velocity continuously decreases, so the projectile covers less horizontal distance during its flight.

### Flight time

The simulated flight time is shorter when drag is included. During ascent, drag acts downward in addition to gravity, reducing the upward motion. Although drag opposes the downward motion during descent, this does not compensate for the reduced ascent time in this simulation.

### Landing velocity

Without drag, horizontal velocity remains close to its initial value. With drag, the horizontal component is much smaller at landing because drag continuously reduces it.

The vertical landing velocity is also affected. In the drag case, the magnitude of the downward landing velocity is smaller because drag acts upward during descent and opposes the downward motion.

### Numerical accuracy

The no-drag landing speed is close to the initial speed, as expected for ideal projectile motion returning to its launch height. The small difference from exactly $30\ \text{m/s}$ is a numerical effect of Euler integration and landing interpolation.

Euler's method is an approximation. Reducing the time step and comparing the results can help assess how sensitive the calculated values are to the step size.

## 8. Additional calculation: position at a specified time

The notebook includes `position_at_time()`, which uses `numpy.interp()` to estimate the horizontal and vertical coordinates at a selected time.

For $t=2.35\ \text{s}$, the notebook gives:
- Horizontal distance: 37.7023 m
- Vertical position: 15.2297 m

This is a linear interpolation between neighboring time-step values, rather than an exact analytical solution.

## 9. Conclusion

The numerical simulation demonstrates that linear air resistance has a substantial effect on projectile motion. Compared with the no-drag case, the projectile with air resistance reaches a lower maximum height, travels a shorter horizontal distance, and remains in flight for less time. Its horizontal and vertical landing velocity components are also reduced in magnitude.

The comparison illustrates how a velocity-dependent drag force changes both the trajectory and the projectile's final state. The results are numerical approximations obtained using explicit Euler integration with a time step of $0.001\ \text{s}$.








