# Topic 9 — Physical AI for Sensing and Control

**Design case** — AI-assisted ball-on-plate CPS  
**Suggested session** — 3 hours, including a 90-minute lab

In the topic 5, students built a PD controller. In Week 7, they used a digital twin to predict ball motion and test controller changes. In Week 10, they train a **one-step ball-motion predictor** from physical measurements and test whether its predictions help the existing controller. The central question is **whether a more accurate prediction leads to better control on the rig**.

## Learning outcomes

By the end of the session, students can:

1. Build a supervised learning dataset from timestamped ball position, velocity, and plate tilt.
2. Compare a learned predictor with a constant-velocity baseline on unseen trials.
3. Integrate the predictor into the feedback loop while preserving the controller’s operating limits and tracking-loss response.
4. Use prediction error, inference time, and closed-loop test results to judge whether the AI feature adds value.

## 1. Mini-lecture — Where does AI enter the feedback loop? (45 minutes)

The **camera and state estimator** provide the latest ball position and velocity. The **learned predictor** estimates where the ball will be one control interval later. The **PD controller** can use that estimate to calculate the position error. The derivative term still uses the measured velocity estimate, and the same calibrated tilt limits apply in every test.

| Component | Ball-on-plate implementation |
|---|---|
| **Input** | Latest position $x_k$, estimated velocity $v_k$, and the tilt already being applied or its latest command. |
| **Training target** | Measured position $x_{k+1}$ from the next valid, regularly timed sample in the same trial. |
| **Baseline** | Constant-velocity prediction, $\hat{x}_{k+1}=x_k+v_kT$, where $T$ is the nominal control interval. |
| **Learned predictor** | A small regression model that learns a correction to the baseline from the current state and tilt. |
| **Fallback** | If the predictor is late or unavailable and tracking remains valid, use conventional PD. If tracking becomes stale, use the existing tracking-loss response. |

Keep **complete runs** together when splitting data for training, validation, and testing. Adjacent samples from the same run share the same motion history. A run-based split tests whether the predictor generalizes to a genuinely separate trial. [scikit-learn — GroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html)

## 2. Worked example — Predict one step ahead (30 minutes)

At the current update, the ball is at $12$ mm and moving toward the target at $-20$ mm/s. The control interval is $T=0.05$ s.

$$
\hat{x}_{\text{baseline}}=12+(-20)(0.05)=11.0\ \text{mm}.
$$

Suppose the learned model predicts an additional displacement of $-0.3$ mm. Its prediction is **10.7 mm**. If the next camera measurement is **10.8 mm**, the absolute error is **0.2 mm** for the baseline and **0.1 mm** for the learned model. This example illustrates how to score a prediction. The lab checks whether the improvement persists across held-out runs and affects actual control performance.

## 3. Lab 10 — Train, evaluate, and test the predictor (90 minutes)

**Materials:** Ball-on-plate rig, Week 6 PD controller, timestamped motion logs, and Python with a regression library. Start with one axis so the effect of the predictor is easier to isolate.

| Part | Activity | Evidence to record |
|---|---|---|
| **A. Prepare the data (20 min)** | Pair each valid input sample with its next measured position. Exclude pairs that cross a trial boundary, a tracking gap, or an unusually long sample interval. Split the data by complete runs before training. | Input fields, prediction interval, and the runs assigned to each split. |
| **B. Train and evaluate (25 min)** | Fit a small regression model to predict the difference between the measured next position and the constant-velocity prediction. Compare both predictors on the same held-out trials. | Mean absolute error in millimeters, a prediction plot, and an example where the learned model performs poorly. |
| **C. Integrate and verify timing (20 min)** | Feed the predicted position to the proportional term while keeping the PD gains, measured velocity estimate, and tilt limits fixed. Measure inference time and test the response to a late prediction and to missing camera data. | Measured processing time relative to the update interval and a record of both fallback tests. |
| **D. Compare closed-loop performance (25 min)** | Run repeated releases from the same marked offsets using conventional PD, constant-velocity-assisted PD, and learned-predictor-assisted PD. Use the same starting conditions and command limits for all three. | Position error, overshoot, settling time, and the number of late predictions or fallback events for each configuration. |

**Lab submission:** The trained model, a held-out prediction comparison, and a closed-loop results table. Recommend whether to use the learned predictor based on **control performance and timing**, alongside prediction accuracy. If the evidence shows no consistent control benefit, report the conditions under which conventional PD remains preferable.

## 4. Individual check (15 minutes)

**Exit question:** The learned predictor reduces average position error on held-out trials, but it occasionally finishes after the controller’s update deadline. Should the controller wait for it?

**Expected answer:** Keep the scheduled control update. If a fresh measurement is available, use conventional PD for that step. Log the missed deadline and include it when judging whether the AI feature improves the CPS.
