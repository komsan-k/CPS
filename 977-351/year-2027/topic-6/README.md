# Topic 6 — Digital Twin and Virtual Testing

**Design case** — Two-axis ball-on-plate CPS  
**Suggested session** — 3 hours, including a 90-minute lab

In the topic 5, students tuned a feedback controller on the physical plate. In Week 7, they build a **digital twin** that uses measured ball position, estimated velocity, and plate tilt commands to predict motion. They check the model against a separate physical trial, then use it to test a controller adjustment before trying that change on the rig.

## Learning outcomes

By the end of the session, students can:

1. Explain how measurements synchronize a digital twin with a physical CPS.
2. Fit a discrete-time motion model using recorded ball-on-plate data.
3. Validate predictions on separate trials and identify conditions where the model becomes unreliable.
4. Compare two controller settings virtually and justify which setting to take forward for physical testing.

## 1. Mini-lecture — What makes the model a digital twin? (45 minutes)

The Week 3 simulation generated its own ball positions. In Week 7, the model is **linked to the physical rig through timestamped measurements**. Students first use recorded trials to fit and validate the model, then use live telemetry to update the twin’s state. Model accuracy must be judged against the decision the twin supports. A model that predicts short movements near the center may need further validation before it can support decisions near the plate’s limits. [NIST — Credibility Consideration for Digital Twins in Manufacturing](https://www.nist.gov/publications/credibility-consideration-digital-twins-manufacturing)

| Activity | Ball-on-plate example |
|---|---|
| **Synchronize** | Update the twin’s current position and velocity from a fresh, valid camera estimate. |
| **Predict** | Use the current state and plate tilt input to estimate the next position. |
| **Validate** | Compare the prediction with the next physical measurement. For longer forecasts, let the model run for several steps before updating it with measured data. |
| **Test virtually** | Run the current and candidate controllers from the same starting conditions and compare their performance. |

Use **measured plate tilt** as the model input when available. If the Week 6 logs contain only **commanded tilt**, use it as an approximation and document that actuator lag and tracking error may affect the predictions.

## 2. Worked example — Predict the next ball position (30 minutes)

Start with one axis. Let $x$ be position in millimeters, $v$ velocity in mm/s, $\theta$ tilt in degrees, and $T$ the measured sample interval in seconds. A simple model assumes acceleration is approximately constant over one sample interval:

$$
a_k=b\theta_k-cv_k,\qquad
v_{k+1}=v_k+a_kT,\qquad
x_{k+1}=x_k+v_kT+\tfrac12 a_kT^2.
$$

The coefficients $b$ and $c$ represent tilt response and damping. For illustration, take $x_k=20$ mm, $v_k=-10$ mm/s, $\theta_k=-1^\circ$, $T=0.10$ s, $b=50$ mm/s² per degree, and $c=0.5$ s⁻¹.

- **Acceleration** — $a_k=-45$ mm/s².
- **Predicted velocity** — $v_{k+1}=-14.5$ mm/s.
- **Predicted position** — $x_{k+1}\approx18.78$ mm.

A constant-velocity baseline predicts **19.00 mm**. The next camera measurement shows which prediction is closer for this step. Students assess the models over complete trials before drawing conclusions.

## 3. Lab 7 — Build, validate, and use the twin (90 minutes)

**Materials:** Week 6 timestamped control logs, a live connection to the ball-on-plate rig, and Python or equivalent modeling software.

| Part | Activity | Evidence to record |
|---|---|---|
| **A. Prepare the data (15 min)** | Align position, velocity, and tilt with their timestamps. Identify invalid tracking samples and set aside at least one complete trial for validation before fitting. | Data fields, trial split, and whether tilt was measured or commanded. |
| **B. Fit and validate the model (30 min)** | Estimate the one-axis coefficients from the fitting trials. On the held-out trial, compare one-step predictions with a constant-velocity baseline. Then start from a measured state and predict several steps without replacing the predicted state with camera data. | Measured and predicted trajectories, position RMSE for both models, and an example of model error growing over multiple steps. |
| **C. Synchronize with the rig (20 min)** | Feed live position, velocity, and tilt data into the twin. Display measured position and the latest prediction. Flag stale or missing measurements and pause synchronization until fresh, valid data arrive. | A live trace with an example of tracking loss and recovery. |
| **D. Test a controller adjustment virtually (25 min)** | Compare the Week 6 PD settings with one candidate change, such as increasing $K_d$. Use the same starting position, target, update period, disturbance, and tilt limits for both. | A comparison of overshoot, settling time, and time spent at the tilt limit. State whether the evidence supports a physical trial of the candidate setting. |

**Lab submission:** The model and fitted coefficients, a held-out validation plot, a live synchronization trace, and a short comparison of the two controller settings. Assess whether students used separate fitting and validation trials, reported prediction error, and justified their recommendation within the conditions they tested.

## 4. Individual check (15 minutes)

**Exit question:** A twin has low one-step prediction error when it receives a fresh camera update every frame, but its simulated trajectory soon drifts when those updates are withheld. Can you use the one-step result alone to choose a new PD gain?

**Expected answer:** No. The camera updates correct the twin’s state each step and can hide errors that accumulate during a longer simulation. Check whether the model predicts the closed-loop response over the time needed to compare controller settings.
