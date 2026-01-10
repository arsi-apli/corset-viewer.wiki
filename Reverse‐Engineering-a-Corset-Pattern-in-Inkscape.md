## Introduction

This page documents the workflow used to reverse-engineer a corset pattern from an existing, well-fitting corset and rebuild it as a clean, editable vector pattern in Inkscape.

The goal is not to blindly copy an existing corset, but to extract its usable geometry, correct wear-related distortions, and arrive at a pattern that can be iterated, modified, and rebuilt.

Although the process is demonstrated using a physically worn corset as the reference object, the same workflow can also be applied to:
- digitizing paper patterns
- reconstructing patterns from PDFs
- refining existing digital patterns with unclear or degraded geometry

In these cases, the reference is a 2D pattern source rather than a finished garment.  
The core principles remain the same:
- accurate reconstruction of panel geometry
- establishing the waist line as the primary geometric constraint
- assembling panels into a combined layout
- redesigning top and bottom edges in a controlled, visual way

This workflow assumes prior knowledge of corset construction and basic patternmaking concepts.


---

## 1. Choosing the Reference Corset

The reference corset should:

- fit extremely well on the body
- be worn enough to represent real long-term use
- match the intended silhouette (hourglass vs conical / inverted triangle)
- **be something you are willing to destroy**😉

### Important note: Waist line as the primary geometric constraint

**The waist line is the single most important constraint in the pattern.**

It is the only horizontal reference that directly controls the global geometry of the corset and the angular relationship between panels. All other curves (top and bottom edges) are secondary and may be redesigned if necessary — the waist line must not be guessed.

Because of this, the waist line should also be used as a *filter* when deciding whether an existing corset is suitable as a reference for reverse-engineering.

A corset may *not* be a good candidate if:
- the waist tape position is no longer clearly identifiable
- the waist area is heavily distorted by long-term wear
- the corset has been repeatedly tightened asymmetrically
- the original waist measurement is unknown or inconsistent

If the waist line cannot be reliably reconstructed, the resulting pattern geometry will be compromised regardless of how accurately the panel outlines are traced.

For worn corsets, the waist line should always be reconstructed from multiple indicators (visible waist tape marks, secondary reference tape, symmetry checks across panels), and validated across all panels before proceeding further.


**Important note:**  
A heavily worn corset **cannot be copied directly**. Top and bottom edges are often deformed by wear and must be redesigned later.


