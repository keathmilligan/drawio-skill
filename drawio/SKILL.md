---
name: drawio
description: Create draw.io (diagrams.net) XML diagrams for software architecture. Supports block diagrams, sequence/ladder diagrams, message flow diagrams, and flowcharts. Generates well-structured .drawio XML files directly — no MCP server needed.
---

# Draw.io Software Architecture Diagram Skill

Generate professional draw.io XML diagrams directly as `.drawio` or `.drawio.xml` files.
Covers four diagram types commonly used in software architecture documentation:

1. **Block diagrams** — system/component architecture, deployment topology
2. **Sequence diagrams** (ladder diagrams) — time-ordered interactions between participants
3. **Message flow diagrams** — async message routing between services/queues/topics
4. **Flowcharts** — decision logic, process workflows, state machines

## Skill Structure

```
SKILL.md                          — This file (main instructions)
references/best-practices.md     — Layout rules, anti-patterns, edge routing
templates/block-diagram.drawio.xml      — Block diagram starter
templates/sequence-diagram.drawio.xml   — Sequence/ladder diagram starter
templates/message-flow.drawio.xml       — Message flow diagram starter
templates/flowchart.drawio.xml          — Flowchart starter
```

---

## 1. XML Structure Reference

### Minimum Valid Document

Every draw.io file must contain this skeleton. The two root `mxCell` elements
(id `0` and `1`) are mandatory and must not be removed.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mxfile host="app.diagrams.net" agent="AI Agent" version="26.0.0">
  <diagram id="diagram-1" name="Page-1">
    <mxGraphModel dx="1200" dy="800" grid="1" gridSize="10" guides="1"
                  tooltips="1" connect="1" arrows="1" fold="1" page="1"
                  pageScale="1" pageWidth="1400" pageHeight="900"
                  math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <!-- All diagram content goes here with parent="1" -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

### Key `mxGraphModel` Attributes

| Attribute    | Purpose                          | Recommended         |
|------------- |----------------------------------|---------------------|
| `dx`, `dy`   | Viewport dimensions              | Match page size     |
| `grid`       | Show grid (1=on)                 | `1`                 |
| `gridSize`   | Grid spacing in px               | `10`                |
| `pageWidth`  | Canvas width                     | `1400` (adjust)     |
| `pageHeight` | Canvas height                    | `900` (adjust)      |
| `page`       | Show page boundary               | `1` (or `0` for transparent) |
| `shadow`     | Global shadow                    | `0`                 |

### Vertex (Shape) Cell

```xml
<mxCell id="unique-id" value="Label Text"
        style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dbeafe;strokeColor=#1971c2;strokeWidth=2;"
        vertex="1" parent="1">
  <mxGeometry x="100" y="200" width="200" height="80" as="geometry"/>
</mxCell>
```

Required attributes: `id`, `vertex="1"`, `parent` (usually `"1"`).
Geometry: `x`, `y` = top-left position; `width`, `height` = dimensions.

### Edge (Arrow) Cell

```xml
<mxCell id="edge-1"
        style="edgeStyle=orthogonalEdgeStyle;rounded=0;strokeColor=#333333;strokeWidth=2;endArrow=block;endFill=1;html=1;"
        edge="1" parent="1" source="box-a" target="box-b">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

Required attributes: `id`, `edge="1"`, `parent`, `source`, `target`.
Use `<Array as="points">` with `<mxPoint>` children to add waypoints.

### Container (Group) Cell

```xml
<mxCell id="group-1" value="Group Title"
        style="rounded=1;whiteSpace=wrap;html=1;container=1;collapsible=0;
               fillColor=#f0fdf4;strokeColor=#86efac;strokeWidth=2;
               verticalAlign=top;fontSize=13;fontStyle=1;spacingTop=8;"
        vertex="1" parent="1">
  <mxGeometry x="80" y="100" width="400" height="300" as="geometry"/>
</mxCell>
<!-- Children reference the container as parent -->
<mxCell id="child-1" value="Child" style="..." vertex="1" parent="group-1">
  <mxGeometry x="20" y="40" width="120" height="60" as="geometry"/>
