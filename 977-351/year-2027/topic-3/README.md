# Topic 3 — Sensing and State Estimation

**Design case** — Camera-based sensing for the ball-on-plate CPS  
**Suggested session** — 3 hours, including a 90-minute lab

In the topic 2, students replayed ball-position data through the 5C architecture. In Week 4, they produce that data themselves. They use a camera to locate the ball, convert the measurement from pixels to millimeters, and estimate its velocity. The resulting measurements will support the feedback controller in a later week.

## Learning outcomes

By the end of the session, students can:

1. Convert image coordinates into plate coordinates using known reference points.
2. Estimate the ball’s position and velocity from timestamped camera measurements.
3. Compare raw and filtered estimates in terms of measurement noise and response delay.
4. Measure localization error, report missed detections, and flag invalid estimates for the controller.

## 1. Mini-lecture — From camera frames to system state (45 minutes)

The camera provides an image. A detection algorithm estimates the ball center in **pixel coordinates** $(u,v)$. A geometric mapping converts that observation to **plate coordinates** $(x,y)$ in millimeters. Successive measurements then provide an estimate of velocity $(v_x,v_y)$.

| Step | Ball-on-plate implementation |
|---|---|
| **Acquire** | Capture a frame and record its timestamp. |
| **Detect** | Use color or brightness segmentation to locate the ball and flag frames with no reliable detection. |
| **Map** | Convert the detected center from pixels to millimeters relative to the plate center. |
| **Estimate** | Filter the position measurements and estimate velocity from changes between valid observations. |
| **Report** | Publish position, velocity, timestamp, and validity flags so the controller can check the data before using it. |

A **planar homography** maps corresponding points between the camera image and the plate plane. Start with at least four well-spaced reference points on a level plate, then check the mapping using other known positions. The camera sees the ball’s center above the plate surface, so mapping that center to the plate is an approximation. If the camera is fixed to the frame while the plate tilts, check the error at representative tilts before using the same mapping for control. [OpenCV: Basic concepts of the homography](https://legacy-docs.opencv.org/4.x/d9/dab/tutorial_homography.html)

## 2. Worked example — Estimate velocity (30 minutes)

Two valid observations give the following plate coordinates:

| Timestamp | $x$ | $y$ |
|---|---:|---:|
| 0.10 s | 30 mm | 20 mm |
| 0.20 s | 34 mm | 19 mm |

Using the measured interval of $0.10$ s:

$$
\hat v_x=\frac{34-30}{0.10}=40\ \text{mm/s},
\qquad
\hat v_y=\frac{19-20}{0.10}=-10\ \text{mm/s}.
$$

The ball is moving in the positive $x$ and negative $y$ directions. Use the **actual elapsed time** between samples because camera frame intervals can vary. A missed detection makes the current measurement invalid. After a long gap, wait for two fresh valid samples before estimating velocity again.

Ask students why a stationary ball can still appear to have a nonzero estimated velocity. Small frame-to-frame position errors can be amplified when divided by a short time interval.

## 3. Lab 4 — Track the ball and estimate its motion (90 minutes)

**Materials:** Ball-on-plate rig, fixed overhead camera, a ruler or labeled calibration grid, and a laptop with Python and OpenCV. An instructor-provided video with calibration points and timestamps can support the same analysis.

| Part | Activity | Evidence to record |
|---|---|---|
| **A. Calibrate the camera (25 min)** | Mark the plate center, positive axes, and at least four known reference points. Compute the pixel-to-plate mapping with the plate level. Place the ball at additional known locations that were excluded from calibration. | A calibration image, estimated coordinates, and localization error in millimeters at each check point. |
| **B. Detect and log the ball (20 min)** | Record a stationary trial and a rolling trial. Detect the ball center in each frame and log the estimated position and detection status. Briefly obscure the ball to test the validity flag. | A timestamped log and the number of missed detections. Report deliberate occlusions separately from misses during normal operation. |
| **C. Filter and estimate velocity (30 min)** | Compare raw positions with positions from a moving-average or exponential filter. Estimate velocity using timestamps. Use the stationary trial to compare noise and the rolling trial to observe any lag. | Raw and filtered position plots, a velocity plot, and an explanation of the noise–delay trade-off. |
| **D. Verify and report (15 min)** | Check the tracking output at a representative nonzero plate tilt. Verify that tracking loss is visible in the output and that velocity estimation resumes after fresh valid samples arrive. | A short pass/fail record and a recommendation for the estimator settings to carry forward. |

**Suggested log fields:** `timestamp_s`, `x_mm`, `y_mm`, `vx_mm_s`, `vy_mm_s`, `position_valid`, `velocity_valid`.

**Lab submission:** A calibration image, the timestamped data log, a table of localization errors, and plots comparing raw and filtered estimates. Assess calibration accuracy, correct use of units and timestamps, treatment of missing measurements, and the student’s justification for the chosen filter.

## 4. Individual check (15 minutes)

**Exit question:** The filtered position looks smoother, but it follows the moving ball with a visible delay. Why could that matter when the plate is under feedback control?

**Expected answer:** The controller acts on an estimate that lags behind the ball. A correction can arrive too late and increase overshoot, so the filter must balance noise reduction against delay.
