# Automatic Water Level Control System

**An Arduino that measures a tank without touching the water and switches the pump by itself.**

[Report](Report/Report.pdf) | [Video](https://samaythakur.vercel.app/media/water_video.mp4) | [Project page](https://samaythakur.vercel.app/#water-level-control)

| Made for | When | Team |
|---|---|---|
| CPS & IoT internship, MSRIT | August 2024 | 4 students |

## Contents

1. [At a glance](#at-a-glance)
2. [See it work](#see-it-work)
3. [Understand the project](#understand-the-project)
4. [How it works](#how-it-works)
5. [Decisions and results](#decisions-and-results)
6. [Terms and takeaways](#terms-and-takeaways)
7. [What is in this repository](#what-is-in-this-repository)

**Short on time?** Read [At a glance](#at-a-glance). New words are explained in [Terms and takeaways](#terms-and-takeaways).

## At a glance

- **Problem:** Tanks overflow when someone forgets to switch off the pump.
- **What I did:** In a team of four, I wrote the Arduino code and the report, and shared the wiring and testing.
- **Result:** A bench prototype that reacts to “full” and “empty” distances.
- **Limit:** It was tested on a bench, not on a real tank.
- **Tools:** Arduino Uno, ultrasonic sensor, small pump, C/C++

## See it work

[![Bench test with a yellow card held under the ultrasonic sensor](images/demo.gif)](https://samaythakur.vercel.app/media/water_video.mp4)

*Bench test, sped up 3 times. A card stands in for the water surface. [Watch the full video](https://samaythakur.vercel.app/media/water_video.mp4).*

![Arduino, ultrasonic sensor and pump on the bench](images/setup.jpg)

*The setup on the bench.*

## Understand the project

### In simple words

At home, someone switches on the water pump and forgets it. The tank overflows and water is wasted.

We built a small controller that does the watching. A sensor above the water sends a sound pulse and listens for the echo, a bit like a bat. The time tells it how full the tank is.

When the water is low, it switches the pump on. When the tank is full, it switches it off. We tested it on a bench, moving a card closer and further away to act as the water surface. The next step is to measure how accurate it is on a real tank.

### Problem

Tanks overflow when someone forgets the pump, and running a pump dry can damage it. Both come from relying on a person to watch the level.

### Goal

- Measure the water level without touching the water.
- Know when the tank is full and when it is empty.
- Run the pump only when it is needed.
- Show the state on a computer and with a buzzer.

### Where it could be used

- Water tanks in homes and apartments.
- Farm tanks and irrigation.
- Storage tanks in factories.
- Flood warning, by watching a river or drain.

### Why measure with sound

- Nothing touches the water, so there is less rust and dirt.
- There are no moving parts to wear out.
- It works for clean or dirty water.
- The parts are easy to find and to replace.

## How it works

### From echo to pump

```mermaid
flowchart TD
    S0["<b>Measure</b><br/>The sensor sends a sound pulse and times the echo"]
    S1["<b>Calculate</b><br/>The Arduino turns that time into a water level"]
    S2["<b>Compare</b><br/>The level is checked against two thresholds"]
    S3["<b>Switch</b><br/>The pump turns on or off"]
    S4["<b>Repeat</b><br/>The level is checked continuously"]
    S0 --> S1 --> S2 --> S3 --> S4
```

### The parts

| Part | Its job |
|---|---|
| **Arduino Uno** | Runs the program and makes the decision |
| **Waterproof ultrasonic sensor** | Sends the sound and hears the echo. It hangs on a long cable, with its own small circuit board |
| **Small water pump** | Moves water into the tank |
| **Pump circuit on a breadboard** | Takes the Arduino’s signals and drives the pump |
| **Buzzer** | Gives a sound for full and for empty |
| **Laptop** | Powers the board and shows the messages |

### The three zones

| Distance to the water | Meaning | What the code does |
|---|---|---|
| **20 cm or less** | Tank is full | Prints “tank is full”, sends the stop signals and sounds a 2-second tone |
| **Between 20 and 50 cm** | In between | Changes nothing, so the last state stays |
| **50 cm or more** | Tank is empty | Prints “tank is empty”, sends the run signals and sounds a 1-second tone |

### How we built it

- Hardware: Arduino Uno, ultrasonic sensor, a small pump and a breadboard circuit.
- Logic: threshold rules written in Arduino C++.
- Signals: a message on the computer and a buzzer tone for full and for empty.

### A worked example

- The echo takes 1,160 microseconds.
- Distance = 1,160 × 0.01723 = about 20 cm.
- 20 cm or less means full, so the pump switches off.

### Step by step

| Step | What happens |
|---|---|
| **1. Send** | The sensor sends a short burst of sound people can’t hear |
| **2. Listen** | The Arduino times how long the echo takes, in microseconds |
| **3. Convert** | Time × 0.01723 gives the distance in centimeters. Sound travels there and back, so only half counts |
| **4. Full?** | 20 cm or less means the water is close to the sensor: tank full |
| **5. Empty?** | 50 cm or more means the water is far away: tank empty |
| **6. In between** | Nothing changes, so the pump keeps its last state |
| **7. Repeat** | The check runs again after a very short pause |

The sensor measures the empty space above the water. A smaller number means a fuller tank.

### The code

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

### Pins used, in full

<details>
<summary><b>Show what each pin does</b></summary>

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

## Decisions and results

### Decisions and trade-offs

| Decision | Why |
|---|---|
| **Ultrasonic sensor instead of a float switch** | It never touches the water, so it won’t corrode |
| **Two thresholds instead of one** | Stops the pump from switching on and off around a single level |

### Results

In the recorded bench test, a card held under the sensor stood in for the water surface. Moving it closer and further away tested the full and empty rules.

### Limits

- The recorded test used a card, not water, and readings were not logged. So accuracy can’t be stated.
- “Full” is set at 20 cm, but waterproof sensors of this type often can’t measure closer than 20 to 25 cm. The limit is too near the edge of what the sensor can see.
- If no echo comes back, the reading is probably 0, which the code would treat as full. That stops the pump, which is the safer mistake, but nobody is warned.
- Each decision uses one reading, so one bad echo can switch the pump.
- The speed of sound changes with temperature. A 10 °C change moves the reading by about 2%.
- The buzzer tone is set to 29 Hz, but Arduino’s tone function starts at 31 Hz.
- There is no separate sensor on the supply side to detect a dry source.
- The report also describes overflow backup, dry-run protection and online monitoring. Those are ideas for later and were not built.

### What I would do next

- Log readings against a ruler to measure accuracy.
- Move “full” to about 30 cm, or mount the sensor higher.
- Use the middle value of several readings, and warn when there is no echo.
- Raise the buzzer to about 1,000 Hz so people can hear it.
- Add a backup float switch and a supply-side sensor.
- Send a Wi-Fi alert when the pump runs but the level doesn’t rise.

## Terms and takeaways

### Words to know

| Term | Plain meaning |
|---|---|
| **CPS** | Cyber-physical system: software that senses and controls real things |
| **IoT** | Internet of Things: everyday devices connected to a network |
| **Arduino Uno** | A simple board that runs one small program again and again |
| **Ultrasonic** | Sound too high for people to hear |
| **Hysteresis** | Using separate on and off points so a switch doesn’t flicker |
| **Dry running** | A pump running with no water, which can damage it |
| **Blind zone** | The space right in front of a sensor where it can’t measure |

### What I learned

- Two limits work better than one. They stop the pump from switching on and off again and again.
- A sensor that doesn’t touch the water avoids rust and dirt.
- Write down test readings. Without them, you can’t prove how accurate something is.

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
