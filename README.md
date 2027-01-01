# Automatic Water Level Control System

This Arduino-based control system measures the water level in a tank with a non-contact ultrasonic sensor and operates the pump automatically at set limits. In a bench test, it responded correctly at both the full and empty limits.

[Report](Report/Report.pdf) | [Video](https://samaythakur.vercel.app/media/water_video.mp4) | [Project page](https://samaythakur.vercel.app/#water-level-control)

| Made for | When | Team | Tools |
|---|---|---|---|
| CPS & IoT internship, MSRIT | August 2024 | 4 students | Arduino Uno, ultrasonic sensor, small pump, C/C++ |

## Demonstration

[![Bench test with a yellow card held under the ultrasonic sensor](images/demo.gif)](https://samaythakur.vercel.app/media/water_video.mp4)

*Bench test, sped up 3 times. A card stands in for the water surface. [Watch the full video](https://samaythakur.vercel.app/media/water_video.mp4).*

![Arduino, ultrasonic sensor and pump on the bench](images/setup.jpg)

*The setup on the bench.*

## Introduction

Water pumps are often left running after a tank is full, which causes overflow and wastes water. The aim was to stop the pump when the tank is full and start it when the tank is empty, without a person watching it and without the sensor touching the water.

It was completed by a team of four during a CPS and IoT internship at M.S. Ramaiah Institute of Technology. I wrote the Arduino code and the report, and I shared the wiring and testing.

## Approach

Pump control needs only one measurement, which is the distance between the sensor above the tank and the water surface. Because sound travels at a known speed, the travel time of an echo gives this distance. A short distance means a full tank, and a long distance means an empty one.

## System design

The sensor sends an ultrasonic pulse, and the Arduino Uno measures the time until the echo returns. The distance is then compared with two limits.

| Distance | Meaning | What the code does |
|---|---|---|
| **20 cm or less** | Full | Sends the signal to stop the pump |
| **Between 20 and 50 cm** | In between | Keeps the previous state |
| **50 cm or more** | Empty | Sends the signal to run the pump |

With a single limit, small waves would switch the pump on and off again and again. The use of separate on and off points is called hysteresis.

## Results

The prototype responded correctly at both limits in a bench test that used a card in place of the water surface. The individual readings were not recorded, so the accuracy cannot be stated.

## Limitations and future work

Sensors of this type often cannot measure distances below 20 to 25 cm, so the “full” limit lies too close to the sensor. Each decision uses only one reading, so a single wrong echo can switch the pump.

Future work would move the “full” limit to about 30 cm, combine several readings for each decision, and give a warning when no echo returns. The system would then be tested on a real tank with a backup float switch.

## Conclusion

The bench test shows that two limits work for controlling the pump automatically. It also shows that the measuring range of a sensor must be checked before the limits are chosen.

The [project page](https://samaythakur.vercel.app/#water-level-control) gives the complete explanation, with pictures and references.

## Technical details

Select a line to open it.

<details>
<summary><b>A worked example</b></summary>

- The echo takes 1,160 microseconds.
- Distance = 1,160 × 0.01723 = about 20 cm.
- 20 cm or less means full, so the pump switches off.

</details>

<details>
<summary><b>Pins used</b></summary>

| Arduino pin | Used for | Tank full | Tank empty |
|---|---|---|---|
| **2** | Starts the sound pulse | Same | Same |
| **3** | Hears the echo | Same | Same |
| **5** | Buzzer | 2-second tone | 1-second tone |
| **7** | Output signal | On | Off |
| **8** | Output signal | On | Off |
| **9** | Output signal | On | On |

Read from the code shown in the demo video. The code repeats after a 10-millisecond pause.

</details>

<details>
<summary><b>Detailed limitations</b></summary>

- The recorded test used a card, not water, and readings were not logged. The accuracy therefore cannot be stated.
- “Full” is set at 20 cm, but waterproof sensors of this type often cannot measure closer than 20 to 25 cm. The limit therefore lies too close to the sensor.
- If no echo comes back, the reading is probably 0, which the code would treat as full. This stops the pump, which is the safer error, but no warning is given.
- Each decision uses one reading, so a single wrong echo can switch the pump.
- The speed of sound changes with temperature. A 10 °C change moves the reading by about 2%.
- The buzzer tone is set to 29 Hz, but Arduino’s tone function starts at 31 Hz.
- There is no separate sensor on the supply side to detect a dry source.
- The report also describes overflow backup, dry-run protection and online monitoring. Those are ideas for later and were not built.

</details>

<details>
<summary><b>The code</b></summary>

This is the main part of the program, copied from the demo video. The top of the file is not visible in the video.

```cpp
triggerPin = 2;
LevelSensorVal = 0.01723 * readUltrasonicDistance(2, 3);
Serial.println("Level control system");
Serial.println(LevelSensorVal);
if (LevelSensorVal <= 20) {
  Serial.println("tank is full");
  digitalWrite(7, HIGH);
  digitalWrite(8, HIGH);
  digitalWrite(9, HIGH);
  tone(5, 29, 2000);
}
if (LevelSensorVal >= 50) {
  Serial.println("tank is empty");
  digitalWrite(8, LOW);
  digitalWrite(9, HIGH);
  digitalWrite(7, LOW);
  tone(5, 29, 1000);
}
delay(10);
```

![The code on the laptop, from the demo video](images/code.jpg)

*The code on the laptop, from the demo video.*

</details>

<details>
<summary><b>Terms</b></summary>

| Term | Definition |
|---|---|
| **CPS** | A cyber-physical system is software that senses and controls physical processes. |
| **IoT** | The Internet of Things means everyday devices connected to a network. |
| **Arduino Uno** | The Arduino Uno is a small board that runs one program continuously. |
| **Ultrasonic** | Ultrasonic sound is above the range of human hearing. |
| **Hysteresis** | Hysteresis uses separate on and off points, so that a switch does not change repeatedly. |
| **Dry running** | Dry running means that a pump runs with no water, which can damage it. |
| **Blind zone** | The blind zone is the space right in front of a sensor where it cannot measure. |

</details>

## Repository contents

| File or folder | What it is |
|---|---|
| [Software Implementation](Software%20Implementation) | Photos of a different test circuit, a light sensor that switches a bulb. They do not show the water level code |
| [Hardware Implementation](Hardware%20Implementation) | Photos of the setup |
| [Demonstration](Demonstration) | The bench test video |
| [Report](Report/Report.pdf) | Parts, working principle and safety |

The water level code is shown above and in the video. The original code file is not included.

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
