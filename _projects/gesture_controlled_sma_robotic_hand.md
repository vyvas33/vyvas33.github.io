---
layout: page
title: Gesture Controlled SMA Actuated Robotic Hand
description: A robotic hand actuated by shape memory alloy springs and controlled using a gesture glove
importance: 7
published: false # hidden for now
category: work
thumbnail: assets/img/thumbs/gesture_controlled_sma_robotic_hand.jpg
github: vyvas33/gesture_controlled_sma_robotic_hand
---

This project aims to present an interface between a Shape Memory Alloy (SMA)-based robotic hand and a glove equipped with flex sensors. SMAs are chosen as actuators as they have an excellent force-to-weight ratio and produce no noise. The Nickel-Titanium SMA has proven to be one of the most beneficial materials in actuation applications owing to its high power-to-weight ratio and high achievable actuation strains. The project utilizes a glove equipped with flex sensors. These sensors capture user gestures, and a machine learning algorithm interprets this data, enhancing gesture recognition accuracy. The classified gestures are then wirelessly transmitted to the robotic hand, forming a seamless link between user intent and robotic action.

<div class="row justify-content-sm-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/project1_hand.png" title="project1 hand image" class="img-fluid rounded z-depth-0" %}
    </div>
</div>
<div class="caption">
    3D printed Robotic Hand with SMA actuators.
</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/project1_handgesture.png" title="Hand Gesture" class="img-fluid rounded z-depth-0" %}
  </div>
</div>
<div class="caption">
  Left: Hand Gesture Glove. Right: SMA-actuated Robot Hand.
</div>

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/project1_tool.png" title="example image" class="img-fluid rounded z-depth-0" %}
    </div>
</div>
<div class="caption">
    The SMA actuated robotic hand actuating a tool.
</div>
