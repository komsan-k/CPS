# Topic 2 — The 5C CPS Architecture

**Design case** — Ball-on-plate system  
**Suggested session** — 3 hours, including a 90-minute lab

In the topic 1, students identified the feedback loop. In this topic, they use the **5C architecture** to trace how a camera measurement becomes a control action and how that action affects the next measurement.

## Learning outcomes

By the end of the session, students can:

1. Explain the purpose of each level of the 5C CPS architecture.
2. Map ball-on-plate measurements, system state, decisions, and control actions to the five levels.
3. Build a data flow that replays recorded measurements and demonstrate closed-loop behavior in a simple simulation.
4. Verify how the system responds when a ball-position measurement is missing.

## 1. Mini-lecture — The five levels (45 minutes)

Lee, Bagheri, and Kao proposed the 5C architecture as a guide for implementing CPS in manufacturing. The ball-on-plate lab applies the same structure to a small system so students can follow one measurement through all five levels. [Lee, Bagheri, and Kao (2015), Manufacturing Letters](https://doi.org/10.1016/j.mfglet.2014.12.001)

| Level | Question | Ball-on-plate example |
|---|---|---|
| **1. Smart Connection** | What data can the system acquire? | Receive a timestamped ball-position sample and a flag indicating whether the camera detected the ball. |
| **2. Data-to-Information Conversion** | What useful information can be extracted? | Check measurement validity and calculate the position error relative to the target. |
| **3. Cyber** | How is the system state represented? | Maintain the latest position, target, error, and tracking status. Log these values for trend inspection. |
| **4. Cognition** | What does the state mean, and what action is appropriate? | Classify the ball as **On Target**, **Off Target**, or **Tracking Lost**. Select a corrective action when a valid measurement shows that the ball is off target. |
| **5. Configuration** | How is the decision applied? | Execute the selected command in the simulated plant. On the physical rig, this level would send the corresponding command to the servos. |

## 2. Worked example — Follow one measurement (30 minutes)

The target is at the plate center, $x_{\text{target}}=0$ mm. A valid measurement places the ball at $x=+30$ mm. The target tolerance is $\pm5$ mm.

- **Smart Connection** receives the timestamp and the measured position of $+30$ mm.
- **Conversion** calculates the error as $0-30=-30$ mm.
- **Cyber** stores the position, target, and error in the current system state.
- **Cognition** identifies an **Off Target** condition and selects a correction in the negative $x$ direction.
- **Configuration** applies that correction to the simulated plant. Its new position becomes the next measurement.

Ask students to explain the difference between **Cognition**, which selects the correction, and **Configuration**, which applies it.

## 3. Lab 2 — Map and test the ball-on-plate system (90 minutes)

**Materials:** Recorded or synthetic ball-position data and a laptop running Node-RED or Python. Students work with one axis in this lab before applying the same architecture to the two-axis prototype.

### Part A — Replay the sensor data (40 minutes)

Use timestamped samples, including a missed detection. The following dataset is synthetic.

| Time (ms) | Measured $x$ (mm) | Detection valid |
|---:|---:|---|
| 0 | +30 | Yes |
| 100 | +12 | Yes |
| 200 | +4 | Yes |
| 300 | — | No |
| 400 | −8 | Yes |

1. Read each sample and compute the error for valid measurements.
2. Store and display the latest position, error, and status.
3. Use the $\pm5$ mm tolerance to classify each sample. When detection is missing, report **Tracking Lost** and issue no new corrective command.
4. Verify the expected status sequence: **Off Target → Off Target → On Target → Tracking Lost → Off Target**.

### Part B — Close the loop in simulation (40 minutes)

Start a simple virtual plant at $x=+30$ mm. For each valid sample outside the target band, request a move of up to 10 mm toward the center. Inside the band, request zero movement. The teaching model updates the position using $x_{k+1}=x_k+u_k$, where $u_k$ is a simulated displacement in millimeters per step.

1. Feed the updated position back into the measurement input.
2. Check that the ideal trajectory is $+30 \rightarrow +20 \rightarrow +10 \rightarrow 0$ mm.
3. Repeat the run with one missing measurement. Verify that the virtual plant holds its position for that step and correction resumes when valid data returns.

**Key observation:** Replayed samples follow a fixed sequence. In the simulated loop, the applied command changes the next sample. The simple motion model illustrates that feedback relationship. A later lab will model the real ball and plate dynamics.

### Lab submission (10 minutes)

Submit an annotated **5C diagram**, a **replay log** showing the tracking-loss case, and a **simulation trace** showing how the applied command changes the next position. Assess whether each function is mapped correctly, the tracking-loss behavior is verified, and students can explain the difference between replay and feedback.

## 4. Individual check (15 minutes)

**Exit question:** A dashboard shows that the ball is outside the target band. The controller selects a correction, and the simulator applies it. Which two 5C levels carry out those last two steps?

**Expected answer:** **Cognition** selects the correction. **Configuration** applies it.
