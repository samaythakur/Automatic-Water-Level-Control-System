# Automatic Water Level Control System

An Arduino measures how full a tank is using sound, and controls the pump by itself. At 20 cm from the sensor the tank counts as full, and at 50 cm it counts as empty. We tested it on a bench with a card in place of water, not on a real tank.

[Report](Report/Report.pdf) | [Video](https://samaythakur.vercel.app/media/water_video.mp4) | [Project page](https://samaythakur.vercel.app/#water-level-control)

| Made for | When | Team | Tools |
|---|---|---|---|
| CPS & IoT internship, MSRIT | August 2024 | 4 students | Arduino Uno, ultrasonic sensor, small pump, C/C++ |

## See it work

[![Bench test with a yellow card held under the ultrasonic sensor](images/demo.gif)](https://samaythakur.vercel.app/media/water_video.mp4)

*Bench test, sped up 3 times. A card stands in for the water surface. [Watch the full video](https://samaythakur.vercel.app/media/water_video.mp4).*

![Arduino, ultrasonic sensor and pump on the bench](images/setup.jpg)

*The setup on the bench.*

## The project, start to end

**1. The problem**

People switch on a water pump and forget to switch it off, so the tank overflows and water is wasted. I worked in a team of four. I wrote the Arduino code and the report, and I shared the wiring and testing.

**2. The basic idea**

To control the pump, the system needs to know only one thing: how far the water is from the top of the tank. Sound travels at a known speed, so measuring the time of an echo gives the distance. A short distance means the tank is full, and a long distance means it is empty.

**3. What we chose, and why**

Three decisions shaped the design.

- **Ultrasonic sensor:** It measures from above without touching the water, so there is less rust and dirt.
- **Arduino:** The task is small: read one sensor and switch a few signals.
- **Two limits instead of one:** With a single limit, small waves would switch the pump on and off repeatedly.

**4. How it works**

The sensor sends a sound pulse, and the Arduino measures the time until the echo returns. It then calculates the distance and compares it with the two limits.

- **20 cm or less:** The tank is full, so the code sends the signal to stop the pump.
- **50 cm or more:** The tank is empty, so the code sends the signal to run the pump.
- **In between:** Nothing changes.

**5. The result**

We tested both limits on a bench, using a card in place of the water surface. We did not record the readings, so I cannot state the accuracy.

**6. What can go wrong**

Sensors of this type often cannot measure closer than 20 to 25 cm, so the “full” limit is too close to the sensor. If the sensor is disconnected, the reading is probably zero, and the code would treat the tank as full without any warning. If there is no water to pump, the pump would run dry.

**7. What I would do next**

I would move the “full” limit to about 30 cm, use several readings instead of one, and give a warning when no echo returns. I would then test the system on a real tank with a backup float switch.

**8. What I learned**

The range of a sensor should be checked before the limits are chosen.

## In one picture

```mermaid
flowchart TD
    S0["<b>Measure</b><br/>The sensor sends a sound pulse and times the echo"]
    S1["<b>Calculate</b><br/>The Arduino turns that time into a water level"]
    S2["<b>Compare</b><br/>The level is checked against two thresholds"]
    S3["<b>Switch</b><br/>The pump turns on or off"]
    S4["<b>Repeat</b><br/>The level is checked continuously"]
    S0 --> S1 --> S2 --> S3 --> S4
```

## More details

Click a line to open it.

<details>
<summary><b>The three zones</b></summary>

| Distance to the water | Meaning | What the code does |
|---|---|---|
| **20 cm or less** | Tank is full | Prints “tank is full”, sends the stop signals and sounds a 2-second tone |
| **Between 20 and 50 cm** | In between | Changes nothing, so the last state stays |
| **50 cm or more** | Tank is empty | Prints “tank is empty”, sends the run signals and sounds a 1-second tone |

</details>

<details>
<summary><b>A worked example</b></summary>

- The echo takes 1,160 microseconds.
- Distance = 1,160 × 0.01723 = about 20 cm.
- 20 cm or less means full, so the pump switches off.

</details>

<details>
<summary><b>Pins used, in full</b></summary>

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
<summary><b>Limits</b></summary>

- The recorded test used a card, not water, and readings were not logged. So accuracy can’t be stated.
- “Full” is set at 20 cm, but waterproof sensors of this type often can’t measure closer than 20 to 25 cm. The limit is too near the edge of what the sensor can see.
- If no echo comes back, the reading is probably 0, which the code would treat as full. That stops the pump, which is the safer mistake, but nobody is warned.
- Each decision uses one reading, so one bad echo can switch the pump.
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
<summary><b>Terms used</b></summary>

| Term | Plain meaning |
|---|---|
| **CPS** | Cyber-physical system: software that senses and controls real things |
| **IoT** | Internet of Things: everyday devices connected to a network |
| **Arduino Uno** | A simple board that runs one small program again and again |
| **Ultrasonic** | Sound too high for people to hear |
| **Hysteresis** | Using separate on and off points so a switch doesn’t flicker |
| **Dry running** | A pump running with no water, which can damage it |
| **Blind zone** | The space right in front of a sensor where it can’t measure |

</details>

## What is in this repository

| File or folder | What it is |
|---|---|
| [Software Implementation](Software%20Implementation) | Photos of a different test circuit, a light sensor that switches a bulb. They do not show the water level code |
| [Hardware Implementation](Hardware%20Implementation) | Photos of the setup |
| [Demonstration](Demonstration) | The bench test video |
| [Report](Report/Report.pdf) | Parts, working principle and safety |

The water level code is shown above and in the video. The original code file is not included.

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
