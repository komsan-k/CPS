# Topic 8 — Society 5.0 and Infrastructure Applications

**Design case** — Applying ball-on-plate CPS concepts to campus water-supply monitoring  
**Suggested session** — 3 hours, including a 90-minute lab

In the topic 7, students designed an interface for the person operating the ball-on-plate rig. In Week 9, they broaden the design question: **How can a CPS support the people who depend on an infrastructure service?** They use the rig’s sensing, control, and fault-handling concepts to design and test a simulated campus water-tank system.

## Learning outcomes

By the end of the session, students can:

1. Explain how Society 5.0 connects cyber and physical systems to societal needs.
2. Translate a stakeholder’s infrastructure problem into a measurable service requirement.
3. Map sensing, control, and fault handling from the ball-on-plate rig to a water-tank CPS and explain the limits of that analogy.
4. Test a stakeholder-facing display using normal operation, increased demand, and missing sensor data.

## 1. Mini-lecture — From equipment performance to service outcomes (45 minutes)

Japan’s Cabinet Office describes **Society 5.0** as a human-centered vision that integrates cyberspace and physical space to address social challenges alongside economic development. For the campus case, the design begins with **reliable water availability and useful information for the people affected**. Sensors, software, and control are selected to support that service. [Cabinet Office, Government of Japan — Society 5.0](https://www8.cao.go.jp/cstp/english/society5_0/)

| CPS function | Ball-on-plate rig | Simulated campus water tank |
|---|---|---|
| **Sense** | Camera measures ball position | Level sensor estimates the amount of water available |
| **Decide** | Controller calculates a tilt correction | Controller decides whether to start or stop a refill pump |
| **Act** | Servos tilt the plate | Pump adds water |
| **Handle disturbances** | An external push changes ball motion | Increased demand drains the tank faster |
| **Communicate** | Operator sees the target, position, and tracking status | Facilities staff see water level, pump state, and sensor freshness. Building users see a service status and any action they need to take. |

Both systems use feedback and must handle unreliable measurements. Their dynamics differ. The ball can move in two axes and has momentum. The tank stores water, and its level changes according to the balance between inflow and consumption. Students transfer the **sensing and control structure** and choose a control rule suited to the tank.

## 2. Worked example — Respond to rising demand (30 minutes)

Consider an illustrative **100 L tank**. The controller checks water volume every **30 seconds**, turns the pump **on at or below 55 L**, and turns it **off at or above 65 L**. Between these thresholds, it retains the previous pump state.

| Time | What happens | Water volume | Controller decision |
|---|---|---:|---|
| 0 s | Demand rises to 8 L/min. The pump is off. | 58 L | Keep the pump off. |
| 30 s | The building uses 4 L. | 54 L | Start the pump. |
| 60 s | The pump supplies 12 L/min while demand remains at 8 L/min. The net gain is 2 L in 30 s. | 56 L | Keep the pump on until the upper threshold is reached. |

The two thresholds provide **hysteresis**. Ask students what the display should show if the sensor stops reporting at 60 s. The last recorded volume may still be useful as history, but the current service status should show **“Level unavailable”** or **“Last updated at …”** rather than presenting 56 L as a live reading.

## 3. Lab 8 — Design a stakeholder-facing infrastructure CPS (90 minutes)

**Materials:** Week 8 operator interface as a reference, a laptop with Node-RED, Python, or a spreadsheet, and the simulated tank scenario above.

| Part | Activity | Evidence to record |
|---|---|---|
| **A. Define the service need (15 min)** | Identify the needs of facilities staff and building users. Write one measurable requirement, such as limiting how long the tank remains below a minimum service level during a demand surge. | Stakeholder needs, acceptance criterion, and CPS mapping diagram. |
| **B. Build the simulated tank (25 min)** | Update water volume at each time step using inflow minus consumption. Implement the two-threshold pump controller and log water volume, pump state, and demand. | A trace showing the pump response to a demand change. |
| **C. Build two status views (25 min)** | Show facilities staff the measured level, pump state, last update time, and fault status. Give building users a plain-language service message with any required action. Use text alongside color indicators. | Screenshots or sketches of both views and a brief explanation of the information each audience needs. |
| **D. Test and interpret results (25 min)** | Run three scenarios: normal demand, a demand surge, and stale sensor data. Ask another team to identify the service status and next action from the display. | Test results against the acceptance criterion, peer feedback, and one interface revision. |

**Lab submission:** The tank model or flow, a ball-on-plate-to-infrastructure mapping, the two status views, and a short test report. Assess whether the design addresses the stakeholder need, distinguishes low water from missing data, and supports the service claim with test evidence from the simulation.

## 4. Individual check (15 minutes)

**Exit question:** The last reported volume was 62 L, but the sensor has stopped updating. What should facilities staff and building users see?

**Expected answer:** Facilities staff should see the last known volume, its timestamp, and a sensor fault. Building users should see that current service status cannot be confirmed and what action to take if they need assistance.
