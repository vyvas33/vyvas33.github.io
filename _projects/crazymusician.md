---
layout: page
title: CrazyMusician
description: "A quadrotor that taps out a melody on time while rejecting wind"
importance: 4
category: work
thumbnail: assets/img/thumbs/crazymusician.jpg
---

<p class="text-muted" style="font-size: 0.9rem;">
Advanced Control Systems Integration (24-774) course project | Carnegie Mellon University | Fall 2026
</p>

<div class="row justify-content-sm-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include video.liquid path="assets/video/crazymusician_best_run.mp4" class="img-fluid rounded z-depth-1" controls=true autoplay=true loop=true muted=true %}
    </div>
</div>
<div class="caption">
    The best run, playing the first line of Mary Had a Little Lamb with one tap per note (10&times; speed).
</div>

Drones are starting to touch the world, not just watch it. They inspect structures by contact, press buttons and handle tools. These tasks need the drone to make contact at a precise spot and at a precise time, while wind and the contact itself push it off course. Playing a song is a compact test of exactly that. Each note is a target a few centimeters wide, the score fixes when it must be hit, and every tap pushes back on the drone. The goal of this project was to build a quadrotor that presses each note on time with exactly one contact, and rejects wind with a disturbance observer instead of a detailed model of the vehicle.

**My role:** I contributed to integrating the motion capture pipeline that streams the drone, keyboard and iPad poses to the ground-station computer, to deploying the controller and to running the hardware experiments. I built the iPad instrument and the MIDI logger, and analyzed the flight data to evaluate the controllers.

**Skills:** Motion capture · ROS 2 · PX4 · Hardware testing

### Approach

The drone is a ModalAI Starling 2 Max running PX4, with a stylus mounted 20 cm below its body. A motion capture system tracks the drone, and its pose is fused into PX4's state estimator. A controller on a ground-station laptop runs at 100 Hz in ROS 2 and sends position and velocity setpoints to the drone.

We first designed the controller in simulation as Active Disturbance Rejection Control (ADRC). Its extended state observer (ESO) estimates the total disturbance on the drone, such as wind, from the measured motion. On hardware, PX4's own tuned position and velocity loops track the planned trajectory, and the ESO's disturbance estimate is added as an acceleration feedforward. During each planned tap, the ESO is paused for about 1 s ("contact mode"), so the push of the screen isn't mistaken for wind. The trajectories are minimum-jerk, and a plan is rejected before flight if it breaks speed, acceleration or geofence limits.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/crazymusician_block_diagram.png" title="controller block diagram" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    PX4 tracks the plan, and the ESO's disturbance estimate is fed forward as an acceleration.
</div>

Two problems came up on hardware, and they drove most of my work.

- **The controller needed an accurate, fast pose.** I contributed to integrating the pipeline that streams the drone's motion capture pose and the iPad's touch data to the ground-station computer, and feeds the pose into PX4's estimator. Position noise was about 0.05 mm, and the median delay to the ground station was under 10 ms.
- **Piano keys were too small a target.** A key is narrower than the drone's tracking error, and with the keyboard on the floor, the drone's own downwash bounced off the ground and pushed it around. I built an iPad instrument instead, a web page with four 134 &times; 93 mm note zones on a tripod, and a server that logs every touch on the same clock as the flight data. For the earlier keyboard runs, I wrote a MIDI logger to score note timing and wrong notes.

### Evaluation

In simulation, the ADRC cut the horizontal position error under wind by 83% compared with stock PX4 (5.9 cm vs 34.2 cm), and played all 62 notes of Ode to Joy with a timing error of −26 ± 14 ms.

On hardware, the best run played the first line of Mary Had a Little Lamb, 10 of 10 notes with exactly one touch per note. Without contact mode, the same controller needed 20 touches for those 10 notes. Across the runs after calibration, 40 of 41 taps hit the correct zone, with a median timing error of 38 ms between notes. Compared with stock PX4 over five runs each, our controller cut the median sideways error at a tap from 2.5 cm to 1.8 cm, with the same 92% of taps registering. In a single flight per controller with a box fan blowing on the drone, our controller's error was 31% lower than stock PX4's (5.6 cm vs 8.1 cm), a promising trend that needs more flights to confirm.

<div class="row justify-content-sm-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/crazymusician_accuracy_timing.png" title="tap accuracy and timing" class="img-fluid rounded z-depth-0" %}
    </div>
</div>
<div class="caption">
    Left, where each tap landed in the four note zones, with one piano key drawn for scale. Right, the timing error between consecutive notes.
</div>

The demo has two clear limits. It played on iPad zones rather than piano keys, and at a slow 5 beats per minute. The few misses came from a slow sideways sway of about 0.2 Hz.

### Conclusion and What Next?

The drone plays a short melody with one clean tap per note, and the disturbance observer holds it closer to its target than stock PX4. The next steps are to reduce the sway at each tap, for example by cutting estimator lag, then raise the tempo, play under wind and move back to a real keyboard.