</mxCell>
```

Children use **relative coordinates** within the container.

### Style String Format

Semicolon-delimited key=value pairs. Always end with a trailing `;`.

```
rounded=1;whiteSpace=wrap;html=1;fillColor=#dbeafe;strokeColor=#1971c2;strokeWidth=2;
```

Common properties:

| Property         | Values / Notes                                    |
|------------------|---------------------------------------------------|
| `rounded`        | `0` or `1` (rounded corners)                      |
| `whiteSpace`     | `wrap` (wrap text)                                |
| `html`           | `1` (enable HTML in labels) — always include      |
| `fillColor`      | Hex color (`#dbeafe`)                             |
| `strokeColor`    | Hex color (`#1971c2`) or `none`                   |
| `strokeWidth`    | Pixels (`1`, `2`, `3`)                            |
| `fontColor`      | Hex color                                         |
| `fontSize`       | Pixels (`11`, `12`, `14`)                         |
| `fontStyle`      | Bitmask: 0=regular, 1=bold, 2=italic, 3=both     |
| `align`          | `left`, `center`, `right`                         |
| `verticalAlign`  | `top`, `middle`, `bottom`                         |
| `spacingTop`     | Internal top padding in px                        |
| `spacingLeft`    | Internal left padding in px                       |
| `dashed`         | `0` (solid) or `1` (dashed)                       |
| `dashPattern`    | E.g. `8 4` (8px dash, 4px gap)                   |
| `shadow`         | `0` or `1`                                        |
| `shape`          | Shape type (see Shapes section)                   |
| `container`      | `1` for group containers                          |
| `collapsible`    | `0` to prevent collapsing                         |

### HTML Labels

When `html=1` is in the style, the `value` attribute supports HTML.
All HTML tags must be XML-entity-encoded in the attribute:

```xml
value="&lt;b&gt;Service Name&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size:10px;color:#666&quot;&gt;Description&lt;/font&gt;"
```

Entity encoding reference:

| Character | Entity    |
|-----------|-----------|
| `<`       | `&lt;`    |
| `>`       | `&gt;`    |
| `&`       | `&amp;`   |
| `"`       | `&quot;`  |
| `'`       | `&apos;`  |

For literal `<`/`>` inside rendered text (e.g., generics), double-encode:
`&amp;lt;` renders as `<` in the final output.

### Shape Types

```
Rectangle:          rounded=1;whiteSpace=wrap;html=1;
Ellipse/Circle:     ellipse;whiteSpace=wrap;html=1;
Diamond/Decision:   rhombus;whiteSpace=wrap;html=1;
Cylinder:           shape=cylinder3;whiteSpace=wrap;html=1;size=10;
Hexagon:            shape=hexagon;whiteSpace=wrap;html=1;size=0.15;
Parallelogram:      shape=parallelogram;whiteSpace=wrap;html=1;size=0.15;
Text only:          text;html=1;strokeColor=none;fillColor=none;
Cloud:              ellipse;shape=cloud;whiteSpace=wrap;html=1;
Document:           shape=document;whiteSpace=wrap;html=1;size=0.15;
```

### Edge Styles

```
Orthogonal:         edgeStyle=orthogonalEdgeStyle;
Curved:             curved=1;
Straight:           edgeStyle=none;
Elbow:              edgeStyle=elbowEdgeStyle;
```

### Arrow Types

| Style Property | Values                                      |
|----------------|---------------------------------------------|
| `endArrow`     | `block`, `classic`, `blockThin`, `open`, `diamond`, `oval`, `none` |
| `startArrow`   | Same as endArrow                            |
| `endFill`      | `0` (open) or `1` (filled)                  |
| `startFill`    | `0` (open) or `1` (filled)                  |

### Edge Connection Points

Edges connect to shapes via `exitX/exitY` (source) and `entryX/entryY` (target),
ranging from 0 to 1 where (0,0) = top-left, (1,1) = bottom-right:

```
(0, 0)-----(0.5, 0)-----(1, 0)
  |                        |
(0, 0.5)               (1, 0.5)
  |                        |
(0, 1)-----(0.5, 1)-----(1, 1)
```

