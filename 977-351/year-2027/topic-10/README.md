# Topic 10 — CPS Integration and Fault Testing

**Design case** — Integrated two-axis ball-on-plate CPS  
**Suggested session** — 3 hours, including a 90-minute lab

In this topic, students integrate the camera tracker, local PD controller, servo actuators, digital twin, operator interface, and learned predictor. They then introduce one fault at a time and check **what the controller does, what the operator sees, and how the system recovers**. The results become part of the evidence for the Week 12 capstone.

## Learning outcomes

By the end of the session, students can:

1. Integrate sensing, control, actuation, telemetry, and monitoring through defined interfaces.
2. Distinguish a fault in the local feedback loop from a fault in dashboard telemetry.
3. Test the CPS under tracking loss, telemetry delay, a missed prediction deadline, and actuator saturation.
4. Use timestamped logs to determine whether the system meets its fault-response and recovery requirements.

## 1. Mini-lecture — Define how the integrated system should behave (45 minutes)

The **local control loop** uses fresh camera estimates to compute bounded servo commands. The **monitoring path** sends status to the dashboard and digital twin. These paths can fail independently. A dashboard may show stale data while the local controller continues to receive valid measurements and balance the ball.

| Condition | Expected local behavior | Expected monitoring behavior |
|---|---|---|
| **Camera tracking lost** | When the tracking timeout is reached, suspend automatic balancing and command the calibrated level position. Resume only when the required estimates are valid and the operator requests **Resume Automatic**. | Show a tracking fault, mark the last position as stale, and indicate when the rig is ready to resume. |
| **Dashboard telemetry delayed** | Continue local control while valid camera data arrive. | Flag stale data and distinguish the last reported state from the current system state. |
| **AI prediction misses its deadline** | Use conventional PD for that update if the required measurements remain valid. | Log the missed deadline and the fallback action. |
| **Requested tilt exceeds a calibrated limit** | Clamp the command to the allowed range. | Record the requested tilt, the applied tilt command, and the saturation flag. |

## 2. Worked example — Trace a tracking timeout (30 minutes)

Suppose the controller updates every **50 ms**, declares a tracking fault when the last valid measurement is **150 ms old or older**, and receives its last valid frame at $t=0$.

| Time | Event | Expected response |
|---|---|---|
| 50 ms | First expected frame is missing | Record the missing frame. Do not calculate a new correction from a reused measurement. |
| 100 ms | The next frame is also missing | Continue monitoring the age of the last valid measurement. |
| 150 ms | Measurement age reaches the timeout | Enter **Fault**, suspend automatic balancing, and command the calibrated level position. |
| After tracking returns | Fresh position and velocity estimates become valid | Indicate **Ready to resume**. Wait for the operator’s **Resume Automatic** command. |

Ask students to identify which timestamps prove the response occurred as specified. The log needs the **last valid frame**, the **fault transition**, and the **level command**. A dashboard screenshot alone cannot establish their order or timing.

## 3. Lab 11 — Integrate the CPS and inject faults (90 minutes)

**Materials:** Ball-on-plate rig, Week 6 controller, Week 7 digital twin, Week 8 operator interface, Week 10 predictor, and a timestamped logger.

| Part | Activity | Evidence to record |
|---|---|---|
| **A. Integrate and verify normal operation (20 min)** | Connect the tracker, controller, servos, dashboard, and twin. Record a normal balancing trial. Check that units, timestamps, validity flags, and operating modes agree across components. | System diagram and a baseline trace. |
| **B. Test tracking loss and telemetry delay (25 min)** | In one trial, suppress camera measurements long enough to trigger the tracking timeout. In a separate trial, delay only the dashboard telemetry. Restore each data path and observe recovery. | Fault detection time, controller response, dashboard status, and recovery sequence for each trial. |
| **C. Test AI fallback and command saturation (25 min)** | Delay the predictor result past one control deadline and verify that conventional PD runs for that update. Test a command outside the configured tilt range using the virtual rig or a bench test with the ball removed. | Deadline and fallback log, plus requested and clamped commands. |
| **D. Repeat, diagnose, and document (20 min)** | Repeat a failed or inconsistent test. Trace the first unexpected event, correct the cause if time permits, and rerun the same test under the same conditions. | A pass/fail matrix with the evidence and any unresolved failures. |

**Suggested test record:** For each trial, record the injected fault, expected behavior, observed behavior, response time, recovery time, pass/fail result, and the relevant log timestamp.

**Lab submission:** An integrated prototype demonstration, a fault-test matrix, and annotated logs for the four fault conditions. Assess whether students can isolate each fault, explain the system’s response, and support each pass/fail decision with evidence. Carry unresolved failures into Week 12 as explicit limits on the prototype’s demonstration claims.

## 4. Individual check (15 minutes)

**Exit question:** The dashboard reports stale ball-position data while the local controller still receives fresh camera measurements. What should the controller and dashboard do?

**Expected answer:** The controller should continue local feedback control while its measurements remain valid. The dashboard should flag its own data as stale and show the last update time so the operator can distinguish a monitoring fault from a tracking fault.
