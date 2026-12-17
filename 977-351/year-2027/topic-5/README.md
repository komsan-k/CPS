# Topic 5 — Discrete-Time Feedback Control

**Design case** — Two-axis ball-on-plate CPS  
**Suggested session** — 3 hours, including a 90-minute lab

In the topic 4, students estimated the ball’s position and velocity. In Week 5, they calibrated how servo commands tilt the plate. In Week 6, they connect these two parts: **use each fresh camera measurement to calculate a bounded tilt command and steer the ball toward a target.** Students start with one axis and compare proportional (P) and proportional–derivative (PD) control before enabling both axes.

## Learning outcomes

By the end of the session, students can:

1. Implement a discrete-time P or PD controller using timestamped position and velocity estimates.
2. Convert a desired tilt to a servo command using the Week 5 calibration and operating limits.
3. Compare P and PD control using position error, overshoot, settling time, and measured update intervals.
4. Verify how the controller responds to missing or stale measurements.

## 1. Mini-lecture — From position error to plate tilt (45 minutes)

At update $k$, the controller compares the target position $r[k]$ with the estimated position $\hat x[k]$. For a fixed target, a simple PD controller uses position error to steer toward the target and estimated velocity to damp motion:

$$
e[k]=r[k]-\hat x[k], \qquad
\theta_{\mathrm{cmd}}[k]
=\operatorname{clip}\!\left(K_p e[k]-K_d\hat v_x[k],\ \theta_{\min},\ \theta_{\max}\right).
$$

Here, positive commanded tilt means the tilt that accelerates the ball toward positive $x$. Check this sign on the actual rig. Set $K_d=0$ for P control. Convert the bounded tilt to a servo command using the Week 5 calibration.

| Concept | What it means on the rig |
|---|---|
| **Sampling and timing** | Choose a nominal update period that the camera and controller can sustain. Log the actual interval and use fresh, timestamped observations to estimate velocity. |
| **Proportional action** | The farther the ball is from the target, the larger the requested correction, up to the tilt limit. |
| **Derivative action** | Velocity feedback reduces the correction when the ball is already moving toward the target. It can help reduce overshoot, but noisy velocity estimates can make the servo commands fluctuate. |
| **Saturation** | Clamp requested tilt and servo commands to the calibrated operating range. Record when a limit is reached. |
| **Tracking loss** | If measurements become stale, stop updating from the last known position. After the agreed timeout, command the calibrated level position. Resume PD control once position and velocity estimates are valid again. |

The University of Michigan’s ball-and-beam tutorial provides a related one-axis example of digital feedback controller design. [Ball & Beam: Digital Controller Design](https://ctms.engin.umich.edu/CTMS/index.php?example=BallBeam&section=ControlDigital)

## 2. Worked example — Calculate one control update (30 minutes)

The target is $0$ mm. The ball is at $+20$ mm and moving **toward** the target at $-50$ mm/s. Use illustrative gains $K_p=0.08^\circ/\text{mm}$ and $K_d=0.02^\circ\cdot\text{s}/\text{mm}$.

| Controller | Calculation | Requested tilt before limiting |
|---|---|---:|
| **P** | $0.08(0-20)$ | $-1.6^\circ$ |
| **PD** | $0.08(0-20)-0.02(-50)$ | $-0.6^\circ$ |

Both controllers request a tilt toward the target. The PD controller requests a smaller tilt because the ball is already moving toward it. These gains are for the worked example. Students tune their own rig within its calibrated limits.

## 3. Lab 5 — Close the loop and balance the ball (90 minutes)

**Materials:** Calibrated two-servo plate, Week 4 camera tracker, Week 5 servo calibration table, and a local controller running on the microcontroller or host computer.

| Part | Activity | Evidence to record |
|---|---|---|
| **A. Verify the control direction (15 min)** | Enable one axis and hold the other at its level setting. Check that a small positive tilt moves the ball in the defined positive direction. Verify the command limits and tracking-validity inputs. | Axis sign, nominal update period, command limits, and tracking timeout. |
| **B. Establish a P baseline (20 min)** | Start with a small $K_p$. Release the ball from a marked offset and adjust the gain in small steps. Record how the ball approaches the target and whether it overshoots or oscillates. | Position and command traces, with any saturation marked. |
| **C. Add derivative feedback (30 min)** | Keep the selected $K_p$ fixed and add $K_d$. Repeat P and PD trials from the same release position with the same target, update period, and command limits. Briefly obscure the camera in a separate trial to verify the tracking-loss response. | A comparison of P and PD results and a pass/fail record for the tracking-loss test. |
| **D. Enable both axes (25 min)** | Apply the corresponding calibration and control direction to the second axis. Release the ball from an off-center position involving both axes. Observe whether the two-axis response differs from the one-axis trials. | An $x$–$y$ trajectory, update timing, and any evidence of cross-axis coupling. |

**Comparison rule:** Use the same observation window and target tolerance for P and PD. Define settling time as the time to enter the target band and remain there for an agreed dwell period. Report trials that never settle within the window. Measure overshoot as the peak excursion past the target after the first crossing.

**Suggested log fields:** `timestamp_s`, `x_mm`, `y_mm`, `vx_mm_s`, `vy_mm_s`, `target_x_mm`, `target_y_mm`, `tilt_cmd_x_deg`, `tilt_cmd_y_deg`, `saturated`, `tracking_valid`.

**Lab submission:** Controller code or flow, selected gains and operating limits, P and PD comparison plots, and a short explanation of which controller performed better on the rig and under what conditions. Keep the timestamped logs for Week 7’s digital twin lab.

## 4. Individual check (15 minutes)

**Exit question:** Two trials have the same position error. In the first, the ball is moving toward the target. In the second, it is moving away. How do the P and PD commands differ?

**Expected answer:** The P command is the same in both trials because the position error is the same. Before saturation, PD requests a smaller correction when the ball is moving toward the target and a larger correction when it is moving away.
