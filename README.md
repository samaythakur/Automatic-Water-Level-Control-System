# Automatic-Water-Level-Control-System

<!-- summary -->
# Summary

- **Problem:** Tanks overflow when someone forgets to switch off the pump.
- **What I did:** In a team of four, I wrote the Arduino code and the report, and shared the wiring and testing.
- **Result:** A bench prototype that reacts to "full" and "empty" distances.
- **Limit:** It was tested on a bench, not on a real tank.
- **Tools:** Arduino Uno, ESP8266, ultrasonic sensor, C/C++

<!-- demo -->
# Demo

[![Bench test with a yellow card held under the ultrasonic sensor](images/demo.gif)](https://samaythakur.vercel.app/media/water_video.mp4)

*Bench test, sped up 3 times. A card stands in for the water surface. [Watch the full video](https://samaythakur.vercel.app/media/water_video.mp4).*

![Arduino, ultrasonic sensor and pump on the bench](images/setup.jpg)

*The setup on the bench. Read the [report](Report/Report.pdf).*

# Project Overview
- Developed an Automatic Water Level Control System using Ultrasonic Sensors, Arduino Uno/ESP8266, and automated pump control mechanisms.
- Designed a real-time water level monitoring system based on ultrasonic wave reflection and non-contact distance measurement principles.
- Implemented threshold-based automatic pump ON/OFF control using microcontroller-based signal processing and control logic.
- Used two limits (full at 20 cm or less, empty at 50 cm or more) so the pump does not switch on and off around one level.
- Applied embedded systems concepts for efficient water management, automation, and reduced manual intervention.
- Explored future-ready features such as IoT integration, remote monitoring, advanced analytics, and energy-efficient system design.

# Project Flowchart
1. Ultrasonic sensor emits ultrasonic waves toward the water surface.
2. Reflected waves are received back by the sensor.
3. Microcontroller calculates the distance and determines the water level.
4. Water level is compared with predefined upper and lower threshold values.
5. If water level is below lower threshold:
   - Pump turns ON
   - Tank starts filling
6. If water level reaches upper threshold:
   - Pump turns OFF
   - Overflow is prevented
7. System continuously monitors and updates water level automatically in real time.

# Results & Conclusion
- Successfully demonstrated an automated water level monitoring and pump control system using ultrasonic sensing technology.
- Measured distance without the sensor touching the water. Readings were not logged, so accuracy is not stated.
- In the recorded bench demo, a card was used in place of the water surface.
- Reduced manual intervention by automating pump operation based on predefined threshold levels.
- Future work: dry-run protection, fault detection, a backup float switch, and testing on a real tank.
- Possible uses after further testing: residential tanks, irrigation systems, and industrial liquid monitoring.
- Concluded that integrating ultrasonic sensors with microcontrollers and IoT technologies can significantly improve water conservation, operational efficiency, and smart water management systems.
