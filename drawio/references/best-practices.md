# Draw.io Layout Best Practices & Anti-Patterns

Detailed layout rules, edge routing techniques, and common anti-patterns
with fixes. This supplements the main SKILL.md with deeper reference material.

---

## 1. Edge Routing Rules

### Rule 1: Face Points Only (Corners Forbidden)

Edge endpoints (`exitX/exitY`, `entryX/entryY`) must be on a face: exactly
one coordinate at 0 or 1, the other anywhere in [0,1]. Default to midpoints
(0.5). Corner values (both coordinates at 0 or 1) create a diagonal stub
in orthogonal routing.

Valid connection points:
- `(0, 0.5)` — left center
- `(0.5, 0)` — top center
- `(1, 0.5)` — right center
- `(0.5, 1)` — bottom center
- Distributed: `(0, 0.25)`, `(0, 0.75)`, `(1, 0.25)`, `(1, 0.75)`, etc.

```xml
<!-- GOOD: exits right midpoint -->
exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;

<!-- BAD: exits bottom-right corner — creates diagonal stub -->
exitX=1;exitY=1;exitDx=0;exitDy=0;
```

### Rule 2: Minimum 30px Parallel Edge Clearance

Parallel edge segments on the same axis must be >= 30px apart. When two edges
share a vertical corridor (same x) or horizontal corridor (same y), offset
one edge's waypoints by at least 30px.

### Rule 3: Minimum 30px Last-Segment Length

The final segment entering a target shape must be >= 30px long. When too short,
the arrowhead visually overlaps the perpendicular segment before the bend.

Fix: Add a waypoint that pushes the bend further from the target.

```xml
<!-- GOOD: waypoint at x=250, target entry at x=300. Last segment = 50px -->
<mxCell style="edgeStyle=orthogonalEdgeStyle;..." edge="1" source="src" target="dst" parent="1">
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <mxPoint x="250" y="200"/>
      <mxPoint x="250" y="350"/>
    </Array>
  </mxGeometry>
</mxCell>
```

### Rule 4: No Label Backgrounds on Edges

Edge labels must NOT use `labelBackgroundColor`. Opaque backgrounds hide the
arrow line underneath. Position labels using geometry offsets instead.

For standalone text cells that intentionally cover edge paths (titles, phase
labels), use `fillColor=#FFFFFF` so the background is opaque.

### Rule 5: Explicit Connection Points

Every edge with `source` and `target` attributes (non-waypoint) MUST specify
all four connection point properties (`exitX`, `exitY`, `entryX`, `entryY`)
plus zero-offsets (`exitDx=0;exitDy=0;entryDx=0;entryDy=0;`).

This ensures deterministic rendering across different viewers/renderers.

**Exception — Waypoint edges**: Edges with `<Array as="points">` should NOT
have explicit connection points. The auto-router dynamically selects the
optimal face point aligned with the first/last waypoint.

### Rule 6: Connection Point Distribution

When 2+ edges connect to the same face of a shape, distribute them:
- Use different faces when possible
- When sharing a face, use positions like `0.25`, `0.5`, `0.75` (not all `0.5`)
- Count both entering AND exiting edges on each face

### Rule 7: Route-Around via Alternative Face

When a direct path from A to B crosses through shape C, choose an alternative
entry/exit face that allows an obstacle-free route, even if it requires more
waypoints.

### Rule 8: Waypoints for Route Determinism

In crowded areas, add enough waypoints to make every segment explicit. The
auto-router should only handle the first/last few pixels from exit/entry
points to the nearest waypoint.

### Rule 9: Center Alignment for Straight Connections

When shapes are connected by arrows that should be straight:
- **Vertical arrows** (exitX=0.5, entryX=0.5): shapes must share center-x
  (`shape.x = center_x - width / 2`)
- **Horizontal arrows** (exitY=0.5, entryY=0.5): shapes must share center-y
  (`shape.y = center_y - height / 2`)

---

## 2. Anti-Patterns and Fixes

### Repeated Edge Labels

When 3+ edges from the same source node all carry the same label, the labels
stack on top of each other at the source exit.

**Fix**: Give each edge a unique label naming the specific target or purpose.

```xml
<!-- BAD -->
<mxCell id="33" value="Route" source="hub" target="A" ...>
<mxCell id="34" value="Route" source="hub" target="B" ...>
<mxCell id="35" value="Route" source="hub" target="C" ...>

<!-- GOOD -->
<mxCell id="33" value="Service A" source="hub" target="A" ...>
<mxCell id="34" value="Service B" source="hub" target="B" ...>
<mxCell id="35" value="Service C" source="hub" target="C" ...>
```

### Exit Anchor Fanning

