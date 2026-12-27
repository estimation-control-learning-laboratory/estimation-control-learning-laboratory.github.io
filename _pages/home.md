---
title: "Home"
layout: homelay
sitemap: false
permalink: /
---

<style>
/* Lines up the opening text with the top of the photo frame when they sit side by side */
@media (min-width: 576px) {
  .home-intro { padding-top: 14px; }
}
/* One card for each research area, holding its own heading, text and picture */
.research-card { width: 100%; padding: 18px; background: #303030; border: 1px solid #444; border-radius: 6px; }
/* The card under the bio, stretched to end level with the research cards */
.design-build { font-size: 1.15rem; }
@media (min-width: 1200px) { .design-build { flex: 1 0 auto; } }
</style>

<p class="lead home-intro" style="font-size: 1.35rem; line-height: 1.5;">
At the Control, Estimation, and Learning Laboratory (CELL), we study how to control systems that are hard to model, and how to keep them safe.
</p>

<div class="row mt-4" style="font-size: 1.15rem;">
<div class="col-lg-6 mb-4 d-flex">
<div class="research-card">
<h4>Data-driven adaptive control</h4>
<p>We develop data-driven techniques that can control complex systems without a model, using only streaming data. This work is motivated by hypersonic propulsion and by vibration suppression in flexible structures.</p>
<div class="text-center">
<p style="margin:0;"><img src="{{ site.url }}{{ site.baseurl }}/images/vibration-beam.jpg" alt="Vibration suppression experiment on a cantilever beam" style="width:100%; border-radius:6px;"/></p>
</div>
</div>
</div>
<div class="col-lg-6 mb-4 d-flex">
<div class="research-card">
<h4>Safety and recovery control</h4>
<p>We develop theory for keeping a system within its safe limits. When a system starts outside those limits, our recovery techniques bring it back in finite time and keep it there, even when some of its parameters are unknown. This work is motivated by autonomous systems and robotics.</p>
<div class="text-center">
<p style="margin:0;"><img src="{{ site.url }}{{ site.baseurl }}/images/safety-recovery-figure.png" alt="Trajectories that start outside the safe set and return to it" style="width:100%; max-width:250px; border-radius:6px;"/></p>
</div>
</div>
</div>
<div class="col-lg-6 mb-4 d-flex">
<div class="research-card">
<h4>Legged locomotion</h4>
<p>We are beginning to study how legged robots can walk safely when the ground and the load they carry change. Our approach starts from control theory, with the goal of bringing safety guarantees to robots that learn as they move. This work is motivated by robots that must operate on uneven and unfamiliar terrain.</p>
<div style="display:flex; gap:4%; align-items:center;">
<div style="width:48%; text-align:center;">
<p style="margin:0;"><img src="{{ site.url }}{{ site.baseurl }}/images/legged-concept.jpg" alt="Concept rendering of a legged robot" style="width:100%; border-radius:6px;"/></p>
<p style="font-size:0.8rem; color:#bbb; margin:2px 0 0;">Concept rendering</p>
</div>
<div style="width:48%;">
<p style="margin:0;"><img src="{{ site.url }}{{ site.baseurl }}/images/legged-mechanism.svg" alt="Planar model of two legs carrying a shared load" style="width:100%;"/></p>
</div>
</div>
</div>
</div>
<div class="col-lg-6 mb-4 d-flex">
<div class="research-card">
<h4>Collaborative control</h4>
<p>We study how several aerial vehicles can carry a shared load together, when the motion of each one affects all the others. Our techniques coordinate the forces between the vehicles and the load, and we examine what is lost when each vehicle ignores the others. This work is motivated by aerial transport and multi-agent robotics.</p>
<div class="text-center">
<p style="margin:0;"><img src="{{ site.url }}{{ site.baseurl }}/images/collaborative-figure.png" alt="Three agents lifting one payload with cables" style="width:100%; max-width:250px; border-radius:6px;"/></p>
</div>
</div>
</div>
</div>

{% comment %} Previous introduction, not shown
## Welcome!

At **Control, Estimation, and Learning Laboratory (CELL)**, we design intelligent and adaptive controllers and estimators that thrive in unpredictable, real-world environments. We blend control theory, optimization, and machine learning to make robots, drones, and autonomous systems smarter, faster, and more robust.

### What We Do
**Control of complex cyber-physical systems**

We develop adaptive and learning algorithms that keep systems stable and performing when everything else goes off track.

- From aircraft and multicopters to robots and autonomous vehicles.
- Real-time learning, sudden disturbance recovery, broad operational envelopes.

**Data-driven estimation in dynamic systems**

We craft computationally efficient, data-driven algorithms for state and parameter estimation in complex dynamic systems including atmospheric and flow models, enabling real-time prediction and control with improved accuracy and performance.

### Why It Matters

Autonomous systems are everywhere. We push the frontier of intelligent systems by
- making systems that recover from the unexpected scenarios,
- reducing reliance on human intervention and human expertise,
- enabling smarter decision-making in high-stakes, real­-time scenarios, and 
- bridging theory and application — hybridizing classical control design with cutting-edge learning for truly resilient performance.
{% endcomment %}

<!-- 2025_11_16 - Run the following commands to build and serve the site locally:
bundle exec jekyll build
start .\_site\index.html
bundle exec jekyll serve --livereload
>

<!-- 
Control of Cyber-Physical Systems

Our research focuses on developing advanced control strategies for complex cyber-physical systems operating in uncertain and dynamic environments. By combining theoretical control design, simulation-based experimentation, and machine-learning techniques, we create controllers that adapt and learn in real time. Current efforts include the development of learning-based autopilots for aircraft and multicopters that can expand operational envelopes and maintain stability during sudden environmental or dynamic changes. These methods have broad applications in autonomous vehicles, industrial robotics, and flight control systems. Complementing this work, we also design computationally efficient, data-driven algorithms for state and parameter estimation in complex dynamic systems such as atmospheric and flow models, enabling real-time prediction and control with improved accuracy and performance.

<div class="container">
<div class="row">
<center>
<img src="{{ site.url }}{{ site.baseurl }}/images/CELL-2025.png" width="100%" alt="CELL lab photo"/><br/>
Estimation, Control, and Learning Laboratory (CELL) — lab photo.
</center>
</div>
</div>
<br/>

### About me

I am an Assistant Professor of Mechanical Engineering at the University of Maryland, Baltimore County (UMBC), where I direct the Estimation, Control, and Learning Laboratory (CELL).
My research focuses on developing data-driven and learning-based control and estimation techniques for complex mechanical and aerospace systems.
At CELL, we integrate tools from linear and nonlinear system theory, optimization, and machine learning to create adaptive algorithms that enable robust, real-time decision-making in uncertain and dynamic environments. Our work spans a range of applications, including robotics, autonomous systems, and unmanned aerial vehicles (UAVs).
-->