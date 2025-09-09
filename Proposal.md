# Assistive Crosswalk Navigation and Traffic Flow Awareness System for Blind and Visually Impaired Pedestrians

## Abstract

Crossing a busy street is something most people take for granted, but for blind and visually impaired individuals it can be a dangerous and stressful task. Traditional tools like white canes and guide dogs are helpful, but they cannot tell a person where a crosswalk begins, whether the pedestrian light is green or red, or if cars are approaching. Our project looks at ways technology can fill this gap by using the camera on a phone to “see” the environment and provide simple, real-time guidance. We review systems that detect crosswalk stripes, recognize pedestrian traffic lights, and even monitor vehicle movement to warn when it is unsafe to cross. We also look at what has worked well, where current solutions fall short, and how they can be improved. The goal is to explain how technology can assist blind pedestrians by providing clearer information, supporting independence, and making everyday travel safer.

## Table Of Contents
- [1. Introduction and Problem Statement Definition](#1-introduction-and-problem-statement-definition)
- [2. Sensor Possibilities](#2-sensor-possibilities)
- [3. Findings](#3-findings)
- [4. Successes and Failures (Prior Work)](#4-successes-and-failures-prior-work)
- [5. Challenges](#5-challenges)
- [6. Future Directions and Conclusion](#6-future-directions-and-conclusion)
- [7. References](#7-references)

## 1. Introduction and Problem Statement Definition
Crossing streets is an everyday activity, but for people who are blind or visually impaired it can be dangerous. White canes and guide dogs help with basic navigation, but they cannot tell someone where the crosswalk is, what the traffic light says, or if cars are coming. Technology has been developed to fill these gaps, and in this tutorial I will explain how different systems work to make crossing safer.

## 2. Sensor Possibilities
Researchers use different sensors in assistive systems:
- **Mobile Cameras (Images & Video):**
  - Crosswatch used still images for zebra crosswalks.
  - TL-Recognizer analyzed live video to identify pedestrian lights.

- **Inertial Sensors (Accelerometer & Gyroscope):**
  - Known as IMUs.
  - Help correct camera tilt, stabilize the view, and detect scanning motions.

- **GPS:**
  - Provides location context (e.g., near an intersection).

- **Feedback (Vibration & Audio):**
  - Built into phones → buzz or speech to give guidance.

- **Advanced Sensors (RGB-D, Stereo, LiDAR):**
  - Used in experiments for 3D mapping (e.g., Intel RealSense).
  - Helpful but less practical for smartphones.