Always specify connection points explicitly for deterministic rendering:
```xml
style="...;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;"
```

### Multi-Page Diagrams

Add multiple `<diagram>` elements inside `<mxfile>`:

```xml
<mxfile>
  <diagram id="page-1" name="Overview">
    <mxGraphModel ...>...</mxGraphModel>
  </diagram>
  <diagram id="page-2" name="Detail">
    <mxGraphModel ...>...</mxGraphModel>
  </diagram>
</mxfile>
```

---

## 2. Diagram Type: Block Diagram

Use for: system architecture, component topology, deployment diagrams, service maps.

### Layout Rules

- **Flow direction**: Left-to-right (primary) or top-to-bottom
- **Spacing**: 50-70px between shapes horizontally, 40-60px vertically
- **Containers**: Use `container=1` to group related components (e.g., VPC, cluster, region)
- **Container padding**: 20-30px inside containers, 30px+ for title clearance
- **Grid**: Snap all coordinates to 10px grid

### Recommended Style Palette

| Component Type     | Fill        | Stroke      | Usage                          |
|--------------------|-------------|-------------|--------------------------------|
| Compute / Service  | `#dbeafe`   | `#1971c2`   | Application services, servers  |
| Storage / Database | `#e0e7ff`   | `#4f46e5`   | Databases, caches, storage     |
| Network / Gateway  | `#fef3c7`   | `#d97706`   | Load balancers, API gateways   |
| Messaging / Queue  | `#fce7f3`   | `#db2777`   | Message queues, event buses    |
| External / Client  | `#d1fae5`   | `#059669`   | External systems, users        |
| Container / Group  | `#f0fdf4`   | `#86efac`   | Grouping boundaries            |

### Construction Steps

1. Identify all components and their connections
2. Determine groupings (which components share a boundary)
3. Calculate layout positions on a 10px grid
4. Place containers first (back layer in XML)
5. Place component shapes inside containers
6. Add edges last (connect using `source`/`target` IDs)
7. Add title and legend

### Template

See `templates/block-diagram.drawio.xml` for a complete working example.

---

## 3. Diagram Type: Sequence Diagram (Ladder Diagram)

Use for: API call flows, protocol interactions, time-ordered message exchanges.

### Structure

- **Participants**: Rectangles across the top (left-to-right)
- **Lifelines**: Vertical dashed lines below each participant
- **Messages**: Horizontal arrows between lifelines, ordered top-to-bottom
- **Activation boxes**: Narrow rectangles on lifelines showing active processing
- **Notes/annotations**: Text boxes alongside the sequence

### Layout Rules

- **Participant spacing**: 200-250px horizontal between participant centers
- **Message spacing**: 40-50px vertical between messages
- **Lifeline**: Dashed vertical line (`dashed=1;dashPattern=8 4;`)
- **Sync message**: Solid arrow with filled head (`endArrow=block;endFill=1;`)
- **Async message**: Solid arrow with open head (`endArrow=open;endFill=0;`)
- **Return message**: Dashed arrow (`dashed=1;endArrow=open;endFill=0;`)
- **Self-call**: Arrow looping back to same lifeline, offset right

### Participant Style

```xml
<mxCell id="participant-a" value="&lt;b&gt;Service A&lt;/b&gt;"
        style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dbeafe;strokeColor=#1971c2;
               strokeWidth=2;fontSize=12;fontStyle=1;"
        vertex="1" parent="1">
  <mxGeometry x="100" y="40" width="150" height="50" as="geometry"/>
</mxCell>
```

### Lifeline Style

```xml
<mxCell id="lifeline-a"
        style="html=1;points=[];perimeter=orthogonalPerimeter;strokeColor=#999999;
               strokeWidth=1;dashed=1;dashPattern=8 4;"
        edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="175" y="90" as="sourcePoint"/>
    <mxPoint x="175" y="600" as="targetPoint"/>
  </mxGeometry>
</mxCell>
```

### Message Arrow Style

