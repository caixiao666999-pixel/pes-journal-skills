---
name: pes-figure-standard
description: Enforce IEEE two-column figure standards for PES papers: B&W readability, vector graphics, sizing rules, caption conventions. Use when creating or reviewing figures. Triggers on: figure format, IEEE figure, B&W readable, figure size.
---

# PES Figure Standard Skill

## Why This Skill Exists

IEEE prints in black and white. A figure that relies on color to distinguish data series is a figure that fails in print, earning a "figures are not readable" reviewer comment. This skill enforces the B&W-first design philosophy, correct sizing for two-column layout, and IEEE caption conventions so your figures survive the print test on first submission.

## When to Trigger

- Creating new figures for a PES paper
- Reviewing existing figures against IEEE standards
- Converting conference figures to journal format
- Preparing figures for revision or camera-ready submission
- Any figure that contains plots, charts, diagrams, or heat maps

## Figure Dimensions

IEEE two-column layout dictates strict sizing:

| Type | Width | Height (max) | Use When |
|------|-------|--------------|----------|
| Single-column | 3.5" (88.9 mm) | 9.5" (241 mm) | Simple plots, single charts |
| Double-column | 7.16" (181.9 mm) | 9.5" (241 mm) | Multi-panel figures, wide data |
| Text width | 6.5" (165.1 mm) | — | Reference only |

### Sizing Rules
- Figures must fit exactly one of the two widths above — no intermediate widths
- Leave no white space margins within the figure bounding box
- For subplots: arrange in a grid that fills the full width
- Aspect ratio: aim for 16:9 or 4:3 within the column width

## Black and White Readability

**Core Principle**: Every figure must be fully interpretable in grayscale print.

### Line Styles (Required)
When plotting multiple data series, use **both** line styles and markers:

| Series | Line Style | Marker | Example Use |
|--------|-----------|--------|-------------|
| 1 | Solid | Circle (o) | Proposed method |
| 2 | Dashed | Square (s) | Baseline 1 |
| 3 | Dotted | Triangle (^) | Baseline 2 |
| 4 | Dash-dot | Diamond (d) | Baseline 3 |
| 5 | Solid, thin | Cross (+) | Reference / bound |

### Line Style Rules
- Always combine line style + marker — neither alone is sufficient
- Markers: place every N-th data point (not every point, which creates clutter)
- Minimum line width: 1.5pt for primary series, 1.0pt for secondary
- Use filled markers for primary data, hollow for baselines
- Maximum 5-6 data series per plot — more than this is unreadable

### Color (Acceptable but Not Sufficient)
Color is free in online publication but must not be the only differentiator:
- You MAY use color, but every series must also have distinct line style + marker
- Preferred color palette (colorblind-friendly): blue, orange, green, red, purple
- Avoid red/green combinations — problematic for colorblind readers
- Test: print the figure in grayscale. Can you still tell all series apart?

## Vector Format Requirements

| Format | Use For | Notes |
|--------|---------|-------|
| PDF | LaTeX submissions | Preferred for matplotlib/gnuplot output |
| EPS | LaTeX (alternative) | Legacy format, still accepted |
| SVG | Not accepted by IEEE | Convert to PDF first |
| PNG | Raster, avoid | Only for photographs or screenshots |
| TIFF | Raster, photographs | 300 dpi minimum if raster is unavoidable |

### Rules
- All plots, charts, and diagrams: vector format (PDF or EPS)
- Photographs only: raster at minimum 300 dpi at print size
- Never upscale raster images
- Do not embed raster screenshots of plots — re-export as vector
- Check file size: vector figures under 1 MB; raster under 5 MB

### Matplotlib Export Settings
```python
import matplotlib.pyplot as plt

fig.savefig('figure1.pdf', format='pdf', bbox_inches='tight',
            dpi=300, pad_inches=0.02)
```

### MATLAB Export Settings
```matlab
set(gcf, 'PaperPositionMode', 'auto');
print('-dpdf', '-r300', 'figure1.pdf');
```

## Font Standards

| Element | Minimum Size (at print) | Recommended Authoring Size |
|---------|------------------------|---------------------------|
| Axis labels | 8 pt | 16 pt (at 2x) |
| Tick labels | 7 pt | 14 pt (at 2x) |
| Legend text | 7 pt | 14 pt (at 2x) |
| Annotations | 8 pt | 16 pt (at 2x) |
| Figure title | Remove — use caption instead | N/A |

### Font Rules
- Use sans-serif fonts only: Helvetica, Arial, or Computer Modern Sans
- Do NOT use the figure title (the text above the plot) — the caption serves this purpose
- All text must be readable at print size without magnification
- Test: print the figure at actual column width (3.5" or 7.16"). Can you read the axis labels?

## Caption Conventions

### Position: BELOW the figure
This is IEEE standard. Captions above the figure are incorrect.

### Format
```
Fig. X. [Descriptive caption ending with a period.]
```

### Caption Quality Tiers

**Good** (specific, descriptive):
```
Fig. 3. Voltage magnitude across 118 buses under three loading
scenarios: base case (solid, circles), 110% loading (dashed,
squares), and 120% loading (dotted, triangles).
```

