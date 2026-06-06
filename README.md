# 💡 Potentiometer Project with a Bulb



![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)




![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?style=for-the-badge&logo=micropython&logoColor=white)




![Embedded Systems](https://img.shields.io/badge/Embedded%20Systems-FF6F00?style=for-the-badge&logo=embarcadero&logoColor=white)



> Control the brightness of an LED in real-time using a 
> potentiometer and Raspberry Pi Pico with MicroPython.

---

## 📌 About The Project

This project demonstrates **PWM (Pulse Width Modulation)** based 
LED brightness control. By rotating the potentiometer knob, 
the analog value changes and the LED brightness adjusts 
instantly — from fully OFF to fully bright.

---

## ⚙️ How It Works

1. Potentiometer connected to Raspberry Pi Pico ADC pin
2. Pico reads analog value (0–65535)
3. Value is mapped to PWM duty cycle (0–100%)
4. LED brightness changes in real-time as knob rotates
5. Rotate left = dimmer, Rotate right = brighter

---

## 🛠️ Components Used

| Component | Purpose |
|---|---|
| Raspberry Pi Pico | Main microcontroller |
| Potentiometer | Analog input (brightness control) |
| LED / Bulb | Output (brightness display) |
| Resistor (330Ω) | LED current limiting |
| Jumper Wires | Connections |
| Breadboard | Circuit building |

---

## 🔌 Circuit Connection

| Potentiometer | Raspberry Pi Pico |
|---|---|
| VCC | 3.3V |
| GND | GND |
| Signal | GP26 (ADC0) |

| LED | Raspberry Pi Pico |
|---|---|
| Anode (+) | GP15 (PWM) |
| Cathode (-) | GND (via resistor) |

---

## 💻 Technologies Used

- **Language:** MicroPython
- **Hardware:** Raspberry Pi Pico
- **Concept:** ADC Reading + PWM Control

---

## 🚀 How To Run

1. Clone this repository
2. Install **Thonny IDE** on your computer
3. Connect Raspberry Pi Pico via USB
4. Open Thonny → select MicroPython (Raspberry Pi Pico)
5. Open the `.py` file from this repo
6. Click **Run** button
7. Rotate the potentiometer and watch LED brightness change!

---

## 📸 Output

> Rotating potentiometer clockwise = LED gets brighter
> Rotating potentiometer anticlockwise = LED gets dimmer

---

## 👩‍💻 Author

**Morla Hemasri**
[

![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)

](https://www.linkedin.com/in/hemasri-morla-b25017380)

---

⭐ *If you found this useful, please star this repository!*
