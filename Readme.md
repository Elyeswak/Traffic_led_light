# 🚦 Arduino Traffic Light Controller

A microcontroller-based traffic light system using Arduino that simulates real-world traffic signal timing and sequencing. This project demonstrates **digital output control**, **sequential logic**, and **timing management** — fundamental concepts in automation and control systems engineering.

![Project Photo](photos/traffic-light-setup.jpg)

> ▶ [Watch demo video on YouTube](YOUR_YOUTUBE_LINK_HERE)

---

## 📋 Project Overview

This project replicates a standard traffic light cycle using LEDs controlled by an Arduino. The system manages the state transitions between Red, Yellow, and Green signals with realistic timing intervals, following the same sequential logic used in real traffic control systems worldwide.

**Key engineering concepts demonstrated:**
- Digital I/O pin control and current limiting
- Finite State Machine (FSM) design pattern
- Sequential timing and delay management
- LED circuit design with appropriate resistor sizing

---

## 🔧 Components Used

| Component | Quantity | Purpose |
|-----------|----------|---------|
| Arduino Uno/Nano | 1 | Microcontroller — manages timing and pin outputs |
| Red LED (5mm) | 1 | Stop signal |
| Yellow LED (5mm) | 1 | Caution / transition signal |
| Green LED (5mm) | 1 | Go signal |
| 220Ω Resistors | 3 | Current limiting — protects LEDs from overcurrent |
| Breadboard | 1 | Prototyping platform |
| Jumper wires | ~6 | Electrical connections |
| USB cable | 1 | Power supply and programming |

---

## ⚡ Circuit Diagram

<!-- Replace with your actual Tinkercad or Fritzing diagram -->
![Circuit Diagram](diagrams/traffic-light-circuit.png)

### Wiring Summary

```
Arduino Pin 4  → 220Ω Resistor → Red LED    → GND
Arduino Pin 3  → 220Ω Resistor → Yellow LED → GND
Arduino Pin 2  → 220Ω Resistor → Green LED  → GND
```

Each LED is connected in series with a 220Ω resistor to limit current. At 5V supply:
- Forward voltage of LED ≈ 2V
- Current = (5V - 2V) / 220Ω ≈ 13.6 mA (safe operating range for standard LEDs)

---

## 🔬 How It Works

The traffic light operates as a **Finite State Machine (FSM)** with four states:

1. **RED state** (Stop) — Red LED ON for 5 seconds. All other LEDs OFF.
2. **RED+YELLOW state** (Prepare to go) — Red and Yellow LEDs ON together for 2 seconds. Signals that green is coming.
3. **GREEN state** (Go) — Green LED ON for 5 seconds. All other LEDs OFF.
4. **YELLOW state** (Caution) — Yellow LED ON for 2 seconds. Warns that red is coming.

After State 4, the system loops back to State 1, creating a continuous cycle.

### Signal Timing Table

| State | Red | Yellow | Green | Duration |
|-------|-----|--------|-------|----------|
| 1 — Stop | ON | OFF | OFF | 5 sec |
| 2 — Prepare | ON | ON | OFF | 2 sec |
| 3 — Go | OFF | OFF | ON | 5 sec |
| 4 — Caution | OFF | ON | OFF | 2 sec |

Total cycle time: **14 seconds**

---

## 📊 Algorithm Flowchart

```mermaid
flowchart TD
    A([🔌 System Power ON]) --> B[Initialize pins 2, 3, 4 as OUTPUT]
    B --> C[Set all LEDs OFF]
    C --> D[🔴 STATE 1: RED ON]
    D --> E[Wait 5 seconds]
    E --> F[🔴🟡 STATE 2: RED + YELLOW ON]
    F --> G[Wait 2 seconds]
    G --> H[Turn OFF Red and Yellow]
    H --> I[🟢 STATE 3: GREEN ON]
    I --> J[Wait 5 seconds]
    J --> K[Turn OFF Green]
    K --> L[🟡 STATE 4: YELLOW ON]
    L --> M[Wait 2 seconds]
    M --> N[Turn OFF Yellow]
    N --> D

    style D fill:#ff4444,color:#fff
    style F fill:#ff8800,color:#fff
    style I fill:#22cc22,color:#fff
    style L fill:#ffcc00,color:#000
```

---

## 💡 Challenges & What I Learned

- **Current limiting is essential**: Without the 220Ω resistors, the LEDs would draw excessive current from the Arduino pins (max 40mA per pin) and could damage both the LEDs and the microcontroller. I calculated the appropriate resistor value using Ohm's Law: R = (Vsupply - Vled) / Iled.

- **State machine thinking**: Rather than writing messy nested if-statements, I structured the code as a sequential state machine — each state has a clear entry condition, action, and exit condition. This is the same design pattern used in **industrial PLC programming** and **automation control systems**.

- **Timing considerations**: In a real traffic controller, `delay()` blocks the entire processor. Professional systems use **non-blocking timing** (like `millis()`) to allow the controller to handle multiple tasks simultaneously (e.g., pedestrian buttons, sensor inputs). This project helped me understand why real-time control systems avoid blocking operations.

---

## 🔮 Possible Improvements

- Add a **pedestrian crossing button** using a push button and interrupt handling
- Implement **non-blocking timing** with `millis()` instead of `delay()`
- Add a **second set of LEDs** for a cross-street intersection
- Connect a **7-segment display** to show countdown timer
- Implement **sensor-based adaptive timing** (longer green for busier direction)

---

## 🛠 Built With

- **Hardware**: Arduino Uno, LEDs, resistors, breadboard
- **Software**: Arduino IDE
- **Language**: C/C++ (Arduino framework)
- **Circuit design**: Tinkercad Circuits

---

## 👤 Author

**Elyes Kabous**
- Software Engineer transitioning to Electrical & Electronic Engineering
- Building hands-on electronics projects to bridge software and hardware skills
- 📧 ilyes.kabous@gmail.com
- 🔗 [GitHub Profile](https://github.com/YOUR_USERNAME)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).