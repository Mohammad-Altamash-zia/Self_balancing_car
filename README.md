# Arduino Self-Balancing Robot

A custom-built, two-wheel self-balancing robot powered by an Arduino Uno. This project was built entirely from scratch **without using any pre-written balancing libraries**. All IMU data filtering, PID control math, and motor mixing logic were written manually.

## Project Video

https://www.linkedin.com/posts/mohammad-altamash-zia-398a9a301_robotics-arduino-engineering-ugcPost-7488622562852315136-sxwi/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAE05pqQBWP28VEA7EOhHNlAFtzIjqFqSsP8

## Hardware Components
* **Microcontroller:** Arduino Uno
* **IMU Sensor:** MPU6050 (Accelerometer + Gyroscope)
* **Motor Drivers:** 2x BTS7960 (Capable of handling the high current draw)
* **Motors:** 12V High-Torque Johnson Gear Motors
* **Power:** Custom 3S Li-ion Battery Pack
* **Voltage Regulation:** LM2596 Buck Converter (Steps down battery voltage for the logic circuits)
* **Wheels:** 10cm diameter x 2cm width custom wheels
* **Wireless Control:** HC-05 Bluetooth Module 

## How the Code Works

### 1. The Complementary Filter
The MPU6050 provides raw accelerometer and gyroscope data. Accelerometers are very noisy when vibrating, and gyroscopes drift over time. This code uses a **Complementary Filter** to fuse these two readings together, providing a highly accurate, real-time tilt angle at roughly 100Hz.

### 2. The Custom PID Loop
The core of the robot is a standard Proportional-Integral-Derivative (PID) loop. 
* **Kp (Proportional):** Acts as the "muscle," instantly pushing back when the robot tilts.
* **Ki (Integral):** Acts as the "memory," eliminating slow, long-term drift. *Note: An anti-windup constraint was added to prevent runaway acceleration.*
* **Kd (Derivative):** Acts as the "brakes," dampening the physical oscillations to stop violent shaking.

### 3. Bluetooth Locomotion
Driving a balancing robot is not like driving an RC car. You cannot simply command the wheels to spin forward, or the robot will fall flat on its face. Instead, Bluetooth commands (sent via an RC app over SoftwareSerial) dynamically change the `targetAngle`. 
To drive forward, the Arduino tells the PID loop to balance at a slightly tilted forward angle. The robot drives the wheels to "catch" the fall, resulting in forward motion!

## Known Limitations & Hardware Realities
* **No Wheel Encoders:** Because this system relies entirely on IMU tilt data and lacks wheel encoders, it does not know its actual position on the floor. 
* **Bluetooth Maneuverability:** Without encoders measuring exact wheel speed, turning sharply or stopping abruptly via Bluetooth can cause the PID loop to destabilize. The robot will balance perfectly on its own, but aggressive RC driving will result in an eventual wipeout! 

## Basic Wiring Guide
* **MPU6050:** Uses Hardware I2C (SDA -> A4, SCL -> A5)
* **HC-05 Bluetooth:** Uses SoftwareSerial (TX -> Pin 10, RX -> Pin 11) to keep the Hardware Serial (Pins 0/1) free for debugging and code uploads.
* **BTS7960:** Left and Right PWM pins mapped to Uno's hardware PWM outputs (Pins 3, 5, 6, 9).

## Author
**Mohammad Altamash Zia** 
Computer Science Engineering Student & Robotics Enthusiast. 
Feel free to reach out or contribute!
