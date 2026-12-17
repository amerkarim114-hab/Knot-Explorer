<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# KNOT — torus knots you can reshape

A single closed loop on the surface of a doughnut, wrapped p times around the ring and q times
through the hole, swept into a real tube in 3D. Change either winding number and the geometry is
rebuilt, with the length and triangle count recomputed from the new curve.

**Live:** https://amerkarim114-hab.github.io/Knot-Explorer/

## How it works

- Curve: `x = (R + r·cos(qt/p))·cos t`, `y = (R + r·cos(qt/p))·sin t`, `z = r·sin(qt/p)`,
  sampled from `t = 0` to `2πp`, then swept with `THREE.TubeGeometry`.
- Colour follows the tangent direction, so the hue shift marks how the loop turns and the seam
  shows where it closes.
- When p and q share a factor the loop is not one knot but several separate loops, and the page
  says so instead of pretending otherwise.
- The (p,q) and (q,p) knots are the same knot: change both sliders and compare.

## Stack

JavaScript (ES modules, no build step), Three.js r160, plain CSS custom properties for the two
themes, bilingual English / Arabic interface with a full right-to-left switch.

## Run it

Open `index.html`. The only network request is the Three.js module from unpkg.

---

Built by Amer Karim.
