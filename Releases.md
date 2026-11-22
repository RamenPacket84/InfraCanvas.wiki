# Releases

InfraCanvas releases are published through GitHub Releases.

## Latest Release

- Version: `0.2.2`
- Release page: https://github.com/RamenPacket84/InfraCanvas/releases/tag/v0.2.2
- DMG: https://github.com/RamenPacket84/InfraCanvas/releases/download/v0.2.2/InfraCanvas-0.2.2.dmg

## Requirements

- macOS 14.0 or later.
- No separate SF Symbols installation is required. InfraCanvas uses the symbols provided by macOS and automatically falls back to a built-in symbol when a newer symbol is unavailable.

## Release Notes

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
