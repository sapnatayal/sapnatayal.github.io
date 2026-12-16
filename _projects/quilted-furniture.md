---
title: Processes of making with a domain-specific fabrication machine
subtitle: Human-Computer Interaction research paper
order: 2
cover: /assets/images/projects/quilted-furniture/cover.jpg
cover_alt: Quilted foldable lamp, chair and bag made with machine sewing
hero: hero.jpg
details: |
  # I first authored this paper in collaboration with Dr. Lea Albaugh, Dr. Jim McCann, and Dr. Scott Hudson.

  # Accepted to ACM Human Factors in Computing Systems, CHI 2025.

  [Full paper ↗](https://dl.acm.org/doi/10.1145/3706598.3713735)
  [Paper video ↗](https://www.youtube.com/watch?v=y7TktvS-8uM)
---
{% comment %}
  Images live in /assets/images/projects/quilted-furniture/ — drop files in with
  the names below and they replace the grey placeholders automatically.
  Images inside <div class="row"> line up side by side at the same height.
  A clip can be .mp4 (silent, loops) — change the src's ending if yours is a .gif.
{% endcomment %}
<div class="project-intro pgrid">
<p>How can we harness the unique capabilities of the overlooked CNC sewing machine, traditionally only used to make soft blankets, and expand its fabrication possibilities? Deployable objects allow quick activation and compact storage but often require intricate assembly processes.</p>
<p>We establish a novel rapid, scalable method to fabricate functional objects using a large computer-controlled quilting machine (11 ft / 3.4 m wide). Rigid materials like plywood or acrylic are sandwiched between fabric layers and secured through sewing, forming soft hinges. These hinges allow smooth transitions into three-dimensional forms with minimal post-processing.</p>
</div>
<div class="row">
{% include figure.html src="overview-backpack.jpg" alt="Wearing the quilted backpack" %}
{% include figure.html src="overview-chair.jpg" alt="Sitting in the quilted lounge chair" %}
</div>
<div style="margin-top: var(--gap)">
{% include figure.html src="table-steps.jpg" caption="Flat-to-shape steps of the side table" %}
</div>

<h2 class="section-title"><span class="chapter-num">01</span>Method Overview</h2>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Leveraging the machine’s strengths</h3>
<p>Modern CNC quilting machines, offer precision, reliability, and scale. However, their potential remains largely untapped beyond flat, fabric-based products like quilts. We take advantage of the machine’s unique features to craft unique, surprising, fully functional objects.</p>
</div>
<div class="chapter-media">
{% include figure.html src="method-machine.jpg" span="2" caption="Longarm Quilting Machine. Fabric is tensioned over the rollers." %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Human-machine co-creation</h3>
<p>Establishing an incremental fabrication process with alternating passes of sewing pockets and placing inserts.</p>
</div>
<div class="chapter-media">
{% include figure.html src="method-sewing.mp4" span="2" caption="Computer-controlled sewing and panel insertion for the backpack design (10x speed)." %}
</div>
</section>

<h2 class="section-title"><span class="chapter-num">02</span>Designed Objects</h2>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>1. Lamp</h3>
<p>Made up of four panel types for localized functions to achieve dynamic functionality: plain acrylic at the base, cardstock-laminated panels in the inner ring, LED-integrated "active" panels in the upright section, and open spaces at the top for a graceful fabric drape as the lampshade.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="lamp-1.mp4" alt="Deploying the lamp" %}
{% include figure.html src="lamp-2.jpg" alt="The lamp, lit" %}
</div>
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>2. Backpack</h3>
<p>Inspired by packaging design, a tendon cord system transforms the bag from flat to 3D and doubles as the straps. Made of 3/16" plywood inserts. Gusset panels remain flexible with Velcro for selective attachment and locking.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="backpack-1.mp4" alt="Deploying the backpack" %}
{% include figure.html src="backpack-2.jpg" alt="The backpack" %}
</div>
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>3. Side Table</h3>
<p>Transforming with a simple tug secured with a spring cord lock while in use.</p>
<p>The cord acts on short rectangular struts, which meet in the center under the tabletop when fully deployed, stopping further movement.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="table-1.mp4" alt="Deploying the side table" %}
{% include figure.html src="table-2.jpg" alt="The side table" %}
</div>
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>4. Lounge Chair</h3>
<p>A large (60" by 56" when flat) chair designed to support an adult’s weight. The insert panels, made from 1/2" plywood cut on a CNC router, are designed to meet face-to-face when deployed. Neodymium magnets, glued into milled pockets, allow the chair to "snap" into place, aligning the panels, while the fabric and panels carry the primary loads.</p>
</div>
<div class="chapter-media">
<div class="row">
{% include figure.html src="chair-1.mp4" alt="Deploying the lounge chair" %}
{% include figure.html src="chair-2.jpg" alt="The lounge chair" %}
</div>
</div>
</section>

<h2 class="section-title"><span class="chapter-num">03</span>Design Process</h2>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Sewing Possibilities</h3>
<p>A research-through-design process to play with different sewing and gathering methods and studying their effects.</p>
</div>
<div class="chapter-media">
{% include figure.html src="process-sewing.jpg" span="2" alt="Sewing and gathering samples" %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Geometry and Method Tuning</h3>
<p>Prototyping possible forms.</p>
</div>
<div class="chapter-media">
{% include figure.html src="process-geometry.jpg" span="2" alt="Form prototypes" %}
</div>
</section>

<h2 class="section-title"><span class="chapter-num">04</span>Technical Process</h2>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Scaling up</h3>
<p>We adapt the machine (11 ft × 25 in sewing area) for large scale rigid panel fabrication by replacing the typical fabric rolling method with a height-adjustable table. A weighted rod threaded through the fabric edge maintains tension and alignment during stitching.</p>
</div>
<div class="chapter-media">
{% include figure.html src="tech-chair-fabrication.mp4" span="2" caption="Chair fabrication process where a table and weights are used to build objects larger than the bed size." %}
{% include figure.html src="tech-machine-setup.png" span="2" caption="Left: Original machine set up. Right: Our modifications to expand fabrication scope." %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Path and Panel Sequence Algorithm</h3>
<p>In the paper, we formalize a repeatable design space to share our discoveries. Reach out for more information!</p>
</div>
<div class="chapter-media">
{% include figure.html src="tech-path-sequence-1.png" span="2" alt="Path and panel sequence diagram" %}
{% include figure.html src="tech-path-sequence-2.png" span="2" alt="Path and panel sequence diagram, continued" %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Putting the CNC Sewing machine together!</h3>
<p>Mid-project we needed to move the machine (~13’ by 5’) from it’s original home in Robotics to the HCI lab across campus. Taking the machine apart and putting it back together was an incredible opportunity to learn about its workings and nuances of operating it!</p>
</div>
<div class="chapter-media">
{% include figure.html src="tech-machine-move.mp4" span="2" alt="Reassembling the CNC sewing machine" %}
</div>
</section>
