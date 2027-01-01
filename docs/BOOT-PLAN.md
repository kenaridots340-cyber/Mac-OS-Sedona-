# Sedona 28.0 — Apple Silicon Boot Plan

## First target
MacBook Air M1 (2020), A2337.

## Hardware
- Apple M1
- 8-core CPU
- 8-core GPU
- 16 GB unified memory
- 512 GB SSD
- 13.3-inch Retina display
- 2560 × 1600 resolution

## Architecture
ARM64 / AArch64.

## Operating system
- Debian 11 Bullseye base
- Independent Sedona maintenance
- Apple Silicon-specific boot support

## Boot components
- Asahi Linux-compatible boot infrastructure
- m1n1
- U-Boot
- Device trees
- ARM64 Linux kernel
- Initramfs
- Debian 11 root filesystem

## Sedona desktop
- Liquid Glass interface
- Dark Glass icons
- macOS-inspired menu bar
- Dock
- Finder-inspired file manager
- Blue Liquid Metal wallpaper
- Sedona 28.0 boot branding

## Development milestones
1. Research M1 boot compatibility.
2. Prepare the ARM64 build environment.
3. Build the Debian root filesystem.
4. Integrate the compatible kernel and boot components.
5. Add the Sedona desktop.
6. Build a test image.
7. Verify boot and hardware functionality.
8. Publish a tested installation image.

## Safety
- Preserve macOS recovery options.
- No destructive disk operations in GitHub Actions.
- Do not claim bootability before testing.
- Document hardware compatibility.
- 
