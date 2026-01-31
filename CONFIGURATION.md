# Pole-Cloud Configuration Guide

## Quick Start

1. Add images to `assets/` folder (supports PNG, JPG, JPEG, GIF, BMP, WEBP)
2. Edit parameters in `src/index.html` (lines 45-56)
3. Run: `npm start`

## Configuration Parameters

All parameters are located at the top of `src/index.html` in the `PARAMS` object:

```javascript
const PARAMS = {
  gravityStrength: 0.5,      // How fast particles fall (0.1 - 5.0)
  shredVariance: 1.5,        // Spread between light/heavy particles (0.1 - 3.0)
  accumulationTime: 2.0,     // Time particles rest at bottom (seconds)
  particleSize: 2.0,         // Visual size of each point (0.5 - 10.0)
  accumulationSize: 5.0,     // Particle size when accumulated at bottom (0.5 - 20.0)
  staticTime: 1.5,           // Time image stays static at top (seconds)
  dissolveTime: 14.0,        // Time for particles to fall (seconds)
  resetTime: 1.0             // Time for fade out (seconds)
};
```

### Parameter Details

**gravityStrength** (default: 2.5)
- Controls how fast particles fall
- Higher = faster falling
- Range: 0.1 (very slow) to 5.0 (very fast)

**shredVariance** (default: 1.5)
- Controls the "shredding" effect
- Higher = more variation between heavy/light particles
- Range: 0.1 (uniform fall) to 3.0 (extreme shredding)

**accumulationTime** (default: 2.0)
- How long particles rest at the bottom before fading
- In seconds

**particleSize** (default: 2.0)
- Visual size of each particle point during falling
- Adjust based on projector resolution and distance
- Range: 0.5 (tiny) to 10.0 (large)

**accumulationSize** (default: 5.0)
- Visual size of particles when accumulated at the bottom
- Makes the accumulation more visible and prominent
- Automatically applied during ACCUMULATE and RESET states
- Range: 0.5 (tiny) to 20.0 (very large)

**staticTime** (default: 1.5)
- How long the image stays fully formed at the top
- In seconds

**dissolveTime** (default: 14.0)
- Duration of the falling/dissolve animation
- Should be long enough for particles to reach the bottom
- Longer times create slower, more dramatic falls
- In seconds

**resetTime** (default: 1.0)
- Duration of the fade-out before next image loads
- In seconds

## Resolution Configuration

For extreme vertical aspect ratios (telephone poles), adjust the `RESOLUTION_CONFIG`:

```javascript
const RESOLUTION_CONFIG = {
  width: 1080,   // Virtual canvas width
  height: 3840,  // Virtual canvas height
  aspectRatio: 1080 / 3840
};
```

Match these values to your physical projection surface dimensions.

## Physics Details

Each particle has a randomized mass (0.5 - 1.5) that affects its fall rate:

```
y_position = y_initial - (gravity × mass × gravityStrength × shredVariance × time)
```

This creates the "shredding" effect where heavier particles fall faster.

## Troubleshooting

**Particles falling too fast/slow:**
- Adjust `gravityStrength` (lower = slower, higher = faster)

**Not enough "shredding" effect:**
- Increase `shredVariance` (creates more variation between particles)

**Particles not reaching bottom in time:**
- Increase `dissolveTime` to give more time for falling

**Particles too small/large:**
- Adjust `particleSize` for falling particles
- Adjust `accumulationSize` for accumulated particles at bottom

**Accumulation not visible enough:**
- Increase `accumulationSize` to make the pile at the bottom more prominent

**Images cycling too fast/slow:**
- Adjust `staticTime`, `dissolveTime`, `accumulationTime`, and `resetTime`
- Total cycle time = staticTime + dissolveTime + accumulationTime + resetTime

## Console Logging

The app logs useful information to the DevTools console:
- Images found in assets folder
- Current state transitions (STATIC → DISSOLVE → ACCUMULATE → RESET)
- Any errors loading images

Open DevTools (F12) to monitor the application.