```xml
<!-- Synchronous request -->
<mxCell id="msg-1" value="POST /api/data"
        style="html=1;verticalAlign=bottom;endArrow=block;endFill=1;
               strokeColor=#333333;strokeWidth=1.5;fontSize=11;
               exitX=1;exitY=0.5;exitDx=0;exitDy=0;
               entryX=0;entryY=0.5;entryDx=0;entryDy=0;"
        edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="175" y="140" as="sourcePoint"/>
    <mxPoint x="425" y="140" as="targetPoint"/>
  </mxGeometry>
</mxCell>

<!-- Asynchronous response (dashed, open arrow) -->
<mxCell id="msg-2" value="200 OK"
        style="html=1;verticalAlign=bottom;endArrow=open;endFill=0;
               dashed=1;strokeColor=#333333;strokeWidth=1.5;fontSize=11;"
        edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="425" y="200" as="sourcePoint"/>
    <mxPoint x="175" y="200" as="targetPoint"/>
  </mxGeometry>
</mxCell>
```

### Activation Box

```xml
<mxCell id="activation-a-1"
        style="rounded=0;whiteSpace=wrap;html=1;fillColor=#dbeafe;strokeColor=#1971c2;strokeWidth=1;"
        vertex="1" parent="1">
  <mxGeometry x="168" y="130" width="14" height="80" as="geometry"/>
</mxCell>
```

### Construction Steps

1. Identify participants (services, actors, components)
2. List messages in chronological order
3. Place participants across the top, evenly spaced
4. Draw lifelines (dashed vertical lines) below each
5. Add messages as horizontal arrows, top-to-bottom
6. Add activation boxes where processing occurs
7. Add notes/annotations as needed

### Template

See `templates/sequence-diagram.drawio.xml` for a complete working example.

---

## 4. Diagram Type: Message Flow Diagram

Use for: event-driven architectures, pub/sub systems, async message routing,
integration patterns (EIP).

### Structure

- **Producers**: Source services/components (left side)
- **Channels**: Queues, topics, exchanges (center)
- **Consumers**: Destination services (right side)
- **Messages**: Labeled arrows showing message types/events

### Layout Rules

- **Flow direction**: Left-to-right (producers -> channels -> consumers)
- **Channel shapes**: Cylinder for queues, parallelogram for topics/streams
- **Message labels**: On arrows, showing event/message type names
- **Fan-out**: One topic -> multiple consumers (spread vertically)
- **Fan-in**: Multiple producers -> one queue (converge)
- **Dead letter queues**: Below the main flow, connected with dashed arrows

### Recommended Shapes

| Component        | Shape                   | Fill        | Stroke      |
|------------------|-------------------------|-------------|-------------|
| Producer service | Rounded rectangle       | `#dbeafe`   | `#1971c2`   |
| Consumer service | Rounded rectangle       | `#d1fae5`   | `#059669`   |
| Queue            | Cylinder                | `#fef3c7`   | `#d97706`   |
| Topic / Stream   | Parallelogram           | `#fce7f3`   | `#db2777`   |
| Exchange / Router| Diamond                 | `#e0e7ff`   | `#4f46e5`   |
| Dead letter queue| Cylinder (dashed border)| `#fee2e2`   | `#ef4444`   |

### Queue Shape

```xml
<mxCell id="queue-orders" value="&lt;b&gt;orders-queue&lt;/b&gt;"
        style="shape=cylinder3;whiteSpace=wrap;html=1;size=10;
               fillColor=#fef3c7;strokeColor=#d97706;strokeWidth=2;fontSize=11;"
        vertex="1" parent="1">
  <mxGeometry x="400" y="200" width="120" height="70" as="geometry"/>
</mxCell>
```

### Topic Shape

```xml
<mxCell id="topic-events" value="&lt;b&gt;user-events&lt;/b&gt;"
        style="shape=parallelogram;whiteSpace=wrap;html=1;size=0.15;
               fillColor=#fce7f3;strokeColor=#db2777;strokeWidth=2;fontSize=11;"
        vertex="1" parent="1">
  <mxGeometry x="400" y="200" width="150" height="60" as="geometry"/>
</mxCell>
```

