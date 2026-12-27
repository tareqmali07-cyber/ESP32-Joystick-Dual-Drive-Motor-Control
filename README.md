# 🏎️ ESP32 Dual Motor Control with Joystick

An embedded dual-actuator control system powered by the **ESP32 Dev Module**. The system provides real-time steering and propulsion control using a 2-axis Analog Joystick, featuring a **28BYJ-48 Stepper Motor** (via ULN2003 driver) for precision steering, a **DC Motor** (via L293D H-Bridge) for directional drive, a joystick dead zone, and a separate motor supply to help prevent ESP32 brownouts.

## 🎬 Project Demo

![System Demo](schematics/demo.gif)

---

## 📌 Features

* **Multi-Actuator Dual Driver Setup**: Concurrent control of a Stepper Motor (Steering) using ULN2003 and a DC Motor (Propulsion) using L293D.
* **Joystick Dead Zone**: Fixed thresholds stop the motors from creeping around the measured center values (`~1830` X-axis / `~1908` Y-axis).
* **Separate Motor Supply**: The motors use an external 5V supply that shares a common ground with the ESP32, so motor current does not come from the board.
* **Coil Power Saving**: The stepper coils are switched off when the joystick is centered, which reduces heat and power draw.
* **Stop Button**: While the joystick button is held, the DC motor stops and the stepper coils are switched off. The button is checked once per loop.

---

## 🛠️ Hardware Requirements

| Component | Quantity | Description / Specification |
| :--- | :---: | :--- |
| **ESP32 DevKit V1** | 1 | 32-bit Microcontroller Board |
| **28BYJ-48 Stepper Motor** | 1 | 5V Unipolar Stepper Motor |
| **ULN2003 Driver Board** | 1 | Darlington Transistor Array Module for Stepper Motor |
| **DC Gear Motor** | 1 | 3–6V DC Motor (Propulsion) |
| **L293D H-Bridge IC** | 1 | Quadruple High-Current Half-H Driver IC |
| **2-Axis Joystick Module** | 1 | Dual Analog Potentiometers (VRx/VRy) + Tactile Switch |
| **External Power Supply** | 1 | Regulated 5V / 2A Bench Power Supply |
| **Breadboard & Jumpers** | — | Interconnection Wires & Prototyping Board |

---

## 🔌 Circuit Pinout Connections

### **1. 2-Axis Joystick Module**
* **VCC** → ESP32 **`3.3V`** *(Regulated Logic Line)*
* **GND** → ESP32 **`GND`**
* **VRx (X-Axis)** → ESP32 **`GPIO 34`** *(Analog Input)*
* **VRy (Y-Axis)** → ESP32 **`GPIO 35`** *(Analog Input)*
* **SW (Switch)** → ESP32 **`GPIO 32`** *(Internal Pull-Up enabled)*

### **2. Stepper Motor Driver (ULN2003)**
* **IN1** → ESP32 **`GPIO 18`**
* **IN2** → ESP32 **`GPIO 19`**
* **IN3** → ESP32 **`GPIO 13`**
* **IN4** → ESP32 **`GPIO 12`**
* **VCC (+)** → External Power Supply **`+5V`**
* **GND (-)** → External Power Supply **`GND`** & ESP32 **`GND`** *(Common Ground)*

### **3. DC Motor Driver (L293D IC)**
* **Pin 1 (Enable 1,2)** → ESP32 **`GPIO 14`** *(PWM Speed Control)*
* **Pin 2 (Input 1)** → ESP32 **`GPIO 27`**
* **Pin 7 (Input 2)** → ESP32 **`GPIO 26`**
* **Pin 3 (Output 1)** → DC Motor Terminal A
* **Pin 6 (Output 2)** → DC Motor Terminal B
* **Pin 16 (VCC1 Logic)** → **`5V`** *(the L293D logic supply is specified from 4.5V)*
* **Pin 8 (VCC2 Motor)** → External Power Supply **`+5V`**
* **Pins 4, 5, 12, 13 (GND)** → Common **`GND`**

---
 
## 📐 Circuit Diagrams & Setup

> The wiring diagrams are illustrations. If a diagram and the pinout list differ, follow the pinout list and the code.

| 2D Schematic Diagram | 2D Circuit View | Real Hardware Setup |
| :---: | :---: | :---: |
| ![Circuit Schematic](schematics/circuit_diagram.png) | ![Circuit Image](schematics/circuit_image.png) | ![Real Setup](schematics/circuit_real.jpeg) |

* 📄 Download Bill of Materials: [components.csv](schematics/components.csv)

---

## 📂 Project Structure

```text
ESP32 Joystick Dual Drive Motor Control/
├── .gitignore
├── README.md
├── src/
│   └── main/
│       └── main.ino
└── schematics/
    ├── circuit_diagram.png
    ├── circuit_image.png
    ├── circuit_real.jpeg
    ├── components.csv
    └── demo.gif
```
---
 
## 🚀 How to Run & Setup

1. **Hardware Assembly**: Connect all hardware components according to the Circuit Pinout Connections section above. Ensure a **Common Ground (GND)** is shared across the ESP32 and external 5V power supply.
2. **Install Required Libraries**: Open Arduino IDE, navigate to `Tools > Manage Libraries`, search for and install:
* **Stepper** (Built-in Arduino library for motor control)
* **ESP32 Board Package** (via `Tools > Board > Boards Manager`)


3. **Upload Code**:
* Connect your ESP32 board to your computer via USB cable.
* Open `src/main/main.ino` in Arduino IDE.
* Select **ESP32 Dev Module** under `Tools > Board > ESP32 Arduino`.
* Select your corresponding COM Port under `Tools > Port`.
* Click the **Upload** button (or press `Ctrl + U`).

---

## 💻 Source Code

The full sketch is in [`src/main/main.ino`](src/main/main.ino).
