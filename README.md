# Tactical Flight Controller Tester

A desktop diagnostic tool that shows the live health and behaviour of a drone flight controller in one dashboard.

![Universal FC tester in demo mode](universal-fc-tester.png)

*All screenshots are taken in demo mode with simulated telemetry.*

## About the project
A flight controller is the main board of a drone. It reads the motion sensors and drives the motors. This tool presents what the controller reports as clear visual panels, so a technician can check motors, attitude, sensors and power on a single screen.

The universal version switches between two controller families:

• **Stack FC (MSP):** FPV controllers running Betaflight or iNav<br>
• **Non-stack FC (MAVLink):** controllers that communicate over MAVLink

## What each panel shows
• **Motor array:** quad-X layout with motor position, spin direction, output level and armed state<br>
• **Attitude / HSI:** artificial horizon, heading tape, roll, pitch and heading<br>
• **Sensor suite:** gyroscope and accelerometer readings<br>
• **Sensor health:** status indicators for gyro, accelerometer, barometer, magnetometer, GPS and rangefinder<br>
• **Mission telemetry:** battery voltage, current, consumption, signal strength, altitude and vertical speed<br>
• **Stabilisation test:** start and end controls with roll, nose and yaw indicators<br>
• **Link status and event log:** connection details, errors, uptime and system messages

## AEROSCOPE: latest version
The newest generation of the tester, rebuilt as the **AEROSCOPE** diagnostic console with a live 3D airframe view that mirrors the drone's orientation and motor output, alongside an artificial horizon, motor array, IMU scope and a guided stabilisation test.

![AEROSCOPE console in demo mode](aeroscope-console.png)

[▶ Watch the AEROSCOPE demo (30 s, no audio)](aeroscope-demo.mp4)

• **Airframe status:** 3D model with live orientation, nose marker and per-motor output<br>
• **System readiness:** link, attitude, IMU, motor outputs, gyro and accelerometer, I2C errors<br>
• **Stabilisation test:** guided roll, nose and yaw checks with a live target scope<br>
• **IMU scope:** gyro rate and acceleration traces<br>
• **Telemetry:** voltage, current, consumption, signal strength, altitude and vertical speed

## Earlier variants

### FPV flight controller tester (MSP)
![FPV FC tester in demo mode](fpv-fc-tester.png)

### Drone flight controller tester (MAVLink)
![Drone FC tester in demo mode](drone-fc-tester.png)

## Technology
Python, Tkinter, MSP, MAVLink

## Source code
The source code is private. A demonstration is available on request.

## Author
Designed and developed by **Subhamoy Paul**<br>
GitHub: [7he-Lychnobit3-CyborG](https://github.com/7he-Lychnobit3-CyborG)

Copyright (c) 2026 Subhamoy Paul. All rights reserved.

## Contact
📞 **Phone:** [+91 72783 18398](tel:+917278318398)<br>
📧 **Email:** [subhamoy.paul7278318398@gmail.com](mailto:subhamoy.paul7278318398@gmail.com)<br>
💼 **LinkedIn:** [Subhamoy Paul](https://www.linkedin.com/in/subhamoy-paul-b65179294)