In this project, a [No Line Libra 28”](https://github.com/arsi-apli/corset-viewer/tree/master/patterns/Libra) corset was used as the reference.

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
<img width="387" height="794" alt="image" src="https://github.com/user-attachments/assets/9e832128-713e-4eec-9f3d-19af2f15d426" />


This simple step makes it easy to detect and correct scaling errors before any vector tracing begins.

### Practical observations

- mesh or very soft materials often cannot be scanned directly  
- tracing to paper first yields more stable geometry  
- expect ±1 mm error from pen offset and scanning  

These inaccuracies are normal and are addressed later during digital cleanup and pattern iteration.

---

# 4. Digitizing Panels in Inkscape

This section describes how to convert scanned corset panels into clean, structured vector geometry suitable for further processing and for use with the **corset-viewer** tool.

---

## 4.1 Importing and Scaling the Scan

1. Scan the traced panel at a known DPI  
   - Recommended: **600 DPI**  
   - Minimum usable: **300 DPI**

2. Open the scan in Inkscape:
   - Open the JPG directly, or
   - Import it into an existing document

3. Set document units:
   - Open **Document Properties** (`Ctrl + Shift + D`)
   - Set units to **mm**

4. Scale the scanned image to real size:
   - Select the scanned image
   - Open **Transform** (`Ctrl + Shift + M`)
   - Use **Scale**
     - **600 DPI → 16 %**
     - **300 DPI → 32 %**
   - Enable **Scale proportionally**
   - Apply
![import (2)](https://github.com/user-attachments/assets/a5e9a50e-96f9-4cf6-9664-9223cde3037e)


5. Verify scale correctness:
   - Use **Measure Tool** (`M`)
   - Measure the squared paper included in the scan
   - Dimensions must match real-world values

> Always include a piece of squared paper in the scan to verify scale accuracy after import.

---

## 4.2 File Structure and Organization

Recommended workflow:

- **One panel = one SVG file**
- Each file contains:
  - Only geometry relevant to that panel
  - No merged paths
  - No decorative labels

This keeps geometry stable and compatible with scripting and later assembly.

---

## 4.3 Required Geometry for Each Panel

Each panel must contain **separate paths** with clear semantic meaning.

**Mandatory paths:**
- `waist_line`
- `seam_left_upper`
- `seam_left_lower`
- `seam_right_upper`
- `seam_right_lower`
- `top_edge`
- `bottom_edge`

⚠️ **Never merge these paths into a single curve.**



---

### 4.4 Deriving the Waist Line

To create a midpoint reference between two waist tape markers:

- Draw a short helper line between the two waist tape marks (Pen Tool)
- Select that helper line
- Use **Path → Insert Node** to add a node in the middle  
  (alternatively, double-click the segment)
- This midpoint becomes the waist reference point for that seam
- Enable **Snap** mode
- Create the waist line with the Pen Tool  
  (click to create start node, click to create end node, press Enter to finalize the line)
- Repeat for both left and right seams of the panel

#### Verification using Measure Tool (important)

Before proceeding, it is strongly recommended to verify the waist tape width:

- Activate the **Measure Tool (M)**
- Measure the distance between the two waist tape reference marks on each seam
- The measured width should be approximately the same on all panels

Because the waist tape has a **constant width around the entire corset**, all measured values should match within a small tolerance.

**Practical guideline:**
- Differences up to **±1 mm** are usually acceptable
- Larger deviations indicate a problem (panel deformation, tracing error)

Detecting this early makes it much easier to correct errors before assembling panels into a combined SVG.

![waist_line](https://github.com/user-attachments/assets/f475690b-4f73-4b41-9b18-e16fae65ae26)

---
## 4.5 Tracing the Panel Geometry

1. Enable snapping:
   - Snap to nodes
   - Snap to paths

2. Initial tracing:
   - Use **Pen Tool (B)**
   - Draw straight segments following the panel edges (click to create start node, click to create end node, enter to finalize line)

3. Convert to curves:
   - Switch to **Node Tool (N)**
   - Select a node
   - Hold **Shift + Left Mouse Button**
   - Drag to pull Bézier handles

4. Shape refinement:
   - Adjust curves gradually
   - Avoid changing seam lengths after tracing

> Geometry stability is more important than visual smoothness at this stage.
![panel_tracing](https://github.com/user-attachments/assets/35bfb2a1-5831-446f-9d90-c80cbfb7065d)

---

## 4.6 Marking Waist Tape and Reference Lines

During tracing, add **temporary reference marks**:

- Short horizontal marks where the **waist tape** was located
- Optional reference marks for:
  - Adhesive tape
  - Center alignment

These marks should live in a **separate helper group**, for example:

/markers
waist_left
waist_right
tape_reference

They are used only for deriving the waist line and validation.
![marks](https://github.com/user-attachments/assets/96784c75-1dfc-486c-bc0f-3b5fbf556df2)

---


## 4.7 Moving or Reshaping Geometry Without Breaking the Panel

⚠️ **This is critical.**

When adjusting any part of a panel, **never move a single node in isolation**.

### General Rule

Any geometric change must include **all curves that share that boundary**.

---

### Seam length consistency

Every seam in a corset pattern must match its neighboring seam **in total length**.

When reshaping geometry:
- seam lengths must remain equal between adjacent panels
- changes to curvature must not introduce stretching or shortening on only one side

Breaking seam-length equality will result in:
- panels that cannot be sewn together cleanly
- forced easing during construction
- unintended distortion of the final garment

---

### Checking seam lengths

The current seam length can be verified using **corset-viewer** or directly in **Inkscape**.

**Using corset-viewer:**
- Inspect the seam-length information displayed by corset-viewer
- This is the most reliable way to validate seam consistency across the entire pattern
<img width="1329" height="735" alt="image" src="https://github.com/user-attachments/assets/4db999c0-5d8e-4c8f-b160-3ffb73d245ef" />
<img width="1330" height="738" alt="image" src="https://github.com/user-attachments/assets/879ef2e7-34a1-43ed-8b0b-5f5fb3c47b7b" />


**Using Inkscape:**
- Select the seam path
- Use  
  `Extensions → Visualize Path → Measure Path`
- Read the reported path length
- Repeat the measurement on the corresponding seam of the adjacent panel

⚠️ **Important:**  
Before measuring a seam, always **remove the previous measurement** (delete the generated measurement object).  
Otherwise, multiple measurements will accumulate.


This allows immediate detection of:
- accidental length changes
- asymmetrical adjustments
- cumulative errors introduced during multiple edits

Seam length checks should be performed **after every meaningful geometric modification**.

---

### Example: Moving the lower-left corner of a panel

To move the lower-left corner safely:

1. Switch to **Node Tool (N)**
2. Hold **Shift**
3. Select:
   - Nodes on the **left lower seam**
   - Nodes on the **bottom edge**
4. Use **drag selection** to include *all relevant nodes*
5. Move them together
![moveLowerLeft](https://github.com/user-attachments/assets/8933f005-9b8f-4454-beca-949e62548ef8)


This ensures:
- Seam length is preserved
- Bottom curve remains continuous
- Panel does not tear apart geometrically

---

### Example: Narrowing or widening a panel

To narrow or widen a panel:

- Select **both seams**
- Include **upper and lower seam halves**
- Include waist line node if affected
- Move nodes symmetrically

> If a node belongs to multiple curves conceptually, it must be moved together with all related nodes.
![widening](https://github.com/user-attachments/assets/74bc3c18-e3f3-450c-b5ad-ba8f59680790)

---

## 4.8 Practical Notes and Expected Errors

- Mesh or very soft fabrics often cannot be scanned directly
- Tracing to paper first yields more stable geometry
- Expect:
  - ±1 mm error from pen offset
  - Minor scan distortion

These errors are normal and should be corrected **after panel assembly**, not per panel.

---

## 4.9 Preparing a Panel for Corset Viewer and Assembly into a Combined SVG

Before a panel can be used in **Corset Viewer** and later assembled into a combined corset SVG, it must be properly grouped and its elements must use **strictly defined IDs**.

---

### Grouping the Panel

1. Make sure the SVG file contains **only one panel**.
2. Select **all elements** of the panel:
   - `Ctrl + A`
3. Group them:
   - Right click → **Group**
   - or `Ctrl + G`

Each panel **must be a single top-level group**.

---

### Opening the XML Editor

1. Open:
   - **Edit → XML Editor**
   - or `Ctrl + Shift + X`
2. Select individual paths inside the panel group.
![naming](https://github.com/user-attachments/assets/180fc567-6df0-4286-b81e-8b1a76d57e7c)

---

### Required ID Naming Convention

Each functional element of the panel must have a **unique and correctly named ID** so that Corset Viewer can recognize and interpret it.

**A wizard has been added that allows visual assignment of element IDs.**
![panelWizard](https://github.com/user-attachments/assets/c62a96de-449f-444a-80b4-eeefca209629)

#### Example: Panel **C**

| Element | ID |
|------|----|
| Waist line | `C_WAIST` |
| Seam to panel **B** (upper part) | `CB_UP` |
| Seam to panel **B** (lower part) | `CB_DOWN` |
| Seam to panel **D** (upper part) | `CD_UP` |
| Seam to panel **D** (lower part) | `CD_DOWN` |
| Top edge curve | `C_TOP` |
| Bottom edge curve | `C_BOTTOM` |

> The prefix **always matches the panel letter**.

---

### Special Seam Naming Rules

Some seams use special prefixes to indicate their structural role:

| Seam Type | Prefix |
|---------|--------|
| Front busk / zipper seam | `AA_` |
| Back lacing seam | `FF_` |

#### Examples

- Front seam upper: `AA_UP`
- Front seam lower: `AA_DOWN`
- Back lacing seam upper: `FF_UP`
- Back lacing seam lower: `FF_DOWN`

---

### Important Notes

- **Do not merge seams into a single path.**
  Each seam must be split into:
  - upper part (`_UP`)
  - lower part (`_DOWN`)
- **Waist line must be a separate path** (`*_WAIST`)
- Top and bottom edges must be separate paths (`*_TOP`, `*_BOTTOM`)
- IDs are **case-sensitive**
- Only elements with correct IDs are processed by Corset Viewer

---

### Result

After this step:

- The panel is structurally valid
- Corset Viewer can:
  - detect seam relationships
  - align panels by waist line
  - visualize the corset layout
- The panel is ready to be imported into a **combined corset SVG**


---

## 4.10 Assembly into a Combined SVG

Once all panels are prepared, grouped, and correctly labeled (see 4.9), the next step is to assemble them into a single combined SVG document.

### Creating the combined document
1. Create a new empty SVG document in Inkscape.
2. Copy each **panel group** (A–F) from its individual SVG file and paste it into the new document.
3. Keep each panel as a separate group — do not ungroup or merge paths at this stage.

At this point, the document represents the full corset layout and can be used both for visual inspection and for tools such as **corset-viewer**.

---

### Aligning panels using the waist line
All panels must be aligned using their **waist line** as the primary reference:

- Align panels horizontally so that all waist lines lie on the same straight line.
- Do **not** attempt to align top or bottom edges globally.
- The waist line is the only guaranteed geometric invariant.

This step ensures that angular relationships between panels remain correct.

---

### Fine adjustment using secondary reference marks
If the exact waist tape position was ambiguous on some panels, fine alignment can be refined using the **secondary reference tape marks** (adhesive tape used before disassembly):

- Place neighboring panels next to each other (e.g. B–C, C–D).
- Visually compare the position of:
  - waist line
  - secondary tape marks
- Apply very small vertical adjustments if needed.

Minor deviations (±1 mm) are acceptable and expected due to:
- pen offset during tracing
- scanning inaccuracies
- material deformation in worn corsets

The goal is **consistency across panels**, not mathematical perfection.

---

### Preserving seam geometry (important)
While adjusting panel positions, always follow the rules defined in **4.7**:

- Do not change seam lengths unintentionally.
- When moving nodes, select all related nodes across:
  - seam halves
  - adjacent curves
- Avoid modifying one side of a seam independently from the other.

Any adjustment that breaks seam-length equality must be corrected immediately.

---

### Result
After this step, the combined SVG should:
- show a smooth, continuous waist line across all panels
- allow visual evaluation of top and bottom edge continuity
- represent the true geometric structure of the corset

This combined document becomes the basis for:
- silhouette evaluation
- top/bottom edge redesign
- mock-up preparation
- further iterations (V2, V3, etc.)

---

## 5. Redesigning Top and Bottom Edges

With all panels assembled into a single combined SVG and the waist line validated (see 4.10), the top and bottom edges can now be redesigned.

At this stage, the waist line is considered **fixed** and must not be modified. All further changes apply only to the top and bottom geometry.

---

### Using Inkscape together with Corset Viewer

For this step, it is recommended to work with **both tools simultaneously**:

- Open the combined SVG in **Inkscape**
- Open the same SVG file in **corset-viewer**
- Switch corset-viewer to its **pseudo-3D visualization mode**

The workflow is iterative:

1. Modify the top or bottom curve in Inkscape.
2. Save the SVG file.
3. The change is immediately reflected in the pseudo-3D view.

This tight feedback loop allows fast visual evaluation of how 2D curve changes affect the perceived 3D silhouette.
![top-bottom-edges](https://github.com/user-attachments/assets/a887179f-771b-454a-88cc-bc0164eba9c4)


---

### Purpose and limitations of the pseudo-3D view

The pseudo-3D visualization is intended as a **visual aid**, not a physical simulation.

It helps to:
- understand how panel angles interact
- evaluate the overall silhouette
- detect abrupt transitions or unwanted “breaks” between panels
- compare different curve styles (hourglass vs. conical, smooth vs. aggressive)

However, it is important to keep in mind:
- fabric stiffness
- bone behavior
- lining thickness
- binding and seam construction

are **not** fully represented.

Small deviations between the pseudo-3D preview and the final sewn corset are expected and normal.

---

### Practical approach

- Adjust curves gradually and symmetrically where possible.
- Focus on **continuity across panels**, not on individual panel perfection.
- Avoid sharp inflection points unless they are intentional design features.
- Recheck seam-length consistency after every meaningful adjustment.

The goal is a visually coherent silhouette that can later be validated and refined through a mock-up.

---

### Result

After completing this step, the combined SVG represents:
- a finalized geometric pattern
- ready for mock-up cutting
- and further physical iteration

At this point, the pattern is no longer a reconstruction, but a **new, controlled design derived from the original corset**.

---

## 6. Preparing the Paper Pattern

Once the combined SVG and top/bottom edges are finalized, the next step is to prepare a printable paper pattern.

The goal of this step is to produce **rigid, dimensionally stable templates** that can be traced accurately onto fabric and reused multiple times.

---

### Creating print layouts in Inkscape

1. Create a new SVG document in Inkscape.
2. Set the document size to **A4**.
3. Copy individual panel groups from the combined SVG into this document.
4. Arrange panels so that they fit within the printable area.

In most cases, **two panels can fit on one A4 page**.  
Longer panels (e.g. panel A) may need to be **rotated** to fit.

> Note: Inkscape does not display printer margins. Always leave a safety offset from the page edges.

---

### Handling panels that do not fit on A4

Some panels (commonly panel F, sometimes others) may not fit on A4 even when rotated.

In this case:
- Switch the document size to **A3**
- Place the panel at full scale
- Print on A3 paper

After printing:
- Trim the A3 print down to **A4 width**
- Laminate it using **two A4 laminating pouches**

When laminating:
- Insert the second pouch **slightly underneath** the first one
- Ensure overlap before feeding into the laminator
- Feed carefully to avoid separation or jamming

This method produces a rigid A4-sized template from an A3 print.

---

### Exporting and printing

- Export the SVG as **PDF** at **600 DPI**
- When printing the PDF:
  - Disable any scaling options
  - Select **“Print at original size” / “Actual size”**
  - Do not use “Fit to page”

Before printing the full set:
- Perform a **test print**
- Measure a known reference (e.g. calibration square or known panel dimension)
- Verify that dimensions are correct
<img width="593" height="822" alt="image" src="https://github.com/user-attachments/assets/24a6c823-86c9-4007-b834-513cade4cf77" />


---

### Why A4 is preferred

- Easy to laminate
- Easy to store and reuse
- Rigid laminated templates significantly improve:
  - tracing accuracy
  - cutting precision
  - consistency between builds

For complex or iterative projects, laminated paper patterns are strongly recommended.

---

### Result

At the end of this step, you should have:
- full-size, accurate paper templates
- ready for tracing onto fabric
- suitable for mock-up and final builds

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
<img width="1080" height="720" alt="image" src="https://github.com/user-attachments/assets/1b38c67f-89af-4a7b-a704-da9eaef084d7" />
<img width="1080" height="720" alt="image" src="https://github.com/user-attachments/assets/6d9c579d-0c18-42e3-b068-32acd00fbe3b" />
<img width="1080" height="720" alt="image" src="https://github.com/user-attachments/assets/7f49b770-bd6f-453e-bd8e-bfdf512c0860" />
<img width="1080" height="720" alt="image" src="https://github.com/user-attachments/assets/419ba564-46f5-483c-9cd2-fc12cdd827bc" />

