# Pole-Cloud

High-resolution, physics-based pointcloud system for projection mapping onto telephone poles.

## Overview

Pole-Cloud converts static PNG images into dynamic particle systems that "shred" down a vertical surface with physics-based gravity. Each particle has individual mass, creating a realistic tearing effect as the image dissolves.

## Features

- **Image Sampling Engine**: Converts transparent PNGs into particles based on alpha channel
- **Physics-Based Shredding**: Each particle has unique mass for realistic falling behavior
- **State Machine**: Automatic cycling through STATIC → DISSOLVE → ACCUMULATE → RESET
- **Image Queue**: Automatically cycles through multiple images (1.png, 2.png, 3.png)
- **Real-time Controls**: Adjust gravity, shred variance, timing, and particle size on the fly
- **Extreme Aspect Ratio Support**: Configured for vertical telephone pole proportions (1080x3840)

## Setup

1. Install dependencies:
```bash
npm install
```

2. Add your images to the `assets/` folder:
   - Supported formats: PNG, JPG, JPEG, GIF, BMP, WEBP
   - Images are loaded alphabetically (e.g., 1.jpg, 2.png, 3.jpg)
   - Use transparent PNGs for best results with alpha channel
   - For JPG/non-transparent formats, particles are created for all pixels

3. Run the application:
```bash
npm start
```

## Controls

The control panel in the top-left allows real-time adjustment of:

- **Gravity Strength**: How fast particles fall (0.1 - 3.0)
- **Shred Variance**: Spread between light and heavy particles (0.1 - 2.0)
- **Accumulation Time**: How long particles sit at the bottom (0.5 - 5.0 seconds)
- **Particle Size**: Visual size of each point (0.5 - 10.0)

## Configuration

Edit the `RESOLUTION_CONFIG` in `src/index.html` to match your projection surface:

```javascript
const RESOLUTION_CONFIG = {
  width: 1080,   // Virtual canvas width
  height: 3840,  // Virtual canvas height (extreme vertical for pole)
  aspectRatio: 1080 / 3840
};
```

## State Machine

1. **STATIC**: Image appears fully formed at the top (1 second)
2. **DISSOLVE**: Particles fall with mass-based physics (3 seconds)
3. **ACCUMULATE**: Particles rest at the bottom (2 seconds, adjustable)
4. **RESET**: Fade out and load next image (1 second)

## Physics

Each particle follows the formula:

```
y_i(t) = y_initial - (g × m_i × t)
```

Where:
- `g` = gravity constant × Gravity Strength parameter
- `m_i` = individual particle mass (randomized 0.5 - 1.5)
- `t` = time elapsed

This creates the "shredding" effect where heavier particles fall faster than lighter ones.

## Technical Stack

- **Electron**: Desktop application framework
- **Three.js**: WebGL rendering engine
- **BufferGeometry**: High-performance particle system (supports 100k+ particles)
- **Canvas2D**: Image sampling bridge

## Future Integration

The application is designed for Spout/Syphon integration with MadMapper for projection mapping. The Electron window can be captured directly by mapping software.

