---
slug: drone-detection
title: Portable Multi-Camera Drone Detection and Tracking System
summary: A portable three-camera system that detects and tracks DJI Mavic drones using YOLO11s, Raspberry Pi camera nodes, and an NVIDIA Jetson Orin Nano base station.
keywords:
  - drone detection
  - computer vision
  - YOLO11s
  - NVIDIA Jetson Orin Nano
  - Raspberry Pi
  - embedded systems
---

## What I did

I co-developed this mechatronics thesis project with [David Alejandro Trejo Pérez](https://www.linkedin.com/in/david-trejo-p). Together, we designed, built, and field-tested a portable system for detecting and tracking commercial DJI Mavic drones using computer vision. The system combines three deployable camera units with a central processing station, operator interface, and event logging.

## How I built it

Each camera unit uses an Arducam IMX477 camera and a Raspberry Pi Compute Module 4 to capture and transmit video to a portable base station. An NVIDIA Jetson Orin Nano runs the detection pipeline. We trained a YOLO11s model, then optimized it with TensorRT in FP16 for embedded inference. The model processes the camera streams concurrently.

When a drone is detected, its image position is sent to the corresponding camera unit. A PID-based visual-servoing controller moves the pan-tilt mechanism to keep the target in view. A Python/PyQt interface displays the feeds, issues visual and audio alerts, and records detections—including camera, confidence, and time—in SQLite, with report export.

The base station houses the processing hardware, display, and power system in a portable case; the camera units can be set up separately in the field.

<figure class="my-8">
  <img src="/assets/images/projects/drone-detection/system-architecture.png" alt="Block diagram showing the camera, power, processing, movement, and operator-interface subsystems and their connections." class="w-full rounded-xl border border-neutral-300 dark:border-neutral-700" loading="lazy" decoding="async" />
  <figcaption class="mt-2 text-sm text-neutral-600 dark:text-neutral-400">System architecture diagram from the thesis (labels are in Spanish).</figcaption>
</figure>

## Results

- The system processed three video streams at **25–30 FPS**, averaging **8.4 ms per inference frame** on the Jetson Orin Nano.
- The model achieved **92.4% recall** on its test set.
- Field tests detected a DJI Mavic 3 at **up to 100 m**, with about **60% confidence** at that distance. Detection farther away was intermittent and less confident.
- The camera units operated for **more than five hours** per charge; the base station operated for **up to three hours**.

## Project demonstration

<figure class="my-8">
  <video controls preload="metadata" playsinline poster="/assets/images/projects/drone-detection/detection-results.jpg" class="w-full rounded-xl" aria-label="Video demonstration of the drone detection system.">
    <source src="/assets/images/projects/drone-detection/Funcionamiento.mp4" type="video/mp4" />
    Your browser does not support embedded video.
  </video>
  <figcaption class="mt-2 text-sm text-neutral-600 dark:text-neutral-400">Live drone detection shown in the operator interface.</figcaption>
</figure>

<figure class="my-8">
  <img src="/assets/images/projects/drone-detection/base-station-setup.jpg" alt="The drone-detection base station arranged in an open portable case, with a display, keyboard, router, and electronics." class="w-full rounded-xl border border-neutral-300 dark:border-neutral-700" loading="lazy" decoding="async" />
  <figcaption class="mt-2 text-sm text-neutral-600 dark:text-neutral-400">Portable base station set up for field testing.</figcaption>
</figure>

<figure class="my-8">
  <img src="/assets/images/projects/drone-detection/tracking-node.jpg" alt="One camera tracking unit mounted on a tripod, with its camera in a motorized pan-tilt head." class="w-full rounded-xl border border-neutral-300 dark:border-neutral-700" loading="lazy" decoding="async" />
  <figcaption class="mt-2 text-sm text-neutral-600 dark:text-neutral-400">A deployable camera node with its pan-tilt tracking platform.</figcaption>
</figure>

<figure class="my-8">
  <img src="/assets/images/projects/drone-detection/detection-results.jpg" alt="The operator interface showing drone detections in two camera feeds and a confidence-and-time event log." class="w-full rounded-xl border border-neutral-300 dark:border-neutral-700" loading="lazy" decoding="async" />
  <figcaption class="mt-2 text-sm text-neutral-600 dark:text-neutral-400">Field-test interface with detections and event records.</figcaption>
</figure>
