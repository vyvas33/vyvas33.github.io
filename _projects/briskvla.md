---
layout: page
title: BriskVLA
description: "Making a robot foundation model generate actions 42% faster"
importance: 2
category: work
thumbnail: assets/img/thumbs/briskvla.jpg
github: vyvas33/briskvla
---

<p class="text-muted" style="font-size: 0.9rem;">
Generative AI (10-623) course project | Carnegie Mellon University | Fall 2026
</p>

<div class="row justify-content-sm-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/briskvla_libero_tasks.png" title="LIBERO task suites" class="img-fluid rounded z-depth-0" %}
    </div>
</div>
<div class="caption">
    The four LIBERO task suites the models were evaluated on, with one example instruction each.
</div>

Vision-language-action (VLA) models let a robot follow a plain-language instruction, like "open the middle drawer of the cabinet", using only its camera images. To be useful in homes and workplaces, they have to react quickly on affordable hardware. Even the compact 0.45B-parameter SmolVLA takes 410 ms to produce each chunk of actions on a laptop RTX 3080, and 80% of that time is spent in its action expert, the part of the model that generates the motion. The expert runs once for every denoising step, so its depth sets the latency. The goal of this project was to halve the expert's depth while keeping most of its learned weights, and to stay within 3 points of the original model's task success.

**My role:** I made SmolVLA's action expert run with any chosen set of layers, which every smaller model in the project builds on. I wrote the first version of the tool that builds these smaller models, the latency profiler and the LIBERO evaluation pipeline, and led the final report revision.

**Skills:** PyTorch · Knowledge distillation · Vision-language-action models

### Approach

SmolVLA has a 16-layer vision-language backbone and a 16-layer action expert, where expert layer i reads backbone layer i. Our smaller "student" experts keep 8 of the 16 layers. We compared four ways to choose them, called early, late, spread and alternating.

<div class="row justify-content-sm-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/briskvla_layouts.png" title="8-layer placements" class="img-fluid rounded z-depth-0" %}
    </div>
</div>
<div class="caption">
    The four 8-layer placements, and the backbone layer that each kept expert layer reads.
</div>

Dropping layers throws away learned weights. Instead, FFN fusion keeps one attention block for each pair of layers and merges both layers' feed-forward networks into one wider network. The fused expert keeps 86% of the original weights, against 50% when layers are simply dropped. At batch size one, latency depends on depth rather than width, so the wider layers add no measurable time.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/briskvla_fusion.png" title="FFN fusion" class="img-fluid rounded z-depth-0" %}
    </div>
</div>
<div class="caption">
    FFN fusion merges two layers of the original model into one student layer.
</div>

With the early placement, the expert never reads the last 8 backbone layers, so we skip those too. This saves another 17 ms per chunk without changing the actions at all.

We trained each student for 5,000 steps on LIBERO demonstrations in two ways, either distilled from the original model (the teacher) or on the demonstrations alone. Each model was then evaluated on 400 episodes in the LIBERO simulator.

### Evaluation

The best student combines the early placement, FFN fusion, distillation and the backbone cut. It produces an action chunk in 236 ms instead of 410 ms, 42% faster, and succeeds on 79.8% of tasks against the teacher's 82.0%, a difference within the noise of the evaluation.

<div class="row justify-content-sm-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/briskvla_results.png" title="success vs latency" class="img-fluid rounded z-depth-0" %}
    </div>
</div>
<div class="caption">
    Left, task success against latency for every student. Right, latency per action chunk on an RTX 3080.
</div>

Comparing the students gave three findings.

- **Layer placement matters most.** Early was best and late worst, 7.4 points apart for distilled students.
- **Fusion rescues weak placements.** It raised alternating by 8.2 points when trained on demonstrations alone, but made little difference for early.
- **Distillation helps at 10 denoising steps.** It beat training on demonstrations alone for every placement, by about 6 points on average, but not at 1 step.

The teacher, run with a single denoising step (80.0% success at 113 ms), is still a strong baseline that no student beats on both speed and success. Distilled students also collapse at 3 denoising steps, likely because their output was only trained on 10-step trajectories. We are currently working on a fix. Each model was trained once and evaluated only on LIBERO.

### Conclusion and What Next?

Halving the action expert and fusing its feed-forward layers made SmolVLA 42% faster with no significant loss in task success. The next steps are to test the fix for the 3-step collapse, extend the method to larger VLAs such as π0.5 and to harder benchmarks, and measure latency on an embedded Jetson Orin Nano.
