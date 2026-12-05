---
slug: blackshadow
title: "BlackShadow: Development of a Professional Autonomous Mini-Sumo Robot"
summary: This project involved developing an autonomous mini-sumo robot for competition. It uses sensors to detect opponents and arena boundaries, together with control logic for real-time offensive and defensive maneuvers.
---

## Project Overview

The project focused on designing and developing an autonomous mini-sumo robot for competition. The goal was to build a system that could detect opponents, perform evasive and offensive maneuvers, and stay inside the arena using line sensors. Its control logic was designed to make quick decisions and adapt to changing match conditions.

## How It Was Built

Suitable electronic components were selected for a functional control board. The circuit schematic was created in Proteus and checked before a double-sided PCB was laid out in EAGLE. Some SMD components were used to save space.

After the PCB was fabricated, its components were soldered. Initial tests revealed faults, which were corrected through further testing until the board worked reliably. Previously developed firmware was then loaded to validate the board.

Once the board was working, the sensors were integrated and the robot was tested repeatedly in the sumo arena. The firmware was adjusted based on these tests to improve performance and competitiveness.

## Results

The robot met its design goals: it could detect and attack opponents while using line sensors to stay inside the arena. Its control logic supported rapid responses to changing conditions and both offensive and evasive strategies. Turn timing was adjusted based on test observations.

The robot was scheduled to compete at Robot Rumble 7 on October 10. The event was expected to provide match data to guide future prototype improvements.


## Demonstration Video
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/_lvOW-Cvddo"
  title="BlackShadow mini-sumo robot demonstration"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen>
</iframe>
<p style="text-align: center; font-style: italic; font-size: 1.05em;">
  Line-detection test.
</p>
---

> For a detailed account of the project, see the project documentation.

