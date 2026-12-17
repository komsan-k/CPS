# Topic 4 — Hardware Prototyping and Actuation

**Design case** — Two-axis ball-on-plate CPS  
**Suggested session** — 3 hours, including a 90-minute lab

In the topic 3, students used a camera to estimate the ball’s position and velocity. In Week 5, they build and calibrate the part of the system that can change that motion. **The goal is to learn how a servo command changes the actual plate tilt** and to produce a calibration table for Week 6’s feedback controller.

## Learning outcomes

By the end of the session, students can:

1. Assemble a two-servo mechanism that tilts the plate about two axes.
2. Determine the servo commands that level the plate and select a usable operating range.
3. Measure how each servo command affects tilt about **both** axes.
4. Verify that repeated commands produce consistent motion and document the calibration for software integration.

## 1. Mini-lecture — From servo command to ball motion (45 minutes)

The actuation path is **controller command → servo rotation → linkage motion → plate tilt → ball motion**. The servo command, servo shaft angle, and plate tilt are different quantities. The linkage geometry determines how much the plate moves for a given change in command, and moving one servo can also tilt the plate about the other axis.

| Concept | What students check on the rig |
|---|---|
| **Level setpoint** | Find the pair of commands that makes the plate level. The center of the servo’s command range may put the plate at a different angle. |
| **Axis direction** | Mark positive tilt about each axis. Check that the signs in the actuation software agree with the coordinate convention from Week 4. |
| **Usable limits** | Select a command range in which the linkage moves freely. Check combined commands because motion that is clear on either axis alone can bind when both axes move together. |
| **Cross-axis coupling** | Change one servo command while holding the other at its level setting. Measure tilt about both axes. |
| **Repeatability** | Return to the same command from both directions and check whether the measured plate angle changes. |

Use a servo supply rated for the selected hardware. For conventional non-isolated servo control, connect the controller and servo supply grounds so the control signal has a common reference. Follow the wiring and supply specifications for the actual servo. [Servo Motor Basics with Arduino](https://docs.arduino.cc/learn/electronics/servo-motors/)

## 2. Worked example — Measure cross-axis coupling (30 minutes)

Suppose Servo X is commanded **100 µs above its calibrated level setting**, while Servo Y stays at its level setting. The plate moves from level to **+1.8° about X** and **+0.3° about Y**.

- The local command-to-tilt gain about X is $1.8°/100\,\mu\text{s}=0.018°/\mu\text{s}$.
- The unintended Y tilt is $0.3/1.8\approx17\%$ of the intended X tilt at that operating point.

These illustrative measurements show why the calibration table needs **two tilt measurements for every command pair**. Use measurements in both command directions to check whether a single gain is a reasonable approximation near level.

## 3. Lab 4 — Build and calibrate the two-axis plate (90 minutes)

**Materials:** Plate and support mechanism, two servos with linkages, microcontroller, suitable servo supply, and a digital inclinometer or plate-mounted tilt sensor. Remove the ball during assembly and calibration.

| Part | Activity | Evidence to record |
|---|---|---|
| **A. Assemble and check motion (20 min)** | Mount the servos and linkages. Use a simple test program to move one servo at a time in small increments around its initial setting. Check the direction of plate motion and inspect for binding. | Labeled assembly photo or diagram and a record of each servo’s direction. |
| **B. Find level and set limits (20 min)** | Adjust both commands until the plate is level on both axes. Establish conservative command limits and check a small set of combined commands within that range. | Level commands, measured level angles, and usable command limits. |
| **C. Calibrate both axes (30 min)** | Sweep Servo X through several points on both sides of level while holding Servo Y at level. Repeat for Servo Y. At each point, let the plate settle and measure both tilt angles. | Command-to-tilt table or plots showing the intended and unintended motion for each servo. |
| **D. Verify repeatability (20 min)** | Approach a selected command from opposite directions and repeat the measurements. Return to the calibrated level setting after several commands and measure any residual tilt. | Repeatability results and the command settings to use in Week 6. |

**Suggested log fields:** `servo_x_cmd`, `servo_y_cmd`, `tilt_x_deg`, `tilt_y_deg`, `approach_direction`, `trial`. Record the servo command unit in the table header or metadata.

**Lab submission:** A working two-axis prototype, labeled wiring or assembly diagram, and a calibration sheet with the level commands, command limits, axis signs, and measured cross-axis coupling. Assess whether students can demonstrate repeatable actuation and justify the settings they will give to the feedback controller.

## 4. Individual check (15 minutes)

**Exit question:** When you increase Servo X’s command, the plate tilts about both X and Y. What should you record, and why?

**Expected answer:** Record the change in both tilt angles. The X-angle change characterizes the intended action, and the Y-angle change measures coupling that may affect two-axis control.
