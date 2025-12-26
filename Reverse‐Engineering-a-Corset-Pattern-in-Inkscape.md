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

Once the panels have been traced on paper and scanned, the next step is to rebuild them as clean, structured vector geometry in Inkscape.

At this stage, accuracy and consistency are more important than visual smoothness.

---

### 4.1 Importing and scaling the scan

Panel scans are ideally saved as **JPG** files and either opened directly in Inkscape or imported into an existing document.

After opening the scan:

1. Open **Document Properties** (`Ctrl+Shift+D`) and confirm the working units (typically mm).
2. Open **Transform** (`Ctrl+Shift+M`) → *Scale*.
3. Set scale according to scan DPI:
   - **600 DPI → scale = 16**
   - **300 DPI → scale = 8**
4. Enable **Scale proportionally**.
5. Click **Apply**.

After scaling:
- use the **Measure tool (`M`)** to measure the graph paper inserted during scanning
- verify that the measured size matches the real-world dimensions

If the scale does not match:
- stop here and correct it
- do not continue tracing on an incorrectly scaled scan

---

### 4.2 File structure: one panel per file

At the beginning, it is strongly recommended to work with:

- **one panel = one Inkscape file**

This simplifies:
- tracing
- geometry cleanup
- later comparison between panels

Panels can be merged into a single document only after their geometry is finalized.

---

### 4.3 Snapping and preparation

Before tracing:

- enable snapping
- enable snapping to nodes and paths
- lock the scanned image layer

This ensures clean joins and predictable geometry.

---

### 4.4 Tracing strategy (important)

Panels are **not drawn as a single closed path**.

Instead, each panel is built from **explicit, meaningful segments**:

- waist line
- upper half of left seam
- lower half of left seam
- upper half of right seam
- lower half of right seam
- top edge curve
- bottom edge curve

This structure is required both for clarity and for compatibility with the `corset-viewer` tool.

Do **not** merge these segments into one path at this stage.

---

### 4.5 Drawing the panel geometry

Use the **Pen tool** (`B`) to draw straight reference lines first:

1. Draw straight seam segments and edges.
2. Place nodes deliberately where:
   - the waist line crosses a seam
   - a curve logically begins or ends

Once the straight geometry is in place:

- switch to the **Node tool** (`N`)
- convert nodes to smooth where appropriate
- pull Bézier handles from nodes to form curves  
  (`Shift + left mouse drag`)

Curves are created by adjusting node handles, **not** by freehand drawing.

> The goal is controlled geometry, not artistic smoothness.

---

### 4.6 Creating the waist line

The waist line is derived from the marked waist tape reference.

Once all seam and edge curves are drawn:

1. Identify the waist tape position on the scan.
2. Create a straight waist line intersecting the left and right seam at the correct height.
3. Use this line to:
   - split seams into upper and lower segments
   - align the panel vertically

This waist line becomes the primary reference for:
- later alignment of panels
- circumference calculations
- interaction with `corset-viewer`

> Do not attempt to “eyeball” the waist line.  
> It must be explicitly defined in the geometry.

*A GIF demonstrating this step should be placed here.*

---

### 4.7 Panel structure required by `corset-viewer`

For compatibility with the `corset-viewer` tool, each panel must follow a consistent structure:

- panel geometry must be grouped
- waist line must be explicitly identifiable
- decorative or annotation elements must be separate

A recommended structure:
panel_X
├─ geometry
│ ├─ seam_left_upper
│ ├─ seam_left_lower
│ ├─ seam_right_upper
│ ├─ seam_right_lower
│ ├─ top_edge
│ ├─ bottom_edge
│ └─ waist_line
├─ annotations
└─ construction

Only elements inside `geometry` are used by the viewer.

---

### 4.8 Practical notes

- Do not add seam allowances at this stage.
- Do not smooth curves to “look nice”.
- Maintain seam length consistency between adjacent panels.
- Small geometric errors (±1 mm) are acceptable and expected.
- Final refinement happens through mock-ups, not in 2D alone.

---

*A short GIF showing the tracing of a single panel should be placed near sections 4.4–4.5.*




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
