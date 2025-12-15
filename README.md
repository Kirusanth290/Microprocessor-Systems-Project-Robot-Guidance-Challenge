# 🤖 COE538 Robot Guidance Challenge — eebot Maze Navigation (HCS12 Assembly)

This project implements a complete **maze navigation system** for the **eebot mobile robot** using **HCS12 Assembly**. The robot follows a taped guidance line through curves and S-turns, detects and handles **L-turns and T-junctions**, responds to **dead ends via bumper switches**, performs a **180° recovery turn**, and uses a **state-machine architecture** with modular subroutines for reliable real-world navigation. :contentReference[oaicite:0]{index=0}

---

## ✅ Project Overview

The maze is built from black floor tiles with red tape forming curves, junctions, intersections, and dead ends. The robot must:
- Track the tape accurately
- Recognize junction entry/exit
- Make navigation decisions at branches
- Detect dead ends using the **front bumper**, recover with a 180° turn, and continue navigating
- Provide runtime feedback using the **LCD**
- Support path retracing behavior after reaching the destination :contentReference[oaicite:1]{index=1}

---

## 🧠 System Design

### 🔧 Sensors + ADC Processing
- Uses the **guider board** with **six CdS photoresistors + paired LEDs**
- Sensors **A–D** are used to classify tape patterns (on-line, drift, junction patterns)
- The **E–F differential pair** acts as the primary **line-centering tracker**
- Sensors are read through a **74HC4051 multiplexer**, using **ADC channel AN1**
- Multiple conversions per reading are used to reduce noise and stabilize readings :contentReference[oaicite:2]{index=2}

### 🧭 State Machine Architecture
The core logic is implemented as a dispatcher-driven finite state machine with dedicated handlers, including:  
- `START` (initial alignment)  
- `FWD` (forward line tracking)  
- `LEFT_ALIGN` / `RIGHT_ALIGN` (steering correction)  
- `LEFT_TURN` / `RIGHT_TURN` (intersection pivots)  
- `REV_TURN` (180° recovery after front bumper)  
- `ALL_STOP` (stop state) :contentReference[oaicite:3]{index=3}

### 🖥️ LCD Debug/Telemetry
The LCD is used during development to display:
- Current state
- Sensor values
- Battery voltage
This makes debugging possible without a live debugger connection. :contentReference[oaicite:4]{index=4}

---

## 🔁 Junction Handling & Turning Logic

Two primary junction cases are handled:

### T-Junction Detection + Turn
Detected when both side sensors exceed thresholds while the front no longer sees tape. The robot pivots until the bow sensor re-acquires the tape. :contentReference[oaicite:5]{index=5}

### L-Turn Detection + Alignment
Occurs when only one side sensor crosses threshold and the bow sensor indicates no tape ahead. The robot pivots left/right until aligned. :contentReference[oaicite:6]{index=6}

Turning is controlled using **motor control routines and timer-based counters** (more consistent than fixed delays under changing battery levels). :contentReference[oaicite:7]{index=7}

---

## 🧱 Memory Layout & Organization

- Constants/equates (LCD commands, ports, ADC settings, state IDs) are defined at the top for readability.
- Variables (sensor readings, baselines/thresholds, counters, LCD buffers, current/next state) are stored starting at **RAM address `$3800`**. :contentReference[oaicite:8]{index=8}

---

## ⚙️ Setup & Usage (Typical Workflow)

1. **Assemble/build** the project in your HCS12 development environment (e.g., CodeWarrior setup used in COE538 labs).
2. **Flash to the eebot** and verify hardware:
   - Guider LEDs enabled
   - ADC configured and returning stable readings
   - LCD initializes correctly
3. **Calibrate sensors**:
   - Record baseline values
   - Set threshold/variance limits for stable tracking under real lighting conditions :contentReference[oaicite:9]{index=9}
4. Run the robot in the maze and observe LCD feedback for state transitions and sensor behavior.

---

## 🧩 Challenges Solved

Key engineering challenges addressed:
- **Sensor instability** due to lighting/surface/battery variance → baseline + variance thresholds
- **Over-rotation during turns** with fixed delays → sensor-driven alignment states
- **Slow reaction time** from long delays → removed non-critical delays while preserving stability
- **State transition bugs** → improved dispatcher/state updates for continuous operation :contentReference[oaicite:10]{index=10}

---

## 📁 Suggested Repository Structure

