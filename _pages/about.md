---
layout: about
title: About 
permalink: /
subtitle: Control and robot learning for legged systems @ CMU


profile:
  align: right
  image: vyvaswath_pic4.jpg
  image_circular: true # crops the image to make it circular
  # more_info: >
  #   <p>555 your office number</p>
  #   <p>123 your address street</p>
  #   <p>Your City, State 12345</p>

# selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

# announcements:
#   enabled: true # includes a list of news items
#   scrollable: true # adds a vertical scroll bar if there are more than 3 news items
#   limit: 5 # leave blank to include all the news in the `_news` folder

# latest_posts:
#   enabled: true
#   scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
#   limit: 3 # leave blank to include all the blog posts
---
Hey! I’m Vyvaswath. I work on control for powered lower-limb prostheses at the [Legged Systems Group](https://sites.google.com/andrew.cmu.edu/ri-lsg/), advised by [Prof. Hartmut Geyer](https://www.cs.cmu.edu/~hgeyer/) at [Carnegie Mellon University](https://www.cmu.edu/)’s Robotics Institute.

I’m broadly interested in learning-based control for prostheses, and in reinforcement learning and vision-language models for humanoid control.

Previously, at [Indian Institute of Science](https://iisc.ac.in), I worked on the design and modeling of an articulated mobile robot for ground and pipe inspection. I completed my undergraduate studies at [Indian Institute of Technology, Indore](https://iiti.ac.in), where I worked on fluid mechanics and [mechatronics](https://people.iiti.ac.in/~palaniia/).

Outside of academics, I enjoy making and performing music, especially Indian fusion and progressive rock.

<div class="edu" markdown="0">
  <h2>Experience</h2>

  <div class="edu-row">
    <img class="edu-logo" src="{{ 'assets/img/logos/cmu.png' | relative_url }}" alt="Carnegie Mellon University">
    <div class="edu-body">
      <div class="edu-top"><strong>Legged Systems Group, Carnegie Mellon University</strong><span>Oct 2025 – Present</span></div>
      <div class="edu-degree">Graduate Researcher, advised by Prof. Hartmut Geyer</div>
      <div class="edu-courses">Control and state estimation for a powered knee-ankle prosthesis · <a href="{{ '/projects/prosthesis/' | relative_url }}">project</a></div>
    </div>
  </div>

  <div class="edu-row">
    <img class="edu-logo" src="{{ 'assets/img/logos/iisc.png' | relative_url }}" alt="Indian Institute of Science">
    <div class="edu-body">
      <div class="edu-top"><strong>Indian Institute of Science</strong><span>Jul 2024 – Mar 2025</span></div>
      <div class="edu-degree">Research Intern</div>
      <div class="edu-courses">Design and modeling of an articulated robot for ground and pipe inspection · <a href="{{ '/projects/articulated_mobile_robot/' | relative_url }}">project</a></div>
    </div>
  </div>
  <div class="edu-row">
    <img class="edu-logo" src="{{ 'assets/img/logos/zebu.png' | relative_url }}" alt="Zebu Intelligent Systems">
    <div class="edu-body">
      <div class="edu-top"><strong>Zebu Intelligent Systems</strong><span>May 2023 – Jul 2023</span></div>
      <div class="edu-degree">Mechanical Intern</div>
      <div class="edu-courses">Design and prototyping of a surveillance helicopter with Pixhawk flight controller integration</div>
    </div>
  </div>

  <h2 class="edu-h2">Education</h2>

  <div class="edu-row">
    <img class="edu-logo" src="{{ 'assets/img/logos/cmu.png' | relative_url }}" alt="Carnegie Mellon University">
    <div class="edu-body">
      <div class="edu-top"><strong>Carnegie Mellon University</strong><span>Expected May 2027</span></div>
      <div class="edu-degree">M.S. in Mechanical Engineering, Research&nbsp;· GPA 4.0/4.0</div>
      <div class="edu-courses"><strong>Coursework</strong> <span>Generative AI</span> <span>Robot Learning</span> <span>Optimal Control and Reinforcement Learning</span> <span>Machine Learning and AI for Engineers</span> <span>Robot Dynamics and Analysis</span> <span>Modern Control Theory</span> <span>Advanced Control Systems Integration</span></div>
    </div>
  </div>

  <div class="edu-row">
    <img class="edu-logo" src="{{ 'assets/img/logos/iiti.png' | relative_url }}" alt="Indian Institute of Technology Indore">
    <div class="edu-body">
      <div class="edu-top"><strong>Indian Institute of Technology Indore</strong><span>Jul 2024</span></div>
      <div class="edu-degree">B.Tech. in Mechanical Engineering, Minor in Astronomy&nbsp;· GPA 9.0/10</div>
      <div class="edu-courses"><strong>Coursework</strong> <span>Spacecraft Attitude Dynamics and Control</span> <span>Instrumentation and Control</span> <span>Kinematics and Dynamics of Machines</span> <span>Numerical Methods</span> <span>Linear Algebra and Differential Equations</span></div>
    </div>
  </div>

  <h2 class="edu-h2">Teaching</h2>

  <div class="edu-row">
    <img class="edu-logo" src="{{ 'assets/img/logos/cmu.png' | relative_url }}" alt="Carnegie Mellon University">
    <div class="edu-body">
      <div class="edu-top"><strong>Carnegie Mellon University</strong></div>
      <div class="edu-degree">Teaching Assistant</div>
      <ul class="edu-list"><li><span>Robot Dynamics and Analysis</span><span class="edu-date">Fall 2026</span></li><li><span>Mechanical Systems Experimentation</span><span class="edu-date">Fall 2025</span></li></ul>
    </div>
  </div>
</div>

<style>
  .edu { clear: both; padding-top: 1rem; padding-bottom: 1.5rem; }
  .edu-row { display: flex; align-items: center; gap: 1.2rem; margin-bottom: 1.4rem; }
  .edu-row > * { margin-top: 0 !important; margin-bottom: 0 !important; }
  .edu-logo { flex: 0 0 84px; box-sizing: border-box; width: 84px; min-width: 84px; max-width: 84px; height: 84px; object-fit: contain; background: #fff; border-radius: 10px; padding: 5px; }
  .edu-body { flex: 1; min-width: 0; }
  .edu-top { display: flex; justify-content: space-between; gap: 1rem; flex-wrap: wrap; }
  .edu-top span { opacity: 0.75; white-space: nowrap; }
  .edu-degree { font-style: italic; }
  .edu-h2 { margin-top: 1.25rem; }
  .edu-courses { margin-top: 0.35rem; font-size: 0.92rem; }
  .edu-courses strong { margin-right: 0.4rem; }
  .edu-courses span { white-space: nowrap; }
  .edu-courses span:not(:last-child)::after { content: "\00a0·"; }
  .edu-list { margin: 0.35rem 0 0; padding-left: 1.1rem; font-size: 0.92rem; }
  .edu-list li { position: relative; padding-right: 6rem; }
  .edu-date { position: absolute; right: 0; top: 0; opacity: 0.75; white-space: nowrap; font-size: 1rem; }
  @media (max-width: 575.98px) {
    .edu-row { align-items: flex-start; gap: 0.9rem; }
    .edu-logo { flex: 0 0 52px; width: 52px; min-width: 52px; max-width: 52px; height: 52px; padding: 3px; border-radius: 8px; }
    .edu-top { flex-direction: column; gap: 0; }
    .edu-courses span { white-space: normal; }
    .edu-list li { padding-right: 0; }
    .edu-date { position: static; display: block; font-size: 0.85rem; }
  }
</style>
