---
title: 24e Steering Wheel
subtitle: Human Factors and Engineering Design for a race car
order: 3
cover: /assets/images/projects/24e-steering-wheel/cover.jpg
cover_alt: 24e steering wheel
hero: hero.jpg
details: |
  Human Factors · DFM/DFA · CMF · Rapid Prototyping · Concept to Manufacturing · SolidWorks, Keyshot
---
{% comment %}
  Images live in /assets/images/projects/24e-steering-wheel/ — drop files in with
  the names below and they replace the grey placeholders automatically.
  Images inside <div class="row"> line up side by side at the same height.
{% endcomment %}
<div class="project-intro pgrid">
<p>Carnegie Mellon Racing builds an electric race-car from scratch every year to compete in FSAE competitions. For 24e, I led the Driver Systems sub-team through the development of all cockpit systems, everything concerning driver experience and safety.</p>
<p>The steering wheel is the driver’s primary connection to the car. I designed 24e’s to feel like an extension of the hand—intuitive and minimally distracting—while ensuring structural robustness, efficient packaging, and an elegant form.</p>
</div>
{% include figure.html src="overview-photo.jpg" alt="The 24e steering wheel" %}
<div style="margin-top: var(--gap)">
{% include figure.html src="overview-strip.jpg" alt="Steering wheel views" %}
</div>

<h2 class="section-title"><span class="chapter-num">01</span>Design Overview</h2>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Built up in layers</h3>
<p>The wheel is built around a structural carbon-fiber plate with a honeycomb-Nomex core and a solid carbon hardpoint. A 10-pin electronic quick-disconnect communicates input from 4 buttons and regenerative braking paddles. 3D-printed enclosures, sealed with an O-ring, house electronics and provide ergonomic grip geometry.</p>
</div>
<div class="chapter-media">
{% include figure.html src="layers-exploded.mp4" span="2" alt="Exploded render of the wheel's layers" %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Efficiently packaged components</h3>
<p>Instead of conventionally enclosing the entire wheel, I focus around the small 50x30mm PCB and design a half-enclosure. This reduces mass, critical in race-car design, and allowed exploration of bolder wheel forms.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="packaging-bottom.jpg" alt="Underside of the wheel" %}
{% include figure.html src="packaging-pcb.jpg" alt="Half-enclosure around the PCB" %}
</div>
</div>
</section>

<h2 class="section-title"><span class="chapter-num">02</span>Developing Driver Criteria</h2>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Wheel positioning</h3>
<p>I conducted tests on previous cars and our ergonomics rig to establish how much the wheel could move relative to the driver, informing the geometry of the steering column, front roll hoop and dashboard, and other driver systems.</p>
</div>
<div class="chapter-media">
{% include figure.html src="positioning-graph.jpg" span="2" caption="Empirically benchmarking 23e’s (previous car) wheel position to relate CAD to physical space relative to different drivers." %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Controls</h3>
<p>I worked with drivers and software engineers to ensure quick access to key controls on the steering wheel and dashboard for easy mode testing during track sessions. The wheel contains essential buttons to reduce complexity and distractions on the road.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="controls-discussion.jpg" caption="Leading discussions between stakeholders." %}
{% include figure.html src="controls-layout.jpg" caption="Essential controls on the steering wheel. Tactile controls for software tuning &amp; testing on the dashboard." %}
</div>
</div>
</section>

<h2 class="section-title"><span class="chapter-num">03</span>Design Process</h2>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Visualizing Ideas</h3>
<p>Exploring form silhouettes with reference to component placements and clearances for compact packaging.</p>
</div>
<div class="chapter-media">
{% include figure.html src="process-drawing.jpg" span="2" alt="Form silhouette sketches" %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Rapid Prototyping</h3>
<p>Hand-prototyping with foam to establish an intuitive feel for scale and proportion.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="prototyping-foam-1.jpg" alt="Foam prototypes" %}
{% include figure.html src="prototyping-foam-2.jpg" alt="Holding a foam prototype" %}
</div>
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Ergonomic Feedback Studies</h3>
<p>Assembling quick prototypes to work between CAD and the physical world from driver feedback.</p>
<p>Asked questions about button accessibility, cutout tightness and thickness and, pain points and movement restrictions for different positions.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="feedback-print-1.jpg" alt="3D-printed prototype" %}
{% include figure.html src="feedback-print-2.jpg" alt="3D-printed prototype in hand" %}
</div>
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Embedded Textures and Detailing</h3>
<p>Enclosures printed in Nylon 12 through SLS 3D printing. This process allowed a finer surface finish.</p>
<p>Through a UV displacement map on Keyshot, I experiment with bump textures to avoid grip tape. Button labels, and our team’s logo was also embedded into the print to avoid flaky stickers.</p>
</div>
<div class="chapter-media">
{% include figure.html src="texture-grip.jpg" span="2" alt="Textured grip render" %}
</div>
</section>

<h2 class="section-title"><span class="chapter-num">04</span>Manufacturing</h2>
<div style="margin-top: calc(var(--gap) * 2)">
{% include figure.html src="manufacturing-texture.jpg" caption="Final texture radiates center outwards following a square knurl bump map." %}
</div>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Carbon-fiber plate</h3>
<p>Wet-layup, and waterjet cut in house.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="carbon-plate-1.mp4" alt="Wet layup of the carbon-fiber plate" %}
{% include figure.html src="carbon-plate-2.mp4" alt="Waterjet cutting the plate" %}
</div>
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Assembly</h3>
<p>Wiring and sealing electronics with RTV.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="assembly-1.jpg" alt="Wiring the electronics" %}
{% include figure.html src="assembly-2.jpg" alt="Sealing the enclosure" %}
</div>
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>In use!</h3>
<p>She survived being thrown during egress practice :)</p>
</div>
<div class="chapter-media">
{% include figure.html src="in-use.mp4" span="2" alt="The wheel in use during egress practice" %}
</div>
</section>
