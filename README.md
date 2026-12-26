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

- People switch on the water pump and forget it. The tank overflows, and water is wasted.
- I worked in a team of four. I wrote the Arduino code and the report, and shared the wiring and testing.

**2. The basic idea**

- To control the pump, we need to know only one thing: how far the water is from the top.
- Sound travels at a known speed. So if we time an echo, we know the distance.
- A short distance means a full tank, and a long distance means an empty one.

**3. What we chose, and why**

- An ultrasonic sensor, because it measures from above and doesn’t touch the water, so there is less rust and dirt.
- An Arduino, because the job is small: read one sensor and switch a few signals.
- Two limits, not one. With one, small waves would switch the pump on and off again and again.

**4. How it works**

- The sensor sends a sound pulse, and the Arduino times the echo.
- Time × 0.01723 gives the distance in centimeters. For example, 1,160 microseconds is about 20 cm.
- 20 cm or less means full: the code sends the signal to stop the pump.
- 50 cm or more means empty: it sends the signal to run the pump. In between, nothing changes.

**5. The result**

- We tested the full and empty rules on a bench, with a card in place of water.
- We did not record readings, so I can’t give an accuracy number.

**6. Where it can fail**

- Sensors like this often can’t measure closer than 20 to 25 cm, so my “full” limit is too near.
- If the sensor is unplugged, the reading is probably 0. The code would think the tank is full and stop the pump, with no warning.
- If there is no water to pump, the pump would run dry.

**7. What I would do next**

- Move “full” to about 30 cm, use several readings and warn when no echo returns.
- Then test it on a real tank, with a backup float switch.

**8. What I learned**

- Check what the sensor can really measure before choosing the limits.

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
