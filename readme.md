# PID Temperature Controller on STM32 NUCLEO-F767ZI

## Overview

This project implements a precise temperature control system built on the STM32 NUCLEO-F767ZI development board. The system uses a PID (Proportional-Integral-Derivative) control algorithm to regulate the temperature of a ceramic heating resistor. The temperature setpoint can be adjusted via UART commands or a physical rotary encoder. Temperature feedback is displayed on a 16x2 LCD and transmitted over UART. The project includes a Python script for live data logging and visualization.

---

## Key Features

- Temperature setpoint adjustable via UART or rotary encoder (default 20℃)  
- Real-time temperature monitoring on LCD and serial terminal  
- Software-implemented PID control for accurate temperature regulation  
- MOSFET switching controls the ceramic heating resistor  
- BMP280 digital temperature sensor using I2C communication  
- Python-based live data logging and graphing  

---

## Hardware Components

- STM32 NUCLEO-F767ZI Development Board  
- 22Ω, 5W Ceramic Heating Resistor  
- 5.7V / 800mA AC/DC Power Supply  
- MB102 Power Supply Module  
- IRF520N MOSFET Transistor  
- BMP280 Digital Temperature Sensor (I2C Interface)  
- Rotary Encoder  
- LCD 1602A Display  

---

## System Architecture

- BMP280 sensor reads current temperature and passes data to STM32 via I2C  
- STM32 runs PID algorithm and calculates heater output  
- Output controls MOSFET which switches heater resistor power  
- User inputs setpoint via rotary encoder or UART commands  
- LCD and UART provide real-time temperature and setpoint feedback  


---
## Electrical schematics
[Schematics](./Screens_pdfs_txts/Schematics.pdf)

## Photos
![](Screens_pdfs_txts/Fot_3.png)
![](Screens_pdfs_txts/Test_y.png)


## Getting Started

### Prerequisites

- STM32CubeIDE or equivalent STM32 development environment  
- Python 3.x with matplotlib  
- UART terminal software (e.g., PuTTY)  

### Installation

1. Clone or download this repository.  
2. Import the project into STM32CubeIDE and build the firmware.  
3. Flash the firmware onto the NUCLEO-F767ZI board.  
4. Connect hardware components following the schematics.  
5. Run the Python logging script during device operation.  

---

## Usage

- Adjust the temperature setpoint with rotary encoder or UART input.  
- Watch live temperature on LCD and serial monitor.  
- The PID controller maintains temperature automatically.  
- Log and visualize temperature trends with the Python script.  

---

## Challenges and Learnings

- PID tuning to avoid oscillation and overshoot  
- Reliable I2C sensor communication  
- Real-time control loop management using hardware timers  
- Integration with Python for data visualization  

---

## Future Improvements

- Wireless connectivity for remote control and monitoring  
- AI-based adaptive PID tuning  
- Multi-zone temperature management  
- Industrial edge computing integration  

---

## Acknowledgements

- STM32 NUCLEO Development Platform  
- BMP280 Sensor Libraries and Documentation  
- Python matplotlib for visualization  






