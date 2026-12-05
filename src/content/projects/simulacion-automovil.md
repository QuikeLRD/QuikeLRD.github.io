---
slug: simulacion-automovil
title: FPGA-Based Automotive Simulation System
summary: An FPGA-based model vehicle that simulates modern automotive functions, including lighting, safety features, and reverse assistance.
---

## What I Did

I worked with [Adrián Mondragon](https://www.linkedin.com/in/jes%C3%BAs-adri%C3%A1n-mondragon-ledesma-b683701a2/) to develop an FPGA-based automotive simulation system that integrates features found in modern vehicles. These include vehicle start and stop, interior and exterior lights, seat-belt and blind-spot safety sensors, automatic headlights using an LDR, moisture-sensitive windshield wipers, LED indicators and a warning buzzer, and ultrasonic sensors for reversing.

## How It Was Built

The system was implemented on a Cyclone IV FPGA board programmed in VHDL using Quartus. We followed a modular approach, dividing the vehicle's functions into independent blocks for startup, lighting, blind-spot sensing, turn signals, headlights, and other features.

The workflow included setting up the design environment, defining each module's inputs and outputs, writing the VHDL, running digital testbench simulations, synthesizing the design, and implementing it in hardware. The system used LDR and infrared sensors, an ADC0804 to convert analog signals to digital, LEDs, and buzzers. We then tested the hardware and compared its behavior with the simulations, using indicator LEDs and basic measurement tools.

## Results

The system met its goal of emulating key automotive functions in a model vehicle. The LDR's light-level readings were correctly displayed by LEDs through the ADC0804, representing ambient conditions in real time. We successfully integrated the seat-belt and blind-spot safety features, automatic headlights, turn signals, and vehicle startup.

Testing revealed inconsistencies in the LED responses, which were attributed to input-signal fluctuations and an uncalibrated voltage divider. Despite these issues, the design functioned and demonstrated the feasibility of a modular FPGA-based approach. Further calibration, more detailed simulations, and improved wiring are recommended to increase stability.

## Project Video

<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/HNhlBs4aUqM"
  title="FPGA-based automotive simulation system demonstration"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen
></iframe>


> The complete source code is available in the repository linked at the top of this page.