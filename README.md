# Autonomous-maze-solving-robot
Arduino Nano Based Autonomous Maze Solving Robot using Ultrasonic sensors, MPU6050 IMU sensor and PID control for stable navigation

OVERVIEW
We made this project for Mindbend(National level techfest of SVNIT Surat). It all started with a simple motivation of making something worth remembering later. We made this working robot in just 15 days and it required lots of sleepless nights, tons of caliberations, huge amount of iterations and lots of frustations. We had a lot of fun building this project and after we came back to ahmedabad from surat, something in us changed. we were more patient, we were more confident and we had learnt alot in this duration.

FEATURES
- Wall-following navigation (left/right strategy)
- Ultrasonic-based obstacle detection
- IMU-based drift correction
- PID control for stable motion
- Differential drive using motor driver

WORKING PRINCIPLE
The robot continuously measures distannce of the right and left hand walls using ultrasonic sensor. This helps us achieve two things 1) maintaining center of the path 2) to help take turns.
How does it help take turns? suppose left sensor is showing 15 cm distance and right showing 45 cm that means there is a path on the right side. similarly for left side. If there is a deadend, then all three sensors will have distance less than 15 cm, it will indicate to take 180 degree U-Turn. And if there are paths on both sides, then based on the wall following algorithm, it will prioritise turning in one direction. we made both left and right hand following algorithms. The IMU also helps in stable movement and accurate 90 deg and 180 deg turns.

COMPONENTS USED
- Arduino Nano  
- Ultrasonic Sensors (HC-SR04)  
- MPU6050 IMU  
- BTS 7960 Motor Driver 
- N20 motors and wheels  
- 12V Power Supply

IMAGES
<img width="1280" height="853" alt="80bfe264-2a03-4cd6-8b3a-0f02c34dd1a1" src="https://github.com/user-attachments/assets/6ab86267-9889-464c-bc7e-200f272fcd0f" /> <img width="1280" height="853" alt="1d887554-db9e-4cbb-9c9a-82ce2f177cc4" src="https://github.com/user-attachments/assets/61a953bc-d4e7-4bc6-9039-27b451ad33c9" />

DOCUMENTATION
https://drive.google.com/file/d/117_JaCmXsMUnbXBRAV3D4wU2f9y1ZJ_g/view?usp=drivesdk

Author
Suyash Mishra