**Acceptable** (less detailed but functional):
```
Fig. 3. Voltage profile of the IEEE 118-bus system under
different loading conditions.
```

**Bad** (too vague):
```
Fig. 3. Voltage results.
```

### Caption Rules
- Start with "Fig. X." (capital F, period after number)
- Caption is a complete descriptive sentence ending with a period
- Include what is plotted, which system, which scenario
- For multi-panel: describe each panel (a), (b), (c) within the caption
- Do not repeat the figure title in the caption
- Captions should be self-contained — reader understands the figure from caption alone

## Figure Types for PES Papers

### Recommended

| Figure Type | Use For | Notes |
|-------------|---------|-------|
| Line plot with markers | Convergence, voltage profile, time series | Standard workhorse |
| Bar chart (grouped) | Method comparison across test systems | Max 4-5 groups |
| Heat map | Spatial results, bus-level violations | Include colorbar with units |
| Box plot | Statistical distribution of results | Good for stochastic papers |
| Contour plot | Feasible region visualization | For OPF feasibility |
| Network diagram | System topology, result overlay | Keep simple, label key buses |

### Not Recommended for PES

| Figure Type | Why Not |
|-------------|---------|
| 3D bar chart | Impossible to read values accurately |
| Pie chart | Inappropriate for engineering data |
| Radar chart | Difficult to compare quantitatively |
| Stacked area | Hard to distinguish in B&W |

## Convergence Plot Standard

Convergence plots are common in PES optimization papers. Follow these rules:

- **X-axis**: Iteration count (not time)
- **Y-axis**: Objective value or optimality gap
- **Include**: Horizontal line for reference solution (if known)
- **Show**: All methods on the same plot with distinct styles
- **Annotation**: Mark the iteration where each method converged
- **Do not**: Plot computation time vs. iteration on the same axes

## Heat Map Standard

Heat maps are acceptable for spatial results (voltage violations, line loadings across the network):

- Include a colorbar with labeled units
- Choose a perceptually uniform colormap: viridis, plasma, or cividis (NOT jet/rainbow)
- Test in grayscale: the colormap must still convey ordering
- Label bus numbers or zones on both axes
- Include the numerical value in cells if the grid is coarse enough (fewer than 30x30)

## Multi-Panel Figures

When combining multiple subplots into one figure:

- Use (a), (b), (c) labels in the top-left corner of each panel
- Arrange panels to fill the full column width
- Share axes where panels show the same quantity at different conditions
- Single caption below the entire figure, describing all panels
- Preferred layouts: 2x2 grid (double-column) or 3x1 stack (single-column)

## Common Mistakes Checklist

- [ ] Figure readable in black and white
- [ ] Multiple data series use distinct line styles AND markers
- [ ] Figure width is exactly 3.5" or 7.16"
- [ ] Font size at print >= 8pt
- [ ] Caption is below the figure, starts with "Fig. X."
- [ ] Caption is descriptive, not just "Results"
- [ ] Vector format (PDF or EPS)
- [ ] No figure title above the plot
- [ ] Color is not the only differentiator
- [ ] Axis labels include units
- [ ] Legend is inside the plot area (not overlapping data)
- [ ] No raster screenshots of vector content

## Output Format

```
【Figure Standard Report】

【Sizing】
- Width: [3.5" / 7.16" / non-standard: FIX]
- Height: [within 9.5" limit / exceeds: FIX]
- Aspect ratio: [value]

【B&W Readability】
- Distinguishable in grayscale: [yes/no]
- Line styles used: [list]
- Markers used: [list]
- Color-only differentiation: [yes — FIX / no]

【Format】
- File type: [PDF/EPS/PNG — flag if raster]
- Vector: [yes/no]
- Resolution (if raster): [dpi]

【Typography】
- Axis label size: [pt at print — flag if < 8pt]
- Tick label size: [pt at print — flag if < 7pt]
- Font family: [sans-serif / other — flag if serif]
- Figure title present: [yes — REMOVE / no]

【Caption】
- Position: [below — correct / above — FIX]
- Starts with "Fig. X.": [yes/no]
- Descriptive quality: [good/acceptable/poor]
- Self-contained: [yes/no]

【Specific Issues】
[list numbered issues to fix]

【Next】Apply fixes and re-check with pes-figure-standard.
```

## Anti-patterns

- **Do not** rely on color alone to distinguish data series — IEEE prints in black and white
- **Do not** use raster screenshots of plots — re-export as vector PDF
- **Do not** place the caption above the figure — IEEE standard is below
- **Do not** use 3D bar charts or pie charts in PES papers — they are unreadable and unprofessional
- **Do not** use font sizes smaller than 8pt at print size — if labels are unreadable, the figure fails its purpose
- **Do not** leave the figure title in the plot — the caption replaces it
- **Do not** use jet/rainbow colormaps for heat maps — use viridis, plasma, or cividis instead
- **Do not** plot convergence with time on the x-axis — use iteration count so results are hardware-independent
- **Do not** submit figures at intermediate widths (e.g., 5") — use exactly 3.5" or 7.16"
- **Do not** embed raster images inside vector figures (e.g., a screenshot pasted into an EPS) — the mixed resolution is visible in print