### Message Arrow

```xml
<mxCell id="msg-publish" value="OrderCreated"
        style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;
               strokeColor=#333333;strokeWidth=1.5;
               endArrow=block;endFill=1;fontSize=10;fontStyle=2;"
        edge="1" parent="1" source="svc-orders" target="topic-events">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

### Construction Steps

1. Identify producers, channels (queues/topics), and consumers
2. Map which messages/events flow between them
3. Place producers on the left, channels center, consumers right
4. Draw publish arrows (solid) from producers to channels
5. Draw subscribe arrows (solid or dashed) from channels to consumers
6. Add dead letter queues below with dashed connections
7. Label all arrows with message/event type names

### Template

See `templates/message-flow.drawio.xml` for a complete working example.

---

## 5. Diagram Type: Flowchart

Use for: decision logic, process workflows, algorithms, state machines,
CI/CD pipelines, approval workflows.

### Standard Shapes

| Element        | Shape                | Style                                |
|----------------|----------------------|--------------------------------------|
| Start/End      | Rounded rect (pill)  | `rounded=1;arcSize=50;`             |
| Process        | Rectangle            | `rounded=1;`                         |
| Decision       | Diamond              | `rhombus;`                           |
| Input/Output   | Parallelogram        | `shape=parallelogram;size=0.15;`    |
| Subprocess     | Rectangle + bars     | `rounded=1;` with double side lines |
| Document       | Document shape       | `shape=document;size=0.15;`         |
| Database       | Cylinder             | `shape=cylinder3;size=10;`          |

### Layout Rules

- **Flow direction**: Top-to-bottom (primary), left-to-right for wide flows
- **Decision branches**: "Yes" continues downward, "No" branches right (or left)
- **Spacing**: 60px vertical between steps, 80px horizontal for branches
- **Decision labels**: Place "Yes"/"No" labels on the outgoing edges
- **Merge points**: Use a process box or direct arrow convergence
- **Loop-back arrows**: Route to the left of the main flow to avoid crossings

### Decision Diamond

```xml
<mxCell id="decision-1" value="&lt;b&gt;Valid?&lt;/b&gt;"
        style="rhombus;whiteSpace=wrap;html=1;
               fillColor=#fef3c7;strokeColor=#d97706;strokeWidth=2;fontSize=12;"
        vertex="1" parent="1">
  <mxGeometry x="250" y="200" width="120" height="80" as="geometry"/>
</mxCell>
```

### Start/End Terminal

```xml
<mxCell id="start" value="Start"
        style="rounded=1;whiteSpace=wrap;html=1;arcSize=50;
               fillColor=#d1fae5;strokeColor=#059669;strokeWidth=2;fontSize=12;fontStyle=1;"
        vertex="1" parent="1">
  <mxGeometry x="260" y="40" width="100" height="40" as="geometry"/>
</mxCell>
```

### Decision Branch Arrows

```xml
<!-- Yes branch (downward) -->
<mxCell id="edge-yes" value="Yes"
        style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;
               strokeColor=#059669;strokeWidth=2;endArrow=block;endFill=1;
               fontSize=11;fontStyle=1;fontColor=#059669;
               exitX=0.5;exitY=1;exitDx=0;exitDy=0;
               entryX=0.5;entryY=0;entryDx=0;entryDy=0;"
        edge="1" parent="1" source="decision-1" target="process-next">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>

<!-- No branch (rightward) -->
<mxCell id="edge-no" value="No"
        style="edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;
               strokeColor=#ef4444;strokeWidth=2;endArrow=block;endFill=1;
               fontSize=11;fontStyle=1;fontColor=#ef4444;
               exitX=1;exitY=0.5;exitDx=0;exitDy=0;
               entryX=0;entryY=0.5;entryDx=0;entryDy=0;"
        edge="1" parent="1" source="decision-1" target="process-error">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

### Construction Steps

1. Identify all steps, decisions, and outcomes
2. Determine the main (happy) path — this flows straight down/right
3. Place Start terminal at top
4. Add process boxes and decisions along the main path
5. Branch decision "No" paths to the side
6. Add loop-back arrows where needed (route around the main flow)
7. Place End terminal(s) at bottom
8. Label all decision branches

