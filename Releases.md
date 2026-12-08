# Releases

InfraCanvas releases are published through GitHub Releases.

## Latest Release

- Version: `0.3.0` (build 6)
- Release page: https://github.com/RamenPacket84/InfraCanvas/releases/tag/v0.3.0
- DMG: https://github.com/RamenPacket84/InfraCanvas/releases/download/v0.3.0/InfraCanvas-0.3.0.dmg

## Requirements

- macOS 14.0 or later.
- No separate SF Symbols installation is required. InfraCanvas uses the symbols provided by macOS and automatically falls back to a built-in symbol when a newer symbol is unavailable.

## Release Notes

### 0.3.0

- **Visual Primitives & Zones**: Added 8 node shapes (Card, Rectangle, Pill, Diamond, Cylinder, Callout, Text Label, and Zone/Container), accent bars, solid/tinted/plain fill styles, border styles, optional shadows, persistent framed groups, and a searchable SF Symbol picker.
- **Direct Canvas Editing**: Added 8 corner/edge resize handles, hover connection ports with live wire previews, drag-and-drop from the catalog, double-click inline text editing, smart alignment guides, marquee selection by default (`V`/`H`/`C` tool keys, `Space` and middle-mouse pan), subtle dot grid background, and an interactive minimap.
- **Smart Connector Routing**: Added curved Bezier connectors, rounded elbow corners, semicircular line jumps across crossings, customizable start/end arrowheads, parallel edge separation, wrapped connector labels, and world-space route caching.
- **Multi-Page Boards, Outline & Templates**: Added multi-page `.infracanvas` documents, a starter Template Gallery (`Shift-Command-T`), an Outline sidebar with Lock/Hide controls, Shape Data key-value metadata, hierarchical Auto-Layout, and Find on Canvas (`Command-F`).
- **Export & Interop**: Added vector SVG export (`Option-Command-E`), Light/Dark/Transparent/Grid export options, selection-only export, clipboard copy as PNG (`Shift-Command-C`) or SVG, and Mermaid flowchart import/export.
- **Inspector & Polish**: Added bulk styling, Match Width/Height, exact coordinate/size editing, color swatches, native document edited indicators, safe text-field shortcut handling, and synced app icon assets.

### 0.2.2

- Updated the app icon to match the CRT style of ShellRef and Terminal Atlas.
- Gave each window its own board, with document commands focused on the active window.
- Grouped continuous Inspector typing into one undo action.
- Corrected the Up and Down arrow key directions on the canvas.

### 0.2.1

- Fixed undo and redo dirty-state tracking relative to the last saved board.
- Kept the current document unchanged when Save As fails.
- Rejected board files from newer, unsupported document schemas.
- Improved elbow connector routing around dense layouts.

## Signing And Notarization

The downloadable DMG is Developer ID signed and Apple-notarized. Gatekeeper should identify it as coming from a Notarized Developer ID source.
