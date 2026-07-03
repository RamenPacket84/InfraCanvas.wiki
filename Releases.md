# Releases

InfraCanvas releases are published through GitHub Releases.

## Latest Release

- Version: `0.1.0`
- Release page: https://github.com/RamenPacket84/InfraCanvas/releases/tag/v0.1.0
- DMG: https://github.com/RamenPacket84/InfraCanvas/releases/download/v0.1.0/InfraCanvas-0.1.0.dmg

## Requirements

- macOS 14.0 or later.
- No separate SF Symbols installation is required. InfraCanvas uses the symbols provided by macOS and automatically falls back to a built-in symbol when a newer symbol is unavailable.

## Release Notes

### 0.1.0

Initial open-source release.

Includes:

- Native macOS canvas
- Component catalog
- Connector creation and editing
- Obstacle-aware elbow connector routing
- Connector labels
- Typed connectors
- Grouping and arranging tools
- PNG and PDF export
- `.infracanvas` board file support

## Signing And Notarization

The downloadable DMG is Developer ID signed and Apple-notarized. Gatekeeper should identify it as coming from a Notarized Developer ID source.

If a locally built development copy is shared outside the release process, macOS may still warn because that copy was not signed and notarized for distribution.