When 3+ edges leave the same node face within 20px, they render as one
thick bar.

**Fix**: Spread `exitX`/`exitY` values at least 0.15 apart. Use waypoints
to route each edge into its own corridor. Offset labels using `mxGeometry`
`x`/`y` attributes to prevent label stacking:

```xml
<!-- Three edges leaving bottom of a hub, fanned across 0.35 / 0.5 / 0.65 -->
<mxCell id="33" style="...;exitX=0.35;exitY=1;..." edge="1" source="hub" target="A" parent="1">
  <mxGeometry relative="1" x="-0.55" y="-16" as="geometry">
    <Array as="points"><mxPoint x="200" y="400"/></Array>
  </mxGeometry>
</mxCell>
<mxCell id="34" style="...;exitX=0.5;exitY=1;..." edge="1" source="hub" target="B" parent="1">
  <mxGeometry relative="1" x="-0.2" y="-4" as="geometry">
    <Array as="points"><mxPoint x="300" y="400"/></Array>
  </mxGeometry>
</mxCell>
<mxCell id="35" style="...;exitX=0.65;exitY=1;..." edge="1" source="hub" target="C" parent="1">
  <mxGeometry relative="1" x="0.2" y="10" as="geometry">
    <Array as="points"><mxPoint x="400" y="400"/></Array>
  </mxGeometry>
</mxCell>
```

### Container Overflow

Elements placed too close to container boundaries overflow visually.

**Fix**: Maintain at least 30px margin between container boundary and child
elements. Account for rounded corners and stroke width.

```
Container: y=20, height=400 -> range is y=20 to y=420
Child top: container.y + 30 minimum (y=50)
Child bottom: container.y + height - 30 maximum (y=390)
```

### Container Tightening

Containers with excess whitespace waste space and push legends/annotations
too far from content.

**Fix**: After placing all content, set container height to:
`max_child_bottom_y - container_y + 30px` (padding).

### Single-Line XML

All `mxCell` elements on one line makes the file impossible to patch, diff,
or manually edit.

**Fix**: Always emit one `mxCell` per line with child elements indented:

```xml
<!-- GOOD -->
<mxCell id="0"/>
<mxCell id="1" parent="0"/>
<mxCell id="2" value="Title" style="..." vertex="1" parent="1">
  <mxGeometry x="30" y="20" width="200" height="40" as="geometry"/>
</mxCell>
```

### Decorative Icon Overlap

Free-floating decorative icons inside containers land on top of service icons.

**Fix**: Anchor decorative icons to a fixed corner of their parent container
(typically top-right).

```xml
<!-- Anchor to top-right of container -->
<mxGeometry x="CONTAINER_X + CONTAINER_WIDTH - ICON_WIDTH - 20" y="..." width="..." height="..." as="geometry"/>
```

---

## 3. Quality Checklist

Run this after creating or editing any diagram:

### Structure
- [ ] XML is well-formed (valid XML)
- [ ] Root cells `id="0"` and `id="1"` are present
- [ ] All IDs are unique
- [ ] All `parent` references point to valid IDs
- [ ] All `source`/`target` on edges point to valid IDs
- [ ] All shapes have `vertex="1"`, all edges have `edge="1"`
- [ ] `as="geometry"` present on all `mxGeometry` elements

### Layout
- [ ] All coordinates on 10px grid
- [ ] No overlapping shapes
- [ ] 30px+ margin from container boundary to child elements
- [ ] Container sizes fit content with appropriate padding
- [ ] Canvas size accommodates all elements with 100px margins

### Edges
- [ ] Connection points explicitly specified on non-waypoint edges
- [ ] No corner connections (both exit/entry coords at 0 or 1)
- [ ] Minimum 30px between parallel edge segments
- [ ] Minimum 30px last-segment length
- [ ] Fan-out edges distributed with >= 0.15 gap in exit positions
- [ ] All sibling edges have unique labels
- [ ] No `labelBackgroundColor` on edge styles

### Text
- [ ] `html=1;` in all styles using HTML labels
- [ ] HTML entities properly encoded in `value` attributes
- [ ] Font size >= 10px for all text
- [ ] Style strings end with trailing `;`
- [ ] Text not truncated or overflowing shape boundaries

### Format
- [ ] One `mxCell` per line (not minified)
- [ ] 2-space indentation for child elements
- [ ] File saved as `.drawio` or `.drawio.xml`

---

## 4. Color Accessibility

- Ensure sufficient contrast between fill color and text
- Do not rely on color alone — use shape, pattern, or labels to distinguish elements
- Test with grayscale to verify readability without color
- Preferred minimum contrast ratio: 4.5:1 for normal text, 3:1 for large text
