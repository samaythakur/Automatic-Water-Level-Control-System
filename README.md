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
6. [Study guide](#study-guide)
7. [What is in this repository](#what-is-in-this-repository)

**Short on time?** Read [At a glance](#at-a-glance). **Studying it?** Go in order, then answer the questions in the [Study guide](#study-guide) without looking.

## At a glance

- **Problem:** Tanks overflow when someone forgets to switch off the pump.
- **What I did:** In a team of four, I wrote the Arduino code and the report, and shared the wiring and testing.
- **Result:** A bench prototype that reacts to “full” and “empty” distances.
- **Limit:** It was tested on a bench, not on a real tank.
- **Tools:** Arduino Uno, ESP8266, ultrasonic sensor, C/C++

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

### How we built it

- Hardware: Arduino Uno, ultrasonic sensor, a small pump and a breadboard circuit.
- Logic: threshold rules written in Arduino C++.
- Signals: a message on the computer and a buzzer tone for full and for empty.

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

### A worked example

The echo takes 1,160 microseconds.

1. Distance = 1,160 × 0.01723 = about 20 cm
2. 20 cm or less means full, so the pump switches off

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
- There is no separate sensor on the supply side to detect a dry source.

### What I would do next

- Log readings against a ruler to measure accuracy.
- Add a backup float switch and a supply-side sensor.
- Send an alert when the pump runs but the level doesn’t rise.

## Study guide

### Words to know

| Term | Plain meaning |
|---|---|
| **CPS** | Cyber-physical system: software that senses and controls real things |
| **IoT** | Internet of Things: everyday devices connected to a network |
| **Arduino Uno** | A simple board that runs one small program again and again |
| **Ultrasonic** | Sound too high for people to hear |
| **Hysteresis** | Using separate on and off points so a switch doesn’t flicker |
| **Dry running** | A pump running with no water, which can damage it |

### What I learned

- Two limits work better than one. They stop the pump from switching on and off again and again.
- A sensor that doesn’t touch the water avoids rust and dirt.
- Write down test readings. Without them, you can’t prove how accurate something is.

### Test yourself

Answer out loud first, then open the answer.

<details>
<summary><b>Why an ultrasonic sensor?</b></summary>

It measures from above without touching the water, so it doesn’t corrode.

</details>

<details>
<summary><b>What happens if the sensor gives a wrong reading?</b></summary>

The prototype would trust it. A backup float switch at the top would be a simple safety layer.

</details>

<details>
<summary><b>Why use two thresholds?</b></summary>

With one, small waves near the limit would switch the pump on and off repeatedly.

</details>

<details>
<summary><b>How accurate is it?</b></summary>

We didn’t record readings, so I can’t state a number. I would check it against a ruler.

</details>

<details>
<summary><b>Would it work in a real home?</b></summary>

The idea would. It still needs a weatherproof case, safe pump wiring and a backup sensor.

</details>

## What is in this repository

| File or folder | What it is |
|---|---|
| [Software Implementation](Software%20Implementation) | Photos of the Arduino code |
| [Hardware Implementation](Hardware%20Implementation) | Photos of the setup |
| [Demonstration](Demonstration) | The bench test video |
| [Report](Report/Report.pdf) | Parts, working principle and safety |

The code is shown in photos and in the video. There is no separate code file.

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
