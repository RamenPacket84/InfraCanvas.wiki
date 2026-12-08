# Getting Started

## Requirements

- macOS 14.0 or later.
- No separate SF Symbols installation is required. InfraCanvas uses the symbols provided by macOS and automatically falls back to a built-in symbol when a newer symbol is unavailable.

## Install From The DMG

1. Download the latest DMG from the [[Releases]] page.
2. Open the DMG.
3. Drag `InfraCanvas.app` into `Applications`.
4. Launch InfraCanvas.

The GitHub release DMG is Developer ID signed and Apple-notarized.

## Create A Board

InfraCanvas opens to an infinite canvas where you can start from scratch or launch a starter diagram from **File → New from Template** (`Shift-Command-T`).

Useful first steps:

- Drag components directly from the left catalog (220+ templates) onto the canvas, or click to place them.
- Choose from 8 visual shapes—including cards, rectangles, pills, decision diamonds, database cylinders, callouts, borderless text labels, and persistent VPC/subnet zones.
- Hover over any component and drag from an outer connection port to wire directly to another component, or press `C` to use the Connect tool.
- Double-click a component title, subtitle, or connector label to edit text inline, or use the right Inspector to adjust colors, shapes, fills, borders, SF Symbols, exact coordinates, and Shape Data metadata.
- Resize from any of the 8 corner or edge handles, with smart alignment guides and optional dot-grid snapping (hold `Option` to bypass snapping for a gesture).
- Organize larger diagrams across multiple pages using the bottom page tab bar, manage visibility and locks from the **Outline** sidebar, and jump to any element with **Find on Canvas** (`Command-F`).
- Export boards or selections to **PNG**, **PDF**, or **SVG** (Light, Dark, Solid, Grid, or Transparent), copy directly as PNG (`Shift-Command-C`) or SVG, or import/export **Mermaid** flowcharts.

## Navigation & Tools

- `V` / `H` / `C`: Switch between **Select**, **Pan**, and **Connect** tools.
- Drag empty canvas space in Select mode to marquee-select (`Shift`-drag to add to the selection).
- Hold `Space` while dragging, middle-mouse drag, use two-finger trackpad scroll, or drag inside the bottom-right minimap to pan.
- `Command-1` fits the entire board in view; `Command-2` zooms to the current selection; `Command-0` resets zoom to 100%.

## Connector Types & Styles

Connector type describes the meaning of the relationship:

- Generic
- Ethernet
- Wi-Fi
- Fiber
- VPN
- Power / PoE
- Dependency

Connector style controls the route shape:

- Straight
- Curved (cubic Bezier)
- Elbow (obstacle-avoiding with rounded corners and optional manual bend points)

Connector type and style are independent—so a connector can be, for example, `Wi-Fi + Elbow`, `Fiber + Curved`, or `Ethernet + Straight`—with customizable start/end arrowheads and semicircular line jumps across crossings.
