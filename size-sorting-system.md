[← Back to Portfolio Home](README.md)

# Automated Size-Sorting Conveyor Belt System
**Hardware & Tools:** Arduino Uno, C/C++, Dual IR Sensors, 12V DC Gear Motor, MG995 Servo Motors, L298N Motor Driver

<img src="assets/Size%20Sorting/SS%201.jpg" width="600" alt="Conveyor Belt System Overview">

### Project Overview
Designed and built an automated size-sorting conveyor belt mechanism combining mechanical fabrication with embedded control. The system uses dual infrared (IR) sensors to detect incoming objects and classify their size profile. Upon detection, the conveyor briefly halts while the microcontroller processes the sensor timing data and triggers calibrated servo diverters to route each item into its designated collection bin.

### Key Technical Highlights
- **Power Isolation & Stability:** Engineered separate power rails for the 12V DC conveyor drive motor and the Arduino Uno logic circuit to prevent voltage drops and electrical noise resets during actuation.
- **Precision Actuation:** Positioned MG995 high-torque servo motors at calculated intervals along the belt track, synchronized via timing delays to divert objects smoothly without throughput bottlenecks.
- **End-to-End Integration:** Merged mechanical belt alignment, sensor mounting, and embedded C/C++ state-machine logic into a compact industrial automation prototype.

### Project Gallery
<img src="assets/Size%20Sorting/SS%202.jpg" width="400" alt="Conveyor Mechanism Detail"> <img src="assets/Size%20Sorting/SS%203.jpg" width="400" alt="Electronics and Wiring Setup">
