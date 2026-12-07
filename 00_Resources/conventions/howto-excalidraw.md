# Excalidraw Conventions

Rules for generating `.excalidraw` diagrams, for humans and AI agents.
Follow them literally. If a rule conflicts with a user request, ask once, then follow the user.

> Values below target the current Excalidraw JSON schema (`type: "excalidraw"`, `version: 2`).
> Font family IDs and field names may change across Excalidraw versions: if a generated file renders wrong, check them first.

---

## 1. Profiles

Pick the profile from the diagram type. Never mix profiles in one diagram.

| Profile | Use for | Roughness | Font (`fontFamily`) |
|---|---|---|---|
| **Clean** | Architecture (C4, cloud, integrations), process flows, sequence diagrams | `0` | `6` (Nunito) |
| **Sketch** | Brainstorm, quick ideas | `1` | `5` (Excalifont) |

If the type is unclear, use **Clean**.

---

## 2. Global rules (Clean profile)

| Property | Value |
|---|---|
| Language | English only, for every label |
| Text color | `#1E1E1E` |
| Canvas background (`viewBackgroundColor`) | `#FFFFFF` |
| `gridSize` | `20` (all coordinates are multiples of 20) |
| `strokeWidth` | `2` |
| `fillStyle` | `solid` |
| `opacity` | `100` |
| Font sizes | Title `28` / Node label `16` / Arrow label `14` (never below 14) |
| Default node size | `180 x 80` |
| Spacing | `80` horizontal, `60` vertical between nodes |
| Direction | Left to right. Users/actors on the left, external systems on the right |
| Max nodes | 12 per diagram. Above that, split into several diagrams |
| Titles | One title text top-left, format: `<Diagram type>: <Subject>` |

---

## 3. Roles (architecture)

Every node has a **role prefix** in its label, a **shape** and **colors**. Label format: `[ROLE] Name`.

| Prefix | Meaning | Shape | `backgroundColor` | `strokeColor` | `roundness` |
|---|---|---|---|---|---|
| `[USER]` | Person or actor | `ellipse` | `#FFF3BF` | `#E67700` | n/a |
| `[SVC]` | Service, API, application | `rectangle` | `#D0EBFF` | `#1971C2` | `{"type":3}` |
| `[DB]` | Database, storage | `rectangle` | `#D3F9D8` | `#2F9E44` | `null` |
| `[MQ]` | Queue, broker, event bus | `rectangle` | `#E5DBFF` | `#6741D9` | `null` |
| `[EXT]` | External system, third party | `rectangle` | `#E9ECEF` | `#495057` | `{"type":3}` |

Notes:
- `[DB]` and `[MQ]` share the same shape: color and prefix disambiguate. The prefix is **mandatory**, never rely on color alone.
- Names are short (max 3 words), Title Case: `[SVC] Payment API`.
- Use one role per node. If a node fits two roles, split it or pick the dominant one.

### Trust boundary

Use a boundary around any group of nodes that share a trust or ownership perimeter (e.g. internal network, bank perimeter, cloud account).

| Property | Value |
|---|---|
| Shape | `rectangle`, `roundness: {"type":3}` |
| `backgroundColor` | `transparent` |
| `strokeColor` | `#C92A2A` |
| `strokeStyle` | `dashed` |
| Label | Top-left text, color `#C92A2A`, size `14`, format `Trust boundary: <name>` |
| Z-order | First in the `elements` array (drawn behind everything) |

`[EXT]` nodes always sit **outside** every trust boundary.

---

## 4. Arrows

| Meaning | `strokeStyle` | `endArrowhead` |
|---|---|---|
| Synchronous call | `solid` | `arrow` |
| Asynchronous message / event | `dashed` | `arrow` |
| Return message (sequence only) | `dotted` | `arrow` |

Rules:
- **Every arrow has a label** with the protocol: `REST`, `gRPC`, `SOAP`, `AMQP`, `Kafka`, `SQL`, `SFTP`, `HTTPS`. Optional verb after a dash: `REST - create order`.
- Arrow color `#1E1E1E`, `strokeWidth` `2`.
- Arrows are **bound** to shapes: set `startBinding` / `endBinding` and add the arrow to each shape's `boundElements`.
- Straight arrows by default. Use extra `points` for elbows only if needed to avoid crossing.
- **No arrow crossings.** If unavoidable, reorder nodes first, then accept at most one.
- No bidirectional arrows: draw two arrows with their own labels.

---

## 5. Process flows (Clean)

| Prefix | Meaning | Shape | `backgroundColor` | `strokeColor` | `roundness` |
|---|---|---|---|---|---|
| `[START]` / `[END]` | Entry / exit point | `ellipse` | `#E9ECEF` | `#495057` | n/a |
| `[STEP]` | Action | `rectangle` | `#D0EBFF` | `#1971C2` | `{"type":3}` |
| `[DEC]` | Decision (yes/no) | `diamond` | `#FFF9DB` | `#F08C00` | n/a |

- Direction: top to bottom for flows. Decision outputs are labeled `Yes` / `No` on the arrow.
- One `[START]`, at least one `[END]`.
- Arrows in flows are solid, labels are optional (required only on `[DEC]` outputs).

---

## 6. Sequence diagrams (Clean)

- Participants: top row, same roles and colors as section 3, evenly spaced (`240` apart).
- Lifeline: vertical `line`, `strokeStyle: dashed`, `strokeColor: #868E96`, from the participant down.
- Messages: horizontal arrows, top to bottom in time order, `40` vertical gap.
- Message labels: `<number>. <action>`, e.g. `1. POST /orders`.
- Sync = solid, async = dashed, return = dotted (section 4).

