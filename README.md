# ⚡ Smart Energy-Saving Room System
### Automatic Lighting Control Using LDR and PIR Sensors

<p align="center">
  An Arduino UNO-based smart lighting automation system that reduces unnecessary electricity consumption using ambient light sensing and human motion detection.
</p>

---

## 📌 Overview

The **Smart Energy-Saving Room System** is an embedded electronics project designed to automate room lighting based on environmental conditions and human presence.

The system combines an **LDR (Light Dependent Resistor)** and a **PIR (Passive Infrared) Motion Sensor** with an Arduino UNO microcontroller.

It automatically controls an LED according to two conditions:

- **Bright Room:** Light remains OFF.
- **Dark Room + Motion Detected:** Light turns ON.
- **Dark Room + No Motion:** Light turns OFF after a preset delay.

The project demonstrates a simple, affordable, and practical approach to energy conservation through sensor-based automation.

## ✨ Features

- 🌞 Automatic ambient light detection using LDR.
- 🚶 Human movement detection using PIR sensor.
- 💡 Automatic LED ON/OFF control.
- ⏱️ Automatic switch-off after inactivity.
- ⚙️ Adjustable light threshold.
- 🔌 Standalone operation without internet connectivity.
- 📊 Real-time sensor monitoring through Serial Monitor.
- ♻️ Energy-efficient lighting automation.

## 🛠️ Technologies & Components

| Component | Purpose |
|---|---|
| Arduino UNO | Main controller |
| LDR Sensor | Detects ambient brightness |
| PIR Sensor | Detects human movement |
| LED | Represents room lighting |
| Resistors | Circuit connections and current limiting |
| Breadboard | Circuit prototyping |
| Jumper Wires | Electrical connections |
| Arduino IDE | Programming and uploading code |
| Embedded C/C++ | Programming language |

## ⚙️ Working Principle

The system continuously reads the LDR and PIR sensor values.

1. The LDR measures the surrounding light intensity.
2. The PIR sensor detects human movement.
3. Arduino processes both sensor inputs.
4. If the room is bright, the LED remains OFF.
5. If the room is dark and movement is detected, the LED turns ON.
6. If movement stops, a timer starts.
7. After the configured delay, the LED automatically turns OFF.

### System Logic

```text
        START
          |
          v
   Read LDR and PIR
          |
          v
    Is Room Dark?
       /     \
     NO       YES
     |         |
  LED OFF   Check PIR
               |
          Motion Detected?
             /     \
           YES      NO
            |        |
         LED ON   Check Timer
            |        |
       Reset Timer   |
            |     Delay Expired?
            |        |
            |      LED OFF
            |        |
            +--------+
                 |
              REPEAT
```

## 🔌 Circuit Connections

| Component | Arduino UNO Pin |
|---|---|
| LDR Voltage Divider | A0 |
| PIR VCC | 5V |
| PIR GND | GND |
| PIR OUT | D2 |
| LED Control | D13 |

**Note:** Refer to the actual circuit configuration when connecting the components.

## 💻 Software Requirements

- Arduino IDE
- Arduino UNO board
- USB cable
- Arduino C/C++ programming environment

## 🚀 Installation & Setup

**Step 1:** Clone this repository.

```bash
git clone https://github.com/yuvi91827-afk/Smart-Energy-Saving-Room-System.git
```

**Step 2:** Open the project folder.

```bash
cd Smart-Energy-Saving-Room-System
```

**Step 3:** Open the Arduino source code in Arduino IDE.

**Step 4:** Connect your Arduino UNO using a USB cable.

**Step 5:** Select the correct board and COM port.

**Step 6:** Upload the code to the Arduino UNO.

**Step 7:** Open Serial Monitor to observe sensor readings.

## 🧪 Testing & Results

The system was tested under different lighting and movement conditions.

| Test Condition | Expected LED Status |
|---|---|
| Bright room, no movement | OFF |
| Bright room, movement detected | OFF |
| Dark room, no movement | OFF |
| Dark room, movement detected | ON |
| Dark room, movement stops | OFF after delay |

The prototype demonstrated the expected automatic lighting behaviour across the documented test cases.

## 🌍 Applications

- Smart homes
- Classrooms and lecture rooms
- Office cabins
- Corridors and staircases
- Laboratories
- Utility rooms

## 🔮 Future Improvements

- IoT-based remote monitoring.
- Mobile application integration.
- OLED display for sensor readings.
- Multiple-room lighting automation.
- Adjustable settings through a user interface.
- Energy consumption monitoring.

## 📚 Learning Outcomes

Through this project, practical knowledge was gained in:

- Arduino UNO programming.
- Analog and digital sensor interfacing.
- LDR voltage-divider circuits.
- PIR motion detection.
- Conditional logic and automation.
- Embedded C/C++ programming.
- Hardware prototyping and testing.

## 👨‍💻 Author

**Yuvraj Singh**

B.Tech – Computer Science and Engineering (AI & ML)  
K.R. Mangalam University, Gurgaon

- GitHub: [@yuvi91827-afk](https://github.com/yuvi91827-afk)
- Project: Smart Energy-Saving Room System

## 📄 Project Information

| Detail | Information |
|---|---|
| Project Type | Electronics & Embedded Systems |
| Academic Year | 2026–2027 |
| Semester | First Semester |
| Controller | Arduino UNO |
| Programming | Embedded C/C++ |
| Domain | Smart Automation & Energy Conservation |

---

<p align="center">
  **Designed and Developed by Yuvraj Singh**
  
  ⭐ If you find this project interesting, consider giving this repository a star!
</p>