### Template

See `templates/flowchart.drawio.xml` for a complete working example.

---

## 6. Color Palette (Software Architecture)

A consistent palette for software architecture diagrams. Follow the
**60-30-10 rule**: 60% neutral backgrounds, 30% semantic fills, 10% accents.

### Primary Palette

| Role                | Fill        | Stroke      | Text        |
|---------------------|-------------|-------------|-------------|
| Compute / Services  | `#dbeafe`   | `#1971c2`   | `#1e3a5f`   |
| Storage / Data      | `#e0e7ff`   | `#4f46e5`   | `#312e81`   |
| Network / Gateway   | `#fef3c7`   | `#d97706`   | `#78350f`   |
| Messaging / Events  | `#fce7f3`   | `#db2777`   | `#831843`   |
| External / Client   | `#d1fae5`   | `#059669`   | `#064e3b`   |
| Error / DLQ         | `#fee2e2`   | `#ef4444`   | `#7f1d1d`   |
| Neutral / Pipeline  | `#f3f4f6`   | `#9ca3af`   | `#374151`   |

### Container Palette

| Group Type          | Fill        | Stroke      |
|---------------------|-------------|-------------|
| Region / VPC        | `#f0fdf4`   | `#86efac`   |
| Cluster / Subnet    | `#eff6ff`   | `#93c5fd`   |
| Zone / Namespace    | `#fefce8`   | `#fde047`   |

### Edge Colors

| Edge Type            | Color       | Style                    |
|----------------------|-------------|--------------------------|
| Data flow            | `#333333`   | Solid, `strokeWidth=2`   |
| Control / Management | `#6b7280`   | Dashed                   |
| Error / DLQ path     | `#ef4444`   | Dashed                   |
| Async / Event        | `#7c3aed`   | Solid, `strokeWidth=1.5` |

---

## 7. General Layout & Quality Rules

These rules apply to ALL diagram types.

### Grid and Spacing

- Snap all coordinates to a **10px grid** (x, y, width, height all multiples of 10)
- Minimum 40px between shapes
- 20-30px padding inside containers
- At least 30px margin from container boundary to child elements

### Z-Order (XML Document Order)

Draw.io renders elements in XML document order — later elements are on top.
Recommended layering:

1. **Containers / backgrounds** (first in XML = back layer)
2. **Shapes / vertices** (middle)
3. **Edges / arrows** (can be before or after shapes depending on diagram type)
4. **Labels / annotations** (last = front layer)

For flowcharts and block diagrams, place edges **before** shapes so shapes
sit on top. For sequence diagrams, place lifelines before messages.

### Edge Routing Quality

- **Always specify connection points** explicitly (`exitX`, `exitY`, `entryX`,
  `entryY` plus `exitDx=0;exitDy=0;entryDx=0;entryDy=0;`) on edges without
  waypoints. This ensures deterministic rendering across different viewers.
- **Corner connections forbidden**: Never set both exit/entry coordinates to
  0 or 1 simultaneously (e.g., `exitX=1;exitY=1;` creates a diagonal stub).
  Always use face midpoints or distributed positions.
- **Minimum 30px last-segment**: The final segment entering a target shape
  must be at least 30px long. Add waypoints if needed.
- **Fan-out distribution**: When 3+ edges leave the same face of a node, spread
  `exitX`/`exitY` values at least 0.15 apart and use waypoints to create
  separate routing corridors.
- **Minimum 30px between parallel edges**: Parallel edge segments on the same
  axis must be at least 30px apart to remain visually distinct.
- **No label backgrounds on edges**: Do not use `labelBackgroundColor` on edge
  styles as it hides the arrow line under the label.

### Text and Labels

- Always include `html=1;` in styles when using HTML labels
- Minimum font size: 10px for labels, 12px for shape text, 14-18px for titles
- Use `&lt;b&gt;` for bold titles within HTML labels
- Use `&lt;br&gt;` for line breaks
- Add `spacingLeft` and `spacingTop` (5-10px) for text padding inside shapes
- Style strings must always end with a trailing `;`

