# Building From Source

## Requirements

- macOS 14 or newer
- Xcode with command-line tools
- Swift 6 toolchain through Xcode

## Clone

```sh
git clone https://github.com/RamenPacket84/InfraCanvas.git
cd InfraCanvas
```

## Run In Xcode

Open:

```sh
open InfraCanvas.xcodeproj
```

Select the `InfraCanvas` scheme, choose `My Mac`, and run.

## Run Tests

```sh
swift test
```

## Build From Terminal

```sh
xcodebuild -project InfraCanvas.xcodeproj -scheme InfraCanvas -configuration Debug -destination platform=macOS build
```

## Create A Local DMG

```sh
scripts/package_release.sh 0.1.0
```

The generated DMG is written to:

```sh
dist/InfraCanvas-0.1.0.dmg
```

The `dist/` folder is intentionally ignored by git.

