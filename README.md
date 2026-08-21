# multi-sensor-servo-control-stm32
🌡️ Multi-sensor embedded system using STM32F446RE for intelligent servo control based on temperature, light intensity, distance sensing, and manual input with AUTO/MANUAL operating modes.
# 🌍 Multi-Sensor Environmental Monitoring and Intelligent Servo Control using STM32F446RE

## 📖 About the Project

This project is a real-time embedded system developed using the STM32F446RE microcontroller. The system monitors environmental conditions using multiple sensors and intelligently controls a servo motor based on sensor inputs and operating modes.

The project combines temperature sensing, light detection, distance measurement, and manual control to create an adaptive automation system. It supports both AUTO and MANUAL operating modes and demonstrates real-time embedded decision-making using interrupts, ADC, PWM, and UART communication.

## ✨ Features

* 🌡️ Temperature monitoring using DHT11 sensor
* 📏 Distance detection using HC-SR04 ultrasonic sensor
* 💡 Light intensity sensing using LDR module
* 🎛️ Manual servo control using potentiometer
* 🔄 AUTO and MANUAL operating modes
* ⚡ Real-time task scheduling using timer interrupts
* 📡 UART terminal monitoring and debugging
* 🎯 Intelligent priority-based servo control
* 🛠️ PWM-based servo motor control


## 🛠️ Components Used

* STM32F446RE Nucleo Board
* HC-SR04 Ultrasonic Sensor
* DHT11 Temperature Sensor
* LDR Sensor Module
* SG90 Servo Motor
* Potentiometer Module
* Push Button
* UART to USB Converter
* Li-Ion Battery
* Buck Converter
* Breadboard & Jumper Wires


## 💻 Software & Tools

* STM32CubeIDE
* Embedded C
* STM32 HAL Drivers
* UART Communication
* PWM Configuration
* ADC with Interrupts
* Timer Interrupt Scheduling

---

## ⚙️ How It Works

The system continuously reads data from multiple sensors and controls the servo motor based on predefined conditions.

### AUTO Mode

* If an object is detected within 10 cm using the ultrasonic sensor, the servo moves to 90° immediately.
* If the environment is dark, the servo moves to 0°.
* If the temperature exceeds 30°C, the servo moves to 180°.
* Otherwise, the servo angle changes dynamically based on light intensity.

### MANUAL Mode

In manual mode, the potentiometer directly controls the servo angle from 0° to 180°.

The push button is used to switch between AUTO and MANUAL modes.


## 📡 Sensor Logic

| Condition                    | Servo Position |
| ---------------------------- | -------------- |
| Object detected < 10 cm      | 90°            |
| Dark environment             | 0°             |
| Temperature ≥ 31°C           | 180°           |
| Manual potentiometer control | 0° – 180°      |


## 🧠 Key Concepts Used

* Embedded Systems
* Real-Time Scheduling
* Timer Interrupts
* ADC with Interrupt Handling
* PWM Servo Control
* UART Debugging
* Multi-Sensor Integration
* GPIO & EXTI Interrupts
* Embedded C Programming

## 🚀 Future Improvements

* IoT cloud integration
* Mobile application monitoring
* Wireless sensor connectivity
* OLED/LCD display support
* PCB implementation
* AI-based environmental prediction


## 📈 Results

* Successful multi-sensor integration achieved
* Stable real-time servo control implemented
* Reliable AUTO/MANUAL mode switching
* Accurate distance and temperature monitoring
* Smooth PWM-based servo operation
* Real-time UART data monitoring completed successfully


## 🧪 Functional Testing Performed

* Power-On Stability Test
* Multi-Sensor Influence Test
* Ultrasonic Priority Override Test
* AUTO/MANUAL Mode Switching Test
* Manual Override Testing
* Stress and Response Observation


## 📚 Learning Outcomes

* STM32 peripheral configuration
* Timer scheduling techniques
* UART communication and debugging
* PWM signal generation
* ADC interrupt handling
* Multi-sensor embedded system design
* Real-time decision-making implementation


## 🎯 Applications

* Smart environmental monitoring systems
* Industrial automation
* Smart robotics
* Adaptive control systems
* IoT embedded applications
* Sensor-based automation projects


## 👨‍💻 Author

Harshitha S
Electronics & Communication Engineering

