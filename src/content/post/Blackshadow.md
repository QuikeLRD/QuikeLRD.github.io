---
layout: ../../layouts/post.astro
title: "BlackShadow: Development of a Professional Autonomous Mini-Sumo Robot"
description: This project documents the development of an autonomous mini-sumo robot.
dateFormatted: August 28, 2025
---

<!-- Shared lightbox modal and justified-text styles -->
<style>
.justified {
  text-align: justify;
  font-size: 1.05em;
  line-height: 1.8;
}
.lightbox-bg {
  display: none;
  position: fixed;
  z-index: 9000;
  left: 0; top: 0; width: 100vw; height: 100vh;
  background: rgba(0,0,0,0.8);
  justify-content: center;
  align-items: center;
}
.lightbox-bg.active { display: flex; }
.lightbox-img {
  max-width: 90vw;
  max-height: 80vh;
  border-radius: 7px;
  box-shadow: 0 0 25px #000;
}
.lightbox-close {
  position: absolute;
  top: 30px; right: 40px;
  color: #fff;
  font-size: 2em;
  font-weight: bold;
  cursor: pointer;
  background: rgba(0,0,0,0.5);
  border-radius: 50%;
  padding: 0.1em 0.4em;
  transition: background 0.2s;
}
.lightbox-close:hover { background: #e00; }
</style>
<script>
function openLightbox(imgSrc, altText) {
  var modal = document.getElementById('lightbox');
  var img = document.getElementById('lightbox-img');
  img.src = imgSrc;
  img.alt = altText;
  modal.classList.add('active');
}
function closeLightbox(event) {
  if(event) event.stopPropagation();
  document.getElementById('lightbox').classList.remove('active');
}
</script>
<div id="lightbox" class="lightbox-bg" onclick="closeLightbox()">
  <span class="lightbox-close" onclick="closeLightbox(event)">&times;</span>
  <img id="lightbox-img" class="lightbox-img" src="" alt="">
</div>

<div class="justified">

# **Schematic Diagram**

<div>
  <img src="/assets/images/posts/blackshadowD/Schematic.png" alt="Mini-sumo control board schematic"
    style="max-width: 100%; height: auto; cursor: zoom-in;" 
    onclick="openLightbox(this.src, this.alt);">
  <p style="text-align: center; font-style: italic; font-size: 1.05em;">
    Figure 1. Schematic of the mini-sumo control board.
  </p>
</div>

Figure 1 shows the mini-sumo control board schematic. The circuit can be divided into five main stages:

<ol>
  <li>
    <b>Power stage:</b><br>
    Controls the actuators (motors). It includes the H-bridge and the components needed for reliable operation and to supply sufficient current to the motors.
  </li>
  <li>
    <b>Voltage regulation stage:</b><br>
    Regulates the input voltage to provide a stable 5 V supply for the logic and other electronic components.
  </li>
  <li>
    <b>Control stage:</b><br>
    Centers on the microcontroller, which processes sensor signals, runs the control logic, and drives the motors.
  </li>
  <li>
    <b>Sensing stage:</b><br>
    Uses infrared sensors and connectors to read peripherals and detect the surroundings, providing information needed for decisions during a match.
  </li>
  <li>
    <b>User interface stage:</b><br>
    Provides visual status information and lets the operator configure or identify different states during a match.
  </li>
</ol>

Each stage has a specific role in the robot's performance and safe operation during competition.

## Voltage Regulation Stage

<div>
  <img src="/assets/images/posts/blackshadowD/Bateria.png" alt="TATTU 450 mAh 3S LiPo battery"
    style="max-width: 100%; height: auto; cursor: zoom-in;" 
    onclick="openLightbox(this.src, this.alt);">
  <p style="text-align: center; font-style: italic; font-size: 1.05em;">
    Figure 2. TATTU 450 mAh 3S LiPo battery used in the mini-sumo robot.
  </p>
</div>

This stage includes the circuit's power input. Because the robot needs to operate independently of AC mains power, a **3S LiPo battery** was selected. It can provide up to **12.2 V** when fully charged. The selected model, **TATTU 450 mAh 3S**, is shown in *Figure 2*.

The voltage regulation circuit uses an **LM7805 regulator** and two **1N4003 diodes**. The diodes protect against reverse polarity and help protect the regulator and other components from voltage spikes.

Two **100 µF capacitors** filter the regulated voltage to reduce noise and small fluctuations.

## Power Stage

This stage receives microcontroller control signals that set motor direction and speed. Because the microcontroller cannot supply the motors directly, each motor is driven by a [DRV8871](https://www.ti.com/product/DRV8871) motor driver. The DRV8871 supports peak currents up to 3.6 A and supply voltages from 6.5 V to 45 V. Its datasheet specifies a 15 kΩ resistor between ILIM and GND to set the current limit. As a future improvement, optocouplers could isolate the power and control stages to reduce electrical noise and interference.

## Control Stage

The control stage is built around the **PIC18F26K22** microcontroller, the robot's main processor. Its key functions are:

- **Process sensor signals** to interpret the surroundings.
- **Make decisions** about attack and evasion strategies.
- **Control the motors** by sending signals to the motor drivers.
- **Manage inputs and outputs** for user interaction, including buttons and LEDs.
- **Support programming and debugging** through the MCLR pin and programming connector.

## User Interface Stage

This stage contains five LEDs, each with a resistor to limit current and protect the components. A DIP switch lets the operator select the routines the robot can run.

LED D1 turns on when the board receives power, providing a power-on indicator and a quick check that the system is operating.

## Sensing Stage

<div>
  <img src="/assets/images/posts/blackshadowD/SensorIR.jpg" alt="JS40F infrared sensor used in the mini-sumo robot"
    style="max-width: 100%; height: auto; cursor: zoom-in;"
    onclick="openLightbox(this.src, this.alt);">
  <p style="text-align: center; font-style: italic; font-size: 1.05em;">
    Figure 3. JS40F infrared sensor used in the mini-sumo robot.
  </p>
</div>

This stage provides connectors for the robot's sensors. Three JS40F digital distance sensors detect opponents (Figure 3), while two ML1 line sensors detect the white boundary and help keep the robot inside the arena.

A VCC/GND connector supplies power to the sensors. The prototype uses three JS40F infrared distance sensors and two ML1 line sensors.

# **PCB Design**

<div>
  <img src="/assets/images/posts/blackshadowD/PCB_layout.jpg" alt="Overview of the PCB design"
    style="max-width: 100%; height: auto; cursor: zoom-in;" 
    onclick="openLightbox(this.src, this.alt);">
  <p style="text-align: center; font-style: italic; font-size: 1.05em;">
    Figure 4. Overview of the PCB design.
  </p>
</div>

After the schematic was verified, the PCB was laid out in EAGLE. Mini-sumo competitions limit robots to **10 cm x 10 cm**, so SMD components were used to reduce the board's footprint. The finished PCB measures **6 cm x 4 cm** and fits horizontally inside the robot, leaving room for other mechanical components.

The **two-layer** board simplifies routing and separates power traces from control signals, helping reduce electrical interference and noise.

The PCB was manufactured by JLCPCB to reduce fabrication errors and achieve a professional finish. Figures 4–6 show the board design, including its bottom and top layers.

<div>
  <img src="/assets/images/posts/blackshadowD/BottomLayout.jpg" alt="Bottom layer of the PCB"
    style="max-width: 100%; height: auto; cursor: zoom-in;" 
    onclick="openLightbox(this.src, this.alt);">
  <p style="text-align: center; font-style: italic; font-size: 1.05em;">
    Figure 5. Bottom layer of the PCB.
  </p>
</div>

<div>
  <img src="/assets/images/posts/blackshadowD/TopLayout.jpg" alt="Top layer of the PCB"
    style="max-width: 100%; height: auto; cursor: zoom-in;" 
    onclick="openLightbox(this.src, this.alt);">
  <p style="text-align: center; font-style: italic; font-size: 1.05em;">
    Figure 6. Top layer of the PCB.
  </p>
</div>

# **Microcontroller Programming**

The complete mini-sumo source code is available in the [BlackShadow repository](https://github.com/QuikeLRD/BlackShadow). It was written in mikroC PRO for PIC, an IDE optimized for Microchip PIC microcontrollers that streamlines development.
</div>