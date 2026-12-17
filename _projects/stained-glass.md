---
title: Computational planning tool for stained glass
subtitle: Human-Computer Interaction research paper
order: 1
year: 2026
cover: /assets/images/projects/stained-glass/balloon-dog.jpg
cover_alt: Balloon dog stained glass design, its cut plan, and the finished piece
details: |
  Under review, 2026.
---
{% comment %}
  Images live in /assets/images/projects/stained-glass/.
  placement-loop.png isn't in the folder yet, so it shows as a grey placeholder.
{% endcomment %}
<div class="project-intro pgrid">
<p>How do glass artists translate a design onto the glass they have on hand, in a way that is both feasible to cut and keeps as much usable glass for future work as possible? Hand-cut glass is a tightly constrained process: cuts must run edge to edge, cannot make sharp turns, and must stay within a minimum turning radius. As the number of pieces on a sheet grows, it becomes harder to find an arrangement and cut order that leaves behind large, reusable fragments rather than scattered scrap.</p>
<p>We present a planning tool that makes a feasible, material-conscious fabrication plan from an artist’s design and photographed glass sheets. It plans each piece’s placement and cut sequence under the constraints of hand-cut glass, optimizing for the largest remaining fragment rather than total material saved.</p>
</div>
<div style="margin-top: var(--gap)">
{% include figure.html src="balloon-dog.jpg" w="3000" h="1020" caption="Balloon dog design, its placement and cut plan, and the finished piece." %}
</div>

<section class="chapter pgrid section-start">
<div class="chapter-text">
<h2 class="section-heading">Why Glass Is Hard to Plan</h2>
<h3>Glass cannot be cut arbitrarily</h3>
<p>Unlike wood, acrylic or fabric, every cut in glass must run edge to edge. A score line only controls where a crack starts; the fracture itself follows whatever path relieves stress the fastest. Straight lines and shallow, single-direction curves are less likely to fracture off course, while concave curves are approached through a series of smaller relief cuts.</p>
</div>
</section>

<section class="chapter pgrid section-start">
<div class="chapter-text">
<h2 class="section-heading">The Tool</h2>
<h3>From design and glass to a placement and cut plan</h3>
<p>The artist uploads a design image, and the tool extracts each pattern piece. They then photograph each glass sheet with a measurement reference and trace its outline. Tracing is manual so that the artist decides what counts as usable glass, since sheets can have cracks from earlier cuts, thick raw edges, or bubbles. Finally, they assign pieces to sheets and run the layout search.</p>
</div>
<div class="chapter-media">
{% include figure.html src="UI Overview.jpg" span="2" w="2800" h="920" caption="The tool’s three panels: Design, Sheets, and Assign &amp; Output." %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Placement, cut simulation, scoring</h3>
<p>For each piece in turn, the tool places it by matching its edges and corners to the sheet’s boundaries, as many artists do in practice. It then simulates the cuts an artist would need to make to isolate the piece, and scores the fragments left behind.</p>
</div>
<div class="chapter-media">
{% include figure.html src="placement-loop.png" span="2" caption="The per-piece placement loop." %}
</div>
</section>
<section class="chapter pgrid">
<div class="chapter-text">
<h3>Scoring by largest fragment</h3>
<p>Two layouts can leave the same total scrap area and still differ enormously in what that scrap is good for. One large, continuous fragment can become a larger piece in a future project; the same area split across many smaller fragments cannot. So rather than scoring by total material saved, the tool scores by the size of the largest remaining fragment.</p>
</div>
<div class="chapter-media">
{% include figure.html src="flower-layout.jpg" span="2" w="3000" h="1323" caption="Flower design placed across three sheets, with numbered cuts." %}
{% include figure.html src="sun-quilt-layout.jpg" span="2" w="3000" h="1323" caption="Sun-quilt design with grouped pieces placed across four scrap sheets." %}
</div>
</section>

<div style="margin-top: var(--gap)">
{% include figure.html src="flower-process.jpg" w="2959" h="850" caption="Cutting the flower by hand from the tool’s plan, from templates on glass to the finished piece." %}
</div>