---

## 7. Sketch profile (brainstorm)

Same file structure, relaxed rules:

| Property | Value |
|---|---|
| `roughness` | `1` |
| `fontFamily` | `5` |
| `fillStyle` | `solid` |
| Palette | Same as Clean, optional |
| Role prefixes | Optional |
| Grid snap / node cap | Not enforced |
| Labels | Still English |

---

## 8. Pre-flight checklist (agents)

Before returning a file, verify:

1. Profile chosen from the diagram type, no mixing.
2. Every node has a role prefix (Clean profile) and the correct shape/colors from the tables.
3. Every arrow has a protocol label, correct `strokeStyle`, and bindings on both ends.
4. No arrow crossings, no overlapping nodes, nothing below font size 14.
5. `[EXT]` nodes are outside every trust boundary.
6. All coordinates are multiples of 20, at most 12 nodes.
7. The file is valid JSON with the wrapper from section 9.

---

## 9. Minimal example (Clean, architecture)

Two nodes (`[SVC]` and `[DB]`) with one synchronous labeled arrow.

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "excalidraw-conventions",
  "elements": [
    {
      "id": "svc1", "type": "rectangle",
      "x": 100, "y": 100, "width": 180, "height": 80, "angle": 0,
      "strokeColor": "#1971C2", "backgroundColor": "#D0EBFF",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 0, "opacity": 100, "groupIds": [], "frameId": null,
      "roundness": { "type": 3 }, "seed": 1, "version": 1, "versionNonce": 1,
      "isDeleted": false, "updated": 1, "link": null, "locked": false,
      "boundElements": [
        { "id": "t1", "type": "text" },
        { "id": "a1", "type": "arrow" }
      ]
    },
    {
      "id": "t1", "type": "text",
      "x": 110, "y": 128, "width": 160, "height": 25, "angle": 0,
      "strokeColor": "#1E1E1E", "backgroundColor": "transparent",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 0, "opacity": 100, "groupIds": [], "frameId": null,
      "roundness": null, "seed": 2, "version": 1, "versionNonce": 2,
      "isDeleted": false, "updated": 1, "link": null, "locked": false,
      "boundElements": null,
      "text": "[SVC] Payment API", "originalText": "[SVC] Payment API",
      "fontSize": 16, "fontFamily": 6, "textAlign": "center",
      "verticalAlign": "middle", "containerId": "svc1",
      "lineHeight": 1.25, "autoResize": true
    },
    {
      "id": "db1", "type": "rectangle",
      "x": 460, "y": 100, "width": 180, "height": 80, "angle": 0,
      "strokeColor": "#2F9E44", "backgroundColor": "#D3F9D8",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 0, "opacity": 100, "groupIds": [], "frameId": null,
      "roundness": null, "seed": 3, "version": 1, "versionNonce": 3,
      "isDeleted": false, "updated": 1, "link": null, "locked": false,
      "boundElements": [
        { "id": "t2", "type": "text" },
        { "id": "a1", "type": "arrow" }
      ]
    },
    {
      "id": "t2", "type": "text",
      "x": 470, "y": 128, "width": 160, "height": 25, "angle": 0,
      "strokeColor": "#1E1E1E", "backgroundColor": "transparent",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 0, "opacity": 100, "groupIds": [], "frameId": null,
      "roundness": null, "seed": 4, "version": 1, "versionNonce": 4,
      "isDeleted": false, "updated": 1, "link": null, "locked": false,
      "boundElements": null,
      "text": "[DB] Orders Store", "originalText": "[DB] Orders Store",
      "fontSize": 16, "fontFamily": 6, "textAlign": "center",
      "verticalAlign": "middle", "containerId": "db1",
      "lineHeight": 1.25, "autoResize": true
    },
    {
      "id": "a1", "type": "arrow",
      "x": 281, "y": 140, "width": 178, "height": 0, "angle": 0,
      "strokeColor": "#1E1E1E", "backgroundColor": "transparent",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 0, "opacity": 100, "groupIds": [], "frameId": null,
      "roundness": null, "seed": 5, "version": 1, "versionNonce": 5,
      "isDeleted": false, "updated": 1, "link": null, "locked": false,
      "boundElements": [{ "id": "t3", "type": "text" }],
      "points": [[0, 0], [178, 0]],
      "startBinding": { "elementId": "svc1", "focus": 0, "gap": 1 },
      "endBinding": { "elementId": "db1", "focus": 0, "gap": 1 },
      "startArrowhead": null, "endArrowhead": "arrow", "elbowed": false
    },
    {
      "id": "t3", "type": "text",
      "x": 340, "y": 118, "width": 60, "height": 18, "angle": 0,
      "strokeColor": "#1E1E1E", "backgroundColor": "transparent",
      "fillStyle": "solid", "strokeWidth": 2, "strokeStyle": "solid",
      "roughness": 0, "opacity": 100, "groupIds": [], "frameId": null,
      "roundness": null, "seed": 6, "version": 1, "versionNonce": 6,
      "isDeleted": false, "updated": 1, "link": null, "locked": false,
      "boundElements": null,
      "text": "SQL", "originalText": "SQL",
      "fontSize": 14, "fontFamily": 6, "textAlign": "center",
      "verticalAlign": "middle", "containerId": "a1",
      "lineHeight": 1.25, "autoResize": true
    }
  ],
  "appState": { "gridSize": 20, "viewBackgroundColor": "#FFFFFF" },
  "files": {}
}
```
