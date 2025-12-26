This page documents the workflow used to reverse-engineer a corset pattern from an existing, well-fitting corset and rebuild it as a clean, editable vector pattern in Inkscape.

The goal is **not** to blindly copy an existing corset, but to extract its usable geometry, correct wear-related distortions, and arrive at a pattern that can be iterated, modified, and rebuilt.

This workflow assumes prior knowledge of corset construction and patternmaking basics.

---

## 1. Choosing the Reference Corset

The reference corset should:

- fit extremely well on the body
- be worn enough to represent real long-term use
- match the intended silhouette (hourglass vs conical / inverted triangle)
- **be something you are willing to destroy**😉

**Important note:**  
A heavily worn corset **cannot be copied directly**. Top and bottom edges are often deformed by wear and must be redesigned later.

In this project, a *No Line Libra 28”* corset was used as the reference.

---

## 2. Taking the Corset Apart

The corset is carefully cut apart **panel by panel**.

Before cutting:
- mark the waist tape position as accurately as possible
- optionally add a secondary reference (e.g. adhesive tape) to preserve panel alignment before separation

Key points:
- panels are separated **without seam allowances**
- center lines and panel orientation are preserved
- wear-damaged edges are left as-is (they will be redesigned)

---

## 3. Tracing and Scanning the Panels
<img width="800" height="1337" alt="image" src="https://github.com/user-attachments/assets/faf2ba22-acda-446b-aef0-c0826265ca70" />

Each panel is:

- flattened as naturally as possible  
- traced onto paper  
- scanned at sufficient resolution  

Because the reference corset had been worn extensively, many panels were visibly deformed by use.  
To compensate for this, the **center bone channel of each panel was used as a geometric reference**.

Before tracing:
- the panel was aligned so that the center bone channel was straightened into a flat plane  
- a ruler was used to visually align the channel as a straight vertical reference  
- the rest of the panel was then flattened relative to this corrected center line  

This helps remove curvature introduced by long-term wear and restores the panel’s intended vertical geometry before digitization.

### Scan scale verification

Before scanning, it is strongly recommended to place a **piece of graph paper** (or any paper with a known grid size) into the empty area of the scanner bed.

After importing the scan into Inkscape:
- verify that the grid dimensions match their real-world measurements  
- confirm that the scan has not been scaled by the scanner software or driver  
<img width="800" height="383" alt="image" src="https://github.com/user-attachments/assets/1a7436e5-dd2c-4c1e-9a4b-326e94d6e403" />


This simple step makes it easy to detect and correct scaling errors before any vector tracing begins.

### Practical observations

- mesh or very soft materials often cannot be scanned directly  
- tracing to paper first yields more stable geometry  
- expect ±1 mm error from pen offset and scanning  

These inaccuracies are normal and are addressed later during digital cleanup and pattern iteration.

---

## 4. Rebuilding Panels in Inkscape

Each panel is rebuilt as a clean vector shape in Inkscape.

Workflow:
- one panel = one vector shape
- each panel is handled independently
- no seam allowances are added at this stage

Critical rules:
- **seam lengths between adjacent panels must match**
- geometry is adjusted by moving curves and handles, not by freehand distortion
- panel heights may differ between left and right seams (this is normal)

At this stage, the pattern is still a *raw geometric reconstruction*.

---

## 5. Waist Line as the Primary Reference

The waist line is the **single most important constraint** in the pattern.

Principles:
- all panels are aligned to the waist line
- the waist line should be as planar as possible
- minor deviations caused by wear are corrected here

Once the waist line is stabilized:
- top and bottom edges can be redesigned independently
- panel rotations in 3D become predictable

---

## 6. Redesigning Top and Bottom Edges

Because the original corset was worn, the top and bottom edges **cannot be copied directly**.

Instead:
- a new top edge is designed based on:
  - intended silhouette
  - body anatomy
  - panel orientation
- the same applies to the bottom edge

**Important observation:**

> In conical / inverted-triangle designs, apparent “breaks” in the 2D outline are expected.

These are not errors, but a consequence of:
- panels changing angle relative to the waist plane
- valid slope transitions occurring **in seams**, not inside panels

Attempting to over-smooth these transitions usually introduces worse 3D distortion.

---

## 7. First Mock-Up and Reality Check

The first mock-up is used to validate:

- waist fit
- top and bottom flare
- panel stability (especially front and back panels)
- zipper and closure behavior

Findings from the mock-up feed directly back into pattern changes.

Typical outcomes:
- waist circumference differs slightly from the target value
- top or bottom requires local reduction
- some panels require additional stiffness or reinforcement

At this stage, **the body always wins over the drawing**.

---

## 8. Iterations (V1 → V2 → V2.x)

Pattern iterations are driven by:
- measured deviations from target circumference
- observed flare during wear
- closure behavior (zipper vs lacing)

Example adjustments:
- global reduction (e.g. –1 mm per panel edge)
- localized reduction near top or bottom only
- redistribution of height inside transition panels

Each iteration preserves:
- seam length consistency
- waist line alignment

---

## 9. Relation to the Corset Viewer Tool

The Inkscape pattern is the authoritative source.

The `corset-viewer` tool exists to:
- visualize panel orientation in 3D
- understand angle transitions between panels
- confirm that 2D “breaks” correspond to valid 3D geometry

It is **not** a physics simulator and does not replace mock-ups.

---

## 10. Key Takeaways

- Reverse-engineering is interpretation, not copying
- Wear distortion must be corrected, not preserved
- Seam lengths matter more than visual smoothness
- Apparent 2D imperfections often represent correct 3D behavior
- Mock-ups are mandatory
