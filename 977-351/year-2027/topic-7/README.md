# Topic 7 — Industry 5.0 and Human-Centered Operation

**Design case** — Operator interface for the ball-on-plate CPS  
**Suggested session** — 3 hours, including a 90-minute lab

In the topic 6, students built the feedback controller. In Week 7, they used a digital twin to observe and test it. In Week 8, they design the **operator interface** so a person can tell what the system is doing, intervene when tracking fails, and deliberately resume operation after recovery.

## Learning outcomes

By the end of the session, students can:

1. Explain how **human centricity, resilience, and sustainability** apply to a CPS.
2. Design an interface that clearly communicates operating mode, tracking status, and available actions.
3. Implement and test transitions between **Automatic**, **Manual**, and **Fault** modes.
4. Evaluate the interface through an operator task and use the results to improve it.

## 1. Mini-lecture — The operator’s role in a CPS (45 minutes)

The European Commission describes Industry 5.0 through three pillars: **human centricity, resilience, and sustainability**. In this lab, students turn each pillar into an observable design requirement for the ball-on-plate rig. [European Commission — Industry 5.0](https://research-and-innovation.ec.europa.eu/research-area/industrial-research-and-innovation/industry-50_en)

| Pillar | Design question | Ball-on-plate application |
|---|---|---|
| **Human centricity** | Can the operator understand and influence the system? | Display the current mode, measured ball position, target, and tracking status. Show whether an operator command was accepted or rejected. |
| **Resilience** | What happens when a measurement or subsystem fails? | Detect tracking loss, suspend automatic balancing, command the calibrated level position, and guide the operator through recovery. |
| **Sustainability** | Can the system avoid unnecessary actuation while completing the same task? | Compare a defined idle policy with continuous balancing during the same idle period. Measure electrical energy if instrumentation is available. Otherwise, report actuator command activity as a separate measure. |

## 2. Worked example — Recover from tracking loss (30 minutes)

The ball is being balanced in **Automatic** mode when the camera loses sight of it.

1. The local controller detects that the tracking timeout has elapsed. It suspends balancing, commands the plate to its calibrated level position, and enters **Fault** mode.
2. The interface displays **“Tracking lost. Automatic balancing paused.”** It marks the last position as stale and tells the operator to restore the camera view.
3. Once valid measurements return, the interface displays **“Tracking restored. Ready to resume.”** The controller resumes balancing only after the operator selects **Resume Automatic** and the required measurements are valid.

Ask students to compare **“Sensor error”** with **“Tracking lost. Restore the camera view.”** Discuss which message helps an unfamiliar operator recover and what confirmation the interface should provide after they act.

## 3. Lab 7 — Design and test the operator interface (90 minutes)

**Materials:** Ball-on-plate rig, Week 6 local controller, camera tracker, and a dashboard or local interface. Node-RED can be used for monitoring and operator controls, with the feedback loop running locally on the rig.

| Part | Activity | Evidence to record |
|---|---|---|
| **A. Design for the operator (15 min)** | Define three tasks: identify the current mode, switch to bounded manual control, and recover from tracking loss. Sketch the information and controls needed for each task. | Interface sketch and a state-transition table. |
| **B. Build the interface (30 min)** | Display mode, target, ball position, tracking validity, and data age. Add **Manual**, **Pause Balancing**, and **Resume Automatic** controls. In Manual mode, apply only bounded operator tilt commands. Give the local Fault state priority over dashboard commands. | Working interface and a log of accepted and rejected commands. |
| **C. Test fault and recovery (25 min)** | Ask a student from another team to operate the rig using the interface. Briefly obscure the camera, attempt to resume while tracking is invalid, then restore tracking and complete recovery. | Task completion, recovery time, any requests for help, and evidence that early resume was rejected. |
| **D. Evaluate and revise (20 min)** | Improve one confusing label, alert, or control based on the operator trial. Compare actuator activity during a fixed idle interval under continuous balancing and the chosen idle policy. | Before-and-after interface change, actuator activity or measured energy, and one trade-off introduced by the idle policy. |

**Lab submission:** The working interface, mode-transition table, fault-and-recovery log, and a brief justification of one change driven by operator feedback. Assess whether the interface reports the true system state, rejects commands that conflict with that state, and helps the operator recover without coaching.

## 4. Individual check (15 minutes)

**Exit question:** The camera has reacquired the ball after a tracking fault. What two conditions should the controller check before resuming automatic balancing?

**Expected answer:** The required position and velocity estimates must be fresh and valid, and the operator must explicitly request **Resume Automatic**.
