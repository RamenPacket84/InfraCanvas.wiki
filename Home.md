# InfraCanvas Wiki

InfraCanvas is a native, local-first macOS diagramming app for mapping cloud architectures, network topologies, workflows, and system designs—with rich shapes, VPC/subnet zones, smart connectors, multi-page boards, Terraform import, Mermaid interop, AI workflow support, and PNG/PDF/SVG export.

Scroll through the complete guide below, or use the section links in the right sidebar to jump straight to any topic.

- **Repository:** https://github.com/RamenPacket84/InfraCanvas
- **Website:** https://infra-canvas.com
- **Latest Release:** https://github.com/RamenPacket84/InfraCanvas/releases/latest

---

## Getting Started

Already have Terraform files? [Import a project or try the three-tier AWS example](Home#import-terraform-configurations).

### Requirements

- **macOS 14.0 (Sonoma) or later.** The v0.4.0 download supports Apple silicon and Intel Macs.
- No separate SF Symbols installation is required. InfraCanvas uses the symbols provided by macOS and automatically falls back to a built-in symbol when a newer symbol is unavailable.

### Install from the DMG

1. Download the latest `.dmg` from [GitHub Releases](https://github.com/RamenPacket84/InfraCanvas/releases/latest).
2. Open the disk image.
3. Drag `InfraCanvas.app` into your **Applications** folder.
4. Launch InfraCanvas.

Every GitHub release DMG is Developer ID signed and Apple-notarized.

### Quick Start

1. Start from a blank board or choose **File → New from Template…** (`Shift-Command-T`) for a starter architecture, network, or incident response diagram.
2. Drag components directly from the left catalog (220+ templates) onto the canvas—or click to place them—and resize from any of the 8 corner or edge handles.
3. Choose from 8 visual shapes: cards, rectangles, pills, decision diamonds, database cylinders, callouts, borderless text labels, and persistent VPC/subnet zones.
4. Hover over any component and drag from an outer connection port to wire directly to another component, or press `C` to use the **Connect** tool.
5. Double-click any component title, subtitle, or connector label to edit inline, or use the right Inspector to adjust colors, shapes, fills, borders, SF Symbols, exact coordinates, and Shape Data metadata.
6. Organize larger diagrams across multiple pages using the bottom page tab bar, manage visibility and locks from the **Outline** sidebar, and jump to any element with **Find on Canvas** (`Command-F`).
7. Save your portable `.infracanvas` board (`Command-S`) or export to **PNG**, **PDF**, **SVG** (Light, Dark, Solid, Grid, or Transparent), or **Mermaid**.

### Connector Types & Styles

**Connector type** describes the meaning of the relationship:

- Generic · Ethernet · Wi-Fi · Fiber · VPN · Power / PoE · Dependency

**Connector style** controls the route shape:

- **Straight** — direct line between endpoints
- **Curved** — smooth cubic Bezier curve
- **Elbow** — obstacle-avoiding orthogonal routing with rounded corners and optional manual bend points

Connector type and style are independent—so a link can be `Wi-Fi + Elbow`, `Fiber + Curved`, or `Ethernet + Straight`—with customizable start/end arrowheads and semicircular line jumps across crossings.

To add a manual bend point, right-click an elbow connector and choose **Add Bend Here**. Drag the bend handle to reposition it, or choose **Reset to Automatic Route** to return to automatic routing.

---

## Import Terraform configurations

Turn a Terraform project into an editable InfraCanvas diagram with **File → Import → Terraform Configuration…**. Everything runs locally on your Mac. You can use this feature without installing Terraform or signing in to a cloud account.

### Try the three-tier AWS example

1. Download the [v0.4.0 source ZIP](https://github.com/RamenPacket84/InfraCanvas/archive/refs/tags/v0.4.0.zip) and unzip it. The [sample folder](https://github.com/RamenPacket84/InfraCanvas/tree/v0.4.0/Tests/InfraCanvasTests/Fixtures/ThreeTier) is under `Tests/InfraCanvasTests/Fixtures/ThreeTier`.
2. Choose **File → Import → Terraform Configuration…**, select the **ThreeTier** folder and click **Review**. Selecting the folder includes both `network.tf` and `services.tf`.
3. Keep **Architecture View** and **New Document** selected. Expand the warning to see why the `application_ami` input has no value. You can import this example without supplying an AMI.
4. Click **Import**. Double-click a title to edit it, or select a shape and open **Shape Data** in the inspector to find its Terraform address. Press `Command-S` to save the new `.infracanvas` document.

![Import preview for the two-file AWS example showing resource counts, diagram style and destination](TerraformPreview.png)

The preview detects **23 resources**. With the default settings, 7 become components and 7 become zones. Three are filtered out and six contribute associations or metadata. The resulting diagram has 10 connections.

![Generated diagram showing a load balancer forwarding through a target group to two EC2 instances in separate Availability Zones, with a database in the same VPC](TerraformThreeTier.png)

Follow the solid arrows from **Front ALB** through **App Target Group** to **App 01** and **App 02**. The dashed links from **Postgres** show DB subnet group membership. They establish neither replication nor application traffic. The example contains no confirmed connection from the application servers to the database.

### Choose a diagram style

| View | When to use it | How to read it |
| --- | --- | --- |
| **Architecture View** | Present services and network boundaries. | VPC and subnet zones show placement. Solid arrows show configured forwarding or integrations. Dashed lines show associations and permissions. |
| **Dependency View** | Trace what a resource references or depends on. | Dashed arrows point from each consumer to its prerequisites, including explicit `depends_on` entries. If a condition is unknown, both possible branches can appear. |

Switch views in the preview to compare the counts. The example produces **13 components, 7 zones and 28 connections** in Dependency View with its default settings. Changing options reuses the analyzed configuration.

### Choose a destination

| Destination | Result |
| --- | --- |
| **New Document** | Opens a separate unsaved diagram and leaves your current document unchanged. |
| **New Page in Current Document** | Adds a uniquely named page and switches to it. |
| **Current Board** | Places the imported diagram beside existing content and selects the new shapes. |

Use `Command-Z` to undo a page or board import in one step. Reimporting adds a fresh copy. Edits in InfraCanvas and changes to the Terraform files stay independent.

### Advanced options

- Keep **Automatically arrange components**, **Group by VPC** and **Group by subnet** enabled for the default layout. Resources spanning several subnets appear once at their shared level.
- Include **security groups**, **IAM resources** or **data sources** when you need more detail. These are hidden by default.
- **Include supporting resources** gives records such as listeners their own shapes. It defaults to on in Dependency View and off in Architecture View.
- Turn off **Show component subtitles** to simplify labels. Turn off **Show infrastructure associations** in Architecture View to hide neutral links while keeping forwarding arrows.

### Supported files and privacy

Select a project folder to read its visible `.tf` files, or choose a single `.tf` file to exclude its siblings. InfraCanvas follows accessible local modules within the project. It skips remote downloads, state files and `.tfvars` files. It never runs Terraform, initializes providers or executes commands from your configuration.

InfraCanvas has [49 AWS resource mappings](https://github.com/RamenPacket84/InfraCanvas/blob/v0.4.0/Docs/TerraformImport.md#mapping-and-display). Unmapped resources use generic editable shapes. The diagram reflects what can be inferred from the configuration. It does not query deployed infrastructure.

Mark sensitive inputs in Terraform. Review titles and Shape Data before sharing a diagram, since ordinary names, source filenames, resource identifiers and network ranges can reveal details about your environment.

---

## Canvas Tips

- Drag empty canvas space in Select mode to marquee-select components (hold `Shift` to add to the current selection).
- Pan using two-finger trackpad scroll, holding `Space` while dragging, middle-mouse dragging, the **Pan** tool (`H`), or clicking/dragging the bottom-right minimap.
- Use the scroll wheel to zoom. On a trackpad, hold `Option` while scrolling to zoom instead of pan.
- Resize from any of the 8 corner or edge handles; hold `Shift` on a corner handle to preserve proportions.
- Hold `Option` while dragging or resizing to bypass snap-to-grid and smart alignment guides for that gesture.
- Use the toolbar or **Canvas** menu to switch between dot-grid and solid backgrounds, or toggle connector line jumps in the Board Inspector.
- Right-click components, connectors, groups, or empty canvas space for quick actions (Bulk Style, Align/Distribute, Lock/Hide, and Copy as PNG/SVG).

---

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Command-N` | New board |
| `Shift-Command-T` | New from template |
| `Command-O` | Open a board |
| `Command-F` | Find on canvas |
| `Command-S` | Save |
| `Shift-Command-S` | Save As |
| `Command-E` | Export as PNG |
| `Shift-Command-E` | Export as PDF |
| `Option-Command-E` | Export as SVG |
| `Command-C` / `Command-X` / `Command-V` | Copy / cut / paste |
| `Shift-Command-C` | Copy board or selection as PNG |
| `Command-A` | Select all components |
| `Command-D` | Duplicate selection |
| `Command-Z` / `Shift-Command-Z` | Undo / redo |
| `Command-L` | Connect two selected components |
| `Shift-Command-N` | Add a component |
| `Command-+` / `Command--` | Zoom in / out |
| `Command-0` | Reset the view |
| `Command-1` | Zoom to fit all components |
| `Command-2` | Zoom to selection |
| `Command-'` | Toggle snap to grid |
| `Escape` | Cancel connection / return to Select / clear selection |
| `V` / `H` / `C` | Switch to Select / Pan / Connect tool |
| `Space` (hold) | Temporarily pan the canvas |
| `Arrow Keys` | Nudge selection |
| `Shift-Arrow Keys` | Nudge by one grid step |
| `Command-G` / `Shift-Command-G` | Group / ungroup selection |
| `Command-]` / `Command-[` | Bring forward / send backward |
| `Shift-Command-]` / `Shift-Command-[` | Bring to front / send to back |
| `Delete` | Delete the selection |

---

## Using AI with InfraCanvas

InfraCanvas is local-first and saves boards as portable, human-readable JSON `.infracanvas` files. Because the format is plain JSON—and InfraCanvas also supports Mermaid flowchart import—you can use **any AI assistant you already prefer** with zero API keys, cloud accounts, or plugins required inside InfraCanvas.

You can open this guide inside the app anytime from **Help → Using AI with InfraCanvas…** or copy the starter prompt directly from **Help → Copy AI Starter Prompt**.

![Using AI with InfraCanvas help sheet](Infracanvas_AI_Help.png)

### Workflow 1: AI CLI & Coding Agents (Fastest)

*Works great with **Claude Code**, **Gemini CLI**, **Codex**, **Antigravity**, **Cursor**, and similar terminal or IDE agents.*

1. **Copy the Starter Prompt** below (or choose **Help → Copy AI Starter Prompt** in InfraCanvas).
2. **Open your AI agent** in the folder where you keep your diagrams.
3. **Paste the prompt** and replace the final section with a plain-English description of what you want built—including the components, zones, key flows, or layout preferences (e.g., *"don't make it too crowded"*).
4. **Ask the agent to save it as a `.infracanvas` file** (for example, `my-architecture.infracanvas`) and open it with `open -a InfraCanvas my-architecture.infracanvas` (or double-click it in Finder).
5. **Refine in InfraCanvas** — drag nodes, tweak labels, inspect Shape Data metadata, or export directly as PNG, PDF, or SVG.

> [!TIP]
> You can also iterate on an existing board: ask your AI agent to open an existing `.infracanvas` file and add new components, reorganize zones, or populate Shape Data metadata fields.

### Workflow 2: Web or Desktop AI Chat (No Terminal Needed)

*Works with **ChatGPT**, **Claude**, **Gemini**, or any local LLM UI.*

**Option A: Full `.infracanvas` Board (Recommended)**
Gives you full access to zones/containers, SF Symbols, colors, typed connectors (`wifi`, `ethernet`, `vpn`, `fiber`, `power`), notes, and Shape Data metadata.

1. Copy the **AI Starter Prompt** below and paste it into your AI chat.
2. Describe the diagram you want at the bottom of the prompt.
3. Save the generated JSON output as a plain-text file ending in `.infracanvas` (for example, `cloud-architecture.infracanvas`).
4. Double-click the file—or open it in InfraCanvas with **File → Open…** (`⌘O`).

**Option B: Quick Mermaid Flowchart Import**
Best when you want the fastest possible copy-paste flow without saving a JSON file.

1. Ask your AI assistant for a Mermaid flowchart (`flowchart LR` or `graph TD`) with `subgraph` sections and labeled edges.
2. In InfraCanvas, choose **File → Import → Mermaid…**, paste the Mermaid snippet, and click **Import Diagram**.
3. InfraCanvas automatically creates the components, zones, and connectors and lays them out for you.

### Example Prompts to Try

- **Multi-Tier Cloud Architecture:**
  > Build a clean `.infracanvas` board for a production cloud web app with Clients, Edge CDN/WAF, Load Balancer, API Service, Background Worker, Redis Cache, and Primary/Replica Postgres inside VPC and Private Data Subnet zones.
- **Office & Homelab Network:**
  > Build an uncluttered `.infracanvas` network topology showing ISP Fiber WAN, Edge Firewall, Core PoE Switch, Wi-Fi Access Point, and a Storage NAS inside a Trusted LAN zone with typed Ethernet, Fiber, and PoE connectors.
- **Incident Response Runbook:**
  > Build a clean `.infracanvas` flowchart for an on-call incident response process: Alert Triggered, Automated Triage, SEV-1 decision diamond, War Room escalation vs Standard Fix, and Postmortem completion.

### InfraCanvas AI Starter Prompt (Schema v8)

Copy everything in the block below and paste it into your AI assistant:

````text
You are helping me create or edit a diagram for InfraCanvas (a native macOS diagramming app).
Output a valid `.infracanvas` JSON file (UTF-8, pretty-printed) that conforms to InfraCanvas schemaVersion 8.

## Document Structure
Top-level JSON object:
{
  "schemaVersion": 8,
  "activePageIndex": 0,
  "board": { <same fields as the active page, with "name" set to the document title> },
  "pages": [
    {
      "id": "<RFC 4122 UUID>",
      "name": "<Page name>",
      "backgroundStyle": "grid" | "solid",
      "lineJumpsEnabled": true,
      "groups": [],
      "nodes": [ ... ],
      "edges": [ ... ]
    }
  ]
}

## Node Fields
Each item in `nodes`:
- `id`: unique uppercase RFC 4122 UUID string
- `title`: short label (keep concise so it does not truncate)
- `subtitle`: short secondary line
- `notes`: optional detailed description shown in the Inspector
- `symbolName`: valid macOS 14+ SF Symbol name (e.g. `macbook`, `cloud`, `network`, `wifi`, `lock.shield`, `checkmark.seal`, `server.rack`, `cylinder.split.1x2`, `person.3`, `globe`, `switch.2`, `gearshape.2`, `textformat`)
- `x`, `y`, `width`, `height`: numbers on a 32pt grid
- `tint`: blue | green | orange | purple | red | gray
- `category`: General | People | Devices | Network | Identity | Cloud | Services | Data | Process | Security
- `shape`: roundedCard | rectangle | pill | diamond | cylinder | container | callout | text
- `fillStyle`: standard | accentBar | tinted | solid | none
- `borderStyle`: solid | dashed | none
- `hasShadow`: true for foreground cards/pills, false for containers/text
- `isLocked`: false, `isHidden`: false
- `metadata`: array of `{ "id": "<UUID>", "key": "<Label>", "value": "<Value>" }`

## Edge Fields
Each item in `edges`:
- `id`: unique uppercase RFC 4122 UUID string
- `sourceNodeID`, `targetNodeID`: matching node UUIDs
- `label`: short connector label, `showsLabel`: true
- `hasArrow`: true, `startArrow`: none | filled | open | diamond | circle, `endArrow`: none | filled | open | diamond | circle
- `style`: straight | orthogonal | curved
- `kind`: generic | ethernet | wifi | fiber | vpn | power | dependency
- `manualRoute` (optional, for orthogonal elbows):
  `{ "sourceSide": "left | right | top | bottom", "targetSide": "left | right | top | bottom", "waypoints": [{ "x": 0, "y": 0 }] }`

## Layout & Visual Quality Rules (Important!)
1. **Coordinate system is Y-up**: larger `y` is higher on screen (`y: 700` is near the top, `y: 128` is near the bottom).
2. **Avoid text truncation**: use `width: 240` to `264` and `height: 96` for standard `roundedCard` nodes (`fillStyle: "accentBar"`), and keep titles/subtitles concise.
3. **Zones / Containers**: use `shape: "container"`, `fillStyle: "tinted"`, `borderStyle: "dashed"`. Reserve ~64pt at the top inside a container for its header bar + subtitle (e.g. container `height: 224` with child cards at `container.y + 32`, `height: 96`).
4. **Keep it uncluttered**: leave at least 128–192pt between neighboring cards so connector labels sit in open whitespace without overlapping boxes or headers.
5. **Prevent overlapping lines**: when multiple connectors attach to the same node, use `manualRoute` with distinct `sourceSide` / `targetSide` anchors (`top`, `right`, `bottom`, `left`) and clean right-angle `waypoints`.
6. **Match `board` and `pages[0]`**: keep `board.nodes`, `board.edges`, and `board.groups` identical to `pages[activePageIndex]`.

## My Diagram Request
[Describe the architecture, network, or workflow you want InfraCanvas to build here.]
````

---

## Screenshots

### Cloud Web Architecture

Multi-page architecture board featuring VPC and Private Data Subnet zones, pill/card/cylinder shapes, rounded-elbow and curved connectors with line jumps, dot grid, and interactive minimap.

![Cloud Web Architecture in InfraCanvas](CloudWebArchitecture.png)

### Office & Homelab Network

Network topology diagram showing a Trusted LAN zone, typed Ethernet/Fiber/Wi-Fi links, a Storage NAS cylinder, and live minimap overview.

![Office and Homelab Network in InfraCanvas](OfficeHomelabNetwork.png)

### Incident Response Flow

Process and escalation diagram using start/end pills, a severity decision diamond, a runbook callout note, and solid/dashed routing paths.

![Incident Response Flow in InfraCanvas](IncidentResponseFlow.png)

### Starter Template Gallery

Start from a blank infinite canvas or launch a pre-built multi-page architecture, network topology, or incident response template (`Shift-Command-T`).

![New from Template gallery in InfraCanvas](NewFromTemplate.png)

### Context Menu & Bulk Inspector

Multi-selection context menu and Bulk Style / Arrange Inspector for quick alignment, distribution, color/shape/symbol styling, Lock/Hide, grouping, and PNG/SVG clipboard copy.

![Context menu and Bulk Style Inspector in InfraCanvas](menu.png)

### Using AI with InfraCanvas

Built-in Help sheet (**Help → Using AI with InfraCanvas…**) with step-by-step AI CLI and web chat guides, example prompts, and one-click starter prompt copying.

![Using AI with InfraCanvas help sheet](Infracanvas_AI_Help.png)

---

## Releases

InfraCanvas releases are published through [GitHub Releases](https://github.com/RamenPacket84/InfraCanvas/releases).

### Latest Release

**[InfraCanvas 0.4.0](https://github.com/RamenPacket84/InfraCanvas/releases/tag/v0.4.0) · Build 8**

[Download InfraCanvas-0.4.0.dmg](https://github.com/RamenPacket84/InfraCanvas/releases/download/v0.4.0/InfraCanvas-0.4.0.dmg) for Apple silicon and Intel Macs running macOS 14 or later.

The DMG is Developer ID signed and notarized by Apple. You can compare the output of `shasum -a 256 ~/Downloads/InfraCanvas-0.4.0.dmg` with the SHA-256 checksum in the release notes.

### Release Notes

#### 0.4.0

- [Import Terraform configurations](Home#import-terraform-configurations) as editable AWS architecture or dependency diagrams. Preview resources and warnings before choosing a destination.
- Find Mermaid under **File → Import → Mermaid…**.
- Large diagrams route connectors faster. Selection exports preserve board settings, including line jumps.
- Document validation, save handling, clipboard operations and page history have additional safeguards.

#### 0.3.1
- **In-App AI Workflow Guide (`Help → Using AI with InfraCanvas…`)**: Added a native macOS Help tutorial covering both AI CLI/coding agents and Web/Desktop AI chat + Mermaid import workflows, with example prompts and direct Wiki links.
- **One-Click AI Starter Prompt (`Help → Copy AI Starter Prompt`)**: Copies a self-contained, schema-synced `.infracanvas` v8 prompt and layout guide so any AI assistant can generate clean, uncluttered boards without API keys.
- Updated the macOS app to version `0.3.1` (build 7).

#### 0.3.0
- **Visual Primitives & Zones**: Added 8 node shapes (Card, Rectangle, Pill, Diamond, Cylinder, Callout, Text Label, and Zone/Container), accent bars, solid/tinted/plain fill styles, border styles, optional shadows, persistent framed groups, and a searchable SF Symbol picker.
- **Direct Canvas Editing**: Added 8 corner/edge resize handles, hover connection ports with live wire previews, drag-and-drop from the catalog, double-click inline text editing, smart alignment guides, marquee selection by default (`V`/`H`/`C` tool keys, `Space` and middle-mouse pan), subtle dot grid background, and an interactive minimap.
- **Smart Connector Routing**: Added curved Bezier connectors, rounded elbow corners, semicircular line jumps across crossings, customizable start/end arrowheads, parallel edge separation, wrapped connector labels, and world-space route caching.
- **Multi-Page Boards, Outline & Templates**: Added multi-page `.infracanvas` documents (schema v8), a starter Template Gallery (`Shift-Command-T`), an Outline sidebar with Lock/Hide controls, Shape Data key-value metadata, hierarchical Auto-Layout, and Find on Canvas (`Command-F`).
- **Export & Interop**: Added vector SVG export (`Option-Command-E`), Light/Dark/Transparent/Grid export options, selection-only export, clipboard copy as PNG (`Shift-Command-C`) or SVG, and Mermaid flowchart import/export.
- **Inspector & Polish**: Added bulk styling, Match Width/Height, exact coordinate/size editing, color swatches, native document edited indicators, safe text-field shortcut handling, and synced app icon assets.

#### 0.2.2
- Updated the app icon to match the CRT style of ShellRef and Terminal Atlas.
- Gave each window its own board, with document commands focused on the active window.
- Grouped continuous Inspector typing into one undo action.
- Corrected the Up and Down arrow key directions on the canvas.

#### 0.2.1
- Fixed undo and redo dirty-state tracking relative to the last saved board.
- Kept the current document unchanged when Save As fails.
- Rejected board files created by newer, unsupported document schemas.
- Improved elbow connector routing around dense layouts.

---

## Troubleshooting

### macOS says the app cannot be opened

The GitHub release DMG is Developer ID signed and Apple-notarized. If macOS blocks the app on first launch, make sure the app was downloaded from the current [GitHub release](https://github.com/RamenPacket84/InfraCanvas/releases/latest) rather than copied from a local development build.

### Terraform resources or connections are missing

- If you chose one file, try its project folder to include sibling `.tf` files. Ensure any referenced local modules are accessible inside the project.
- Expand the warnings in the preview. Missing defaults, remote modules and unsupported expressions can leave relationships unresolved. Choose **Dependency View** to inspect possible references.
- Check **Advanced Options** for hidden resource types. A large project can show counts without a thumbnail. If **Import** is disabled, check that at least one usable shape remains.
- A subnet named “public” needs route evidence before it receives public styling. A security group permission alone does not establish a traffic path.

### A large PNG cannot be exported

Lower the export resolution, export a smaller selection or choose PDF or SVG. The PNG limit is 32,768 pixels per side and 256 MiB of uncompressed image data. Both limits apply after scaling.

### Older InfraCanvas versions cannot open a schema v8 board

InfraCanvas 0.3.0 introduced document schema v8 to support multi-page boards, new shapes, zones, curved connectors, and Shape Data metadata. InfraCanvas 0.4.0 continues to use schema v8. Use the [latest release](https://github.com/RamenPacket84/InfraCanvas/releases/latest) to open boards that an older version rejects.

### Xcode shows multiple macOS destinations

This warning is harmless—the build still succeeds:

```text
Using the first of multiple matching destinations
```

### AppIntents metadata warning

This warning is expected because InfraCanvas does not currently use AppIntents:

```text
Metadata extraction skipped. No AppIntents.framework dependency found.
```

### Swift test cannot write module caches

If running in a restricted environment, Swift may fail because it cannot write module caches. Run tests from a normal terminal session or allow Swift to write to the user cache directories.

### Dragging feels wrong after connecting components

After creating a connector, InfraCanvas should return to Select mode. If dragging starts another connector instead, make sure you are on a current release.

---

## Roadmap

InfraCanvas is intentionally focused on fast, local-first native macOS diagramming without subscriptions or cloud lock-in.

### Recently Shipped

- Offline Terraform import, AWS architecture and dependency views, faster routing and safer exports in v0.4.0
- Rich shape primitives (cards, pills, diamonds, cylinders, callouts, text labels, and VPC/subnet zones)
- Curved Bezier connectors, rounded elbows, line jumps, and customizable arrowheads
- Direct canvas editing (8 resize handles, hover connection ports, inline text editing, smart alignment guides, interactive minimap)
- Multi-page boards, starter templates, Outline sidebar with Lock/Hide, Shape Data metadata, hierarchical Auto-Layout, and Find on Canvas
- Vector SVG export, Light/Dark/Transparent export options, clipboard PNG/SVG copy, Mermaid flowchart import/export, and the in-app **Using AI with InfraCanvas** guide

### Future Areas

- Custom user-saved stencil packs and reusable template libraries
- Additional Mermaid diagram types (sequence, ER, and architecture diagrams)
- Swimlane containers and expanded auto-layout presets
- Keyboard-driven quick-insert command palette
- Additional export formats and print pagination options

The roadmap is intentionally lightweight. [GitHub Issues](https://github.com/RamenPacket84/InfraCanvas/issues) remain the source of truth as the project grows.
