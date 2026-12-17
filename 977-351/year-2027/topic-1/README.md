# Topic 1 — Introduction to CPS and CPS Labs Around the World

**Design case:** Ball-on-plate system  
**Suggested session:** 3 hours, including a 90-minute lab

Students begin with a simple engineering question: **How can a computer keep a ball near the center of a plate after the ball is disturbed?** They follow the flow of information from the camera to the controller and the flow of physical action from the servos back to the ball.

## Learning outcomes

By the end of Topic 1, students can:

1. Explain how sensing, computation, and actuation interact in a cyber-physical system (CPS).
2. Identify the setpoint, measurement, control action, and disturbance in a ball-on-plate system.
3. Distinguish open-loop from closed-loop control using observations from a lab demonstration.
4. Compare one CPS research example with the ball-on-plate case by identifying what is sensed, what computation does, and what physical process is affected.

## 1. Mini-lecture — What makes a system cyber-physical? (45 minutes)

A **cyber-physical system** integrates computation with a physical process. In a feedback-controlled CPS, sensors measure the process, software decides how to respond, and actuators change the physical process. The next measurement reveals the effect of that action.

In the ball-on-plate system, the **physical process** is the ball rolling on the tilting plate. The **cyber components** estimate ball position from camera images and compute servo commands at discrete time intervals. Tilting the plate changes the ball’s motion, which the camera measures again.

```mermaid
flowchart TD
    R["Target ball position"] --> C["Digital controller"]
    C --> A["Servos tilt the plate"]
    A --> P["Ball rolls on the plate"]
    P --> S["Camera measures position"]
    S --> C
```

| CPS element | Ball-on-plate example |
|---|---|
| **Setpoint** | Desired ball position, such as the center of the plate |
| **Measured variable** | Ball position estimated from the camera image |
| **Control action** | Servo commands that change the plate tilt |
| **Disturbance** | An external push that changes the ball’s motion |
| **Open-loop control** | The servos follow a preset tilt sequence regardless of measured ball position |
| **Closed-loop control** | The controller uses measured ball position to update the tilt commands |

**Worked example.** Define the plate center as $x=0$. If the measured ball position is $x=+30$ mm, the position error along that axis is $0-30=-30$ mm. A basic position-feedback controller requests a tilt that encourages the ball to roll toward the center. The next camera measurement lets the controller check the response and update its command.

## 2. CPS labs around the world (30 minutes)

| Research example | Focus for class discussion |
|---|---|
| **UC Berkeley CHESS, United States** | Use its work on hybrid and embedded systems to discuss how software models represent physical behavior. [CHESS charter](https://ptolemy.berkeley.edu/projects/chess/charter.htm) |
| **Technical University of Munich, Germany** | Use the Chair of Cyber-Physical Systems in Production Engineering to discuss how sensing and computation support physical manufacturing processes. [TUM CPS chair](https://rtsl.cps.mw.tum.de/) |
| **Delta–NTU Corporate Laboratory, Singapore** | Examine its focus on manufacturing and workforce training to discuss how people interact with CPS technologies in industrial settings. [NTU corporate laboratories](https://www.ntu.edu.sg/eee/research/corporate-laboratories) |

**Class activity.** Each team selects one research example and explains what is sensed, what decision the software makes, and what physical action follows. If the source describes a research area without specifying a complete feedback loop, students label their proposed loop as an interpretation.

## 3. Lab 1 — Identify and observe the feedback loop (90 minutes)

**Materials:** A ball-on-plate rig or prerecorded open-loop and closed-loop trials, a marked center target, and a worksheet. The instructor operates the rig for the first session.

1. **Draw the system boundary.** Identify the camera, controller, servos, plate, and ball. Label the target, measured position, and servo command.
2. **Observe an open-loop trial.** Run a preset tilt sequence and introduce a small disturbance. Record what happens to the ball and whether the commands change in response to its motion.
3. **Observe a closed-loop trial.** Repeat with the controller using camera feedback. Use the same initial position and a comparable disturbance where practical. Record whether the ball returns to the target region.
4. **Compare the trials.** Record whether the ball returns within the observation window and estimate the return time if it does. Note any differences in starting conditions or disturbance that limit the comparison.
5. **Connect to infrastructure.** Sketch the equivalent feedback loop for a campus water tank. Map ball position to water level, the target position to the desired level, and the servo action to a pump or valve command.

**Lab submission:** One annotated CPS diagram, a short observation table comparing the two trials, and a paragraph explaining how feedback changed the system’s response. Assess whether students correctly identify the signals, support their comparison with observations, and explain the infrastructure analogy.

## 4. Wrap-up and individual check (15 minutes)

**Exit question:** If the camera stops reporting ball position while the servos continue executing a fixed sequence, is the system still operating in closed loop with respect to ball position?

**Expected answer:** No. The servo commands no longer respond to measured ball position.

For Week 2, each team brings one proposed measurable requirement, such as the maximum allowable distance from the target after a disturbance.
