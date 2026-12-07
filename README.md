# RC-car
# Bluetooth Controlled Obstacle Avoiding Robot Car (Arduino)

A robot car built on Arduino UNO that I control from my smartphone over Bluetooth. An ultrasonic sensor mounted on a servo motor scans the surroundings and detects obstacles, which helps the car avoid collisions.

## Features

- Wireless control from a smartphone over Bluetooth
- Forward, backward, left, right and stop
- Obstacle detection using an ultrasonic sensor (HC-SR04)
- Servo motor rotates the sensor to scan different directions
- Four DC motors controlled through a motor driver board

## Hardware

- Arduino UNO
- Motor driver board
- 4 DC motors
- Servo motor
- Ultrasonic sensor (HC-SR04)
- Bluetooth module (HC-05 / HC-06)
- 7.4V battery holder and power switch

## Software

- Arduino IDE
- Embedded C/C++
- Libraries: Servo.h, NewPing.h, SoftwareSerial.h
- Bluetooth mobile app to send commands

## How it works

**Bluetooth control:** The phone app sends a movement command. The Bluetooth module passes it to the Arduino, and the Arduino tells the motor driver how to run the four motors.

**Obstacle detection:** The ultrasonic sensor sends out sound waves and measures how long the echo takes to come back, which gives the distance to an obstacle. The servo turns the sensor to scan different directions, and the Arduino stops the car or changes its direction when an obstacle is close.

## How to run

1. Open the .ino file in the Arduino IDE.
2. Install the NewPing library from Sketch > Include Library > Manage Libraries.
3. Select Arduino UNO as the board and the correct port, then upload.
4. Switch on the robot and pair your phone with the Bluetooth module.
5. Connect from the Bluetooth app and drive the car
