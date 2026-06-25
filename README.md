# Reverse Car Parking Sensor 🚗🛡️

An electronics project designed to simulate a smart vehicle reverse parking assistant using infrared sensing technology and operational amplifiers as voltage comparators. This project was developed as part of the **ELP-101** curriculum.

---

## 📌 Project Overview

The **Reverse Car Parking Sensor** is an electronic circuit designed to detect the proximity of obstacles behind or near a vehicle. It provides visual indicators (LEDs) and an audible alert (Buzzer) that scale in intensity based on how close the obstacle is to the sensor array. This helps drivers gauge safe distances while parking or reversing.

### 🎯 Objectives
* Design and demonstrate a hardware-based proximity detection circuit.
* Interface active Infrared (IR) transmitter-receiver pairs with op-amp comparators.
* Implement a multi-stage sequential alerting system using LEDs and a buzzer.

---

## ⚙️ Hardware Components & Specifications

| S.No. | Component | Quantity | Purpose |
|:---:|---|:---:|---|
| 1 | **IC LM358** | 2 | Dual Operational Amplifier used as voltage comparators |
| 2 | **IR Pair (Tx/Rx)** | 1 | Infrared transmitter (LED) and receiver (Photodiode) pair |
| 3 | **10kΩ Potentiometer** | 3 | Adjusts the reference threshold voltages for different distance levels |
| 4 | **10kΩ Resistor** | 1 | Part of the IR receiver voltage divider circuit |
| 5 | **1kΩ Resistor** | 3 | Current limiting resistors for the LED indicators |
| 6 | **150Ω Resistor** | 1 | Current limiting resistor for the IR transmitter LED |
| 7 | **LEDs (Green)** | 3 | Visual distance indicators (Stages 1, 2, and 3) |
| 8 | **Buzzer** | 1 | Audible alert triggered at the closest threshold zone |
| 9 | **Breadboard** | 1 | Prototyping platform for circuit assembly |
| 10 | **9V Battery** | 1 | Direct current power supply source |

---

## 🔬 Working Principle & Theory

### 1. Active Infrared Sensing
The system utilizes an **Active IR Sensor Pair**:
* **IR Transmitter (Tx):** Continuously emits infrared light at a fixed wavelength invisible to the human eye.
* **IR Receiver (Rx):** A photodiode that receives the reflected IR light. When no obstacle is present, the light radiates into space and no reflection occurs. When an object enters the detection field, the emitted IR light bounces off the object's surface and strikes the receiver, dropping its resistance and altering the voltage output across its voltage divider network.

### 2. Multi-Stage Comparator Logic (IC LM358)
The **IC LM358** contains dual operational amplifiers configured as open-loop **Voltage Comparators**:
* The inverting terminal (`-`) of each comparator is connected to a dedicated **10kΩ Potentiometer**, establishing a fixed reference voltage ($V_{\text{ref1}}, V_{\text{ref2}}, V_{\text{ref3}}$).
* The non-inverting terminal (`+`) of all comparators receives the dynamic voltage signal ($V_{\text{sig}}$) from the IR receiver photodiode.
* **Logic:** $$\text{If } V_{\text{sig}} > V_{\text{ref}} \longrightarrow \text{Output is HIGH (~9V)} \longrightarrow \text{LED/Buzzer Activates}$$

$$\text{If } V_{\text{sig}} < V_{\text{ref}} \longrightarrow \text{Output is LOW (0V)} \longrightarrow \text{LED/Buzzer Deactivates}$$

By tuning the three independent potentiometers, the circuit is calibrated to trip at three distinct physical distance thresholds, establishing a proximity warning sequence as the target gets progressively closer.

---

## 📊 Alerting Sequence & System Behavior

As an obstacle approaches the sensor, the intensity of reflected infrared light increases, causing a sequential activation of indicators:

1. **Safe Zone (Far):** No indicators active.
2. **Caution Zone (Mid-Range):** The first threshold is breached; the first LED lights up.
3. **Warning Zone (Close):** The second threshold is breached; the second LED lights up.
4. **Danger Zone (Very Close):** The final threshold is crossed. The third LED illuminates, and the **Buzzer** triggers a loud audible alert to signal an immediate stop.

---

## ⚠️ Safety Precautions & Calibration

1. **Polarity Verification:** Double-check the polarity of the LEDs, Buzzer, and power rails before powering on to protect the components and ICs.
2. **Supply Isolated Assembly:** Ensure the 9V battery is disconnected whenever inserting, adjusting, or rearranging jumper wires or components on the breadboard.
3. **Optoelectronic Alignment:** Position the IR transmitter and receiver LEDs perfectly parallel with an appropriate optical barrier between them. This avoids direct optical crosstalk and ensures that the receiver only processes light reflected from actual external obstacles.
4. **Short-Circuit Prevention:** Keep component leads tidy and insulated to prevent accidental shorts that could damage the LM358 IC channels or power supply.

---

## 🚀 Alternative Extensions & Future Scope

The core architecture of this reflective IR-comparator circuit can be effortlessly modified or adapted for several automated systems:
* **Automatic Hand Sanitizer / Soap Dispenser:** Replacing the buzzer with a relay or transistor switches a DC liquid pump upon hand proximity.
* **Smart Waste Bin:** Actuating a small servo motor to lift the bin lid when a hand approaches.
* **Touchless Automatic Lighting:** Switching AC household lights on/off using a solid-state relay based on doorway motion tracking.

---

## 👥 Contributors
* **Nishanth V** (Roll No: 2024PH11142, Group 28)
* **Rajgowtham M** (Roll No: 2024MS10186, Group 27)
