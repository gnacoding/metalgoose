# MetalGoose

GPU-accelerated screen upscaling and frame generation for macOS using Metal and MetalFX.

See the Reddit announcement thread: <https://www.reddit.com/r/macgaming/comments/1pfeha0/metalgoose_released/>

> **Status:** Experimental - GPU-side processing has known issues and is being actively developed.

## Requirements

- **macOS 13.0 (Ventura) or later** - Compatible with macOS 13.x, 14.x, 15.x (including 15.7 Sequoia)
- Apple Silicon Mac (M1 or later recommended for MetalFX features)
- Xcode 15+ for building from source

## Permissions

MetalGoose requires two system permissions to function:

1. **Accessibility** - For global hotkey support
2. **Screen Recording** - To capture window contents

The app will prompt you to grant these permissions on first launch. You can also enable them in System Settings > Privacy & Security.

## Usage

1. Launch MetalGoose
2. Grant required permissions if prompted (Accessibility + Screen Recording)
3. Configure your desired settings (upscaling, frame generation, anti-aliasing)
4. Click **START SCALING** - a 5-second countdown begins
5. **During the countdown**, click on the window you want to enhance (game, video, etc.)
6. When the countdown ends, MetalGoose captures and enhances that window
7. To stop, press `Cmd+Shift+T` or click **STOP SCALING**

> **Note:** MetalGoose cannot capture itself. Make sure another app is frontmost when the countdown ends.

### Hotkey

- `Cmd+Shift+T` - Toggle scaling on/off (works globally)

## Features

### Upscaling (MGUP-1)

- **Off** - Passthrough, no upscaling
- **MGUP-1** - MetalFX AI-powered spatial upscaling
- **MGUP-1 Fast** - Bilinear upscaling with adaptive sharpening
- **MGUP-1 Quality** - MetalFX Spatial with CAS (Contrast Adaptive Sharpening)

Scale factors from 1.0x to 10.0x are supported.

### Frame Generation (MGFG-1)

- Optical flow-based frame interpolation
- **Adaptive mode** - Auto-adjusts to reach target FPS (60-360)
- **Fixed mode** - 2x, 3x, or 4x frame multiplication

### Anti-Aliasing

- **FXAA** - Fast Approximate Anti-Aliasing
- **SMAA** - Subpixel Morphological Anti-Aliasing
- **MSAA** - Multisample-style anti-aliasing
- **TAA** - Temporal Anti-Aliasing (motion-compensated)

### Display Options

- MG HUD (performance overlay)
- VSync toggle
- Adaptive sync
- Cursor capture
- Sharpness slider

## Building from Source

```bash
# Clone the repository
git clone https://github.com/Stallion77RepoOfficial/MetalGoose.git
cd MetalGoose

# Build with Xcode
xcodebuild -project MetalGoose.xcodeproj -scheme MetalGoose -configuration Release build

# Or open in Xcode
open MetalGoose.xcodeproj
```

The built app will be in `build/Release/MetalGoose.app`.

## License

MIT License - see [LICENSE](LICENSE) for details.