### XML Formatting

- **One `mxCell` per line** — never minify/single-line the XML
- Indent child elements (e.g., `mxGeometry` inside `mxCell`)
- Use 2-space indentation
- This ensures the XML is patchable and diffable

### Sizing Guidelines

| Content Length   | Recommended Width | Height |
|------------------|-------------------|--------|
| Short (< 15 chars)  | 120-150px     | 50-60px |
| Medium (15-30 chars) | 160-200px     | 60-80px |
| Long (> 30 chars)    | 200-250px     | 80-100px |
| Container title      | Width of children + 40px padding | Auto |

### Canvas Sizing

Calculate canvas to fit all content with margins:

```
pageWidth  = max(rightmost_element.x + width) + 100
pageHeight = max(bottommost_element.y + height) + 100
```

---

## 8. Workflow

### Phase 1: Design

1. Determine diagram type (block, sequence, message flow, flowchart)
2. Identify all elements and their relationships
3. Decide on groupings and containment hierarchy
4. Choose color palette from Section 6
5. Estimate canvas size

### Phase 2: Layout Calculation

1. Calculate positions on 10px grid
2. Size containers to fit children with padding
3. Plan edge routing (which face each edge exits/enters)
4. Verify no overlapping elements

### Phase 3: Implementation

1. Start from the appropriate template in `templates/`
2. Write XML with proper structure and indentation
3. Place containers first, then shapes, then edges
4. Apply consistent styles from the palette

### Phase 4: Verification

Before finalizing, verify:

- [ ] XML is well-formed (matching open/close tags, proper encoding)
- [ ] All IDs are unique
- [ ] All `parent` references point to valid IDs
- [ ] All `source`/`target` on edges point to valid IDs
- [ ] Root cells `id="0"` and `id="1"` are present
- [ ] All shapes have `vertex="1"` and edges have `edge="1"`
- [ ] Coordinates are on 10px grid
- [ ] No overlapping shapes
- [ ] Edge connection points are explicitly specified
- [ ] All text is readable (sufficient font size and contrast)
- [ ] HTML entities are properly encoded in `value` attributes
- [ ] Style strings end with trailing `;`
- [ ] XML is formatted with one `mxCell` per line
- [ ] Canvas size accommodates all elements with margins

### File Naming

Save as `.drawio` or `.drawio.xml`:
- `system-architecture.drawio`
- `api-sequence-flow.drawio.xml`
- `order-processing-flow.drawio`
- `event-routing.drawio.xml`

---

## 9. Common Mistakes to Avoid

| Mistake                               | Fix                                                |
|---------------------------------------|----------------------------------------------------|
| Missing `html=1;` in style            | HTML tags render as literal text. Always include.  |
| Missing `vertex="1"` on shapes        | Shape won't render. Always include.                |
| Missing `edge="1"` on edges           | Arrow won't render. Always include.                |
| Missing `parent="1"` (or parent ID)   | Element not visible.                               |
| Style not ending with `;`             | Last property silently ignored.                    |
| Duplicate cell IDs                    | Unpredictable rendering.                           |
| Missing root cells (id 0 and 1)       | Diagram fails to load.                             |
| Missing `as="geometry"` on mxGeometry | Geometry not applied.                              |
| Corner exit/entry points              | Diagonal stub in orthogonal routing.               |
| Minified/single-line XML              | Impossible to patch or diff.                       |
| Using `labelBackgroundColor` on edges | Hides the arrow line under the label.              |
| `fillColor=none` on text over edges   | Arrow line bleeds through. Use `fillColor=#FFFFFF`.|
| Off-grid coordinates                  | Visual drift when editing.                         |

---

## 10. References

- `references/best-practices.md` — Detailed layout rules, edge routing, anti-patterns
- `templates/` — Starter templates for each diagram type
- [Draw.io documentation](https://www.diagrams.net/doc/)
- [Shape library source](https://github.com/jgraph/drawio/tree/dev/src/main/webapp/shapes)
