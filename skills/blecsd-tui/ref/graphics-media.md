# Graphics & Media Reference

## Unified Graphics Backend (v0.5.0+)

Auto-detect and use the best terminal graphics protocol:

```typescript
import {
  createAutoGraphicsManager,
  createGraphicsManager,
  registerBackend,
  detectGraphicsSupport,
  selectBackend,
  refreshBackend,
} from 'blecsd/terminal';  // or 'blecsd/systems' depending on module
```

### Auto-Detection

```typescript
const gm = createAutoGraphicsManager();
// Detects: Kitty > iTerm2 > Sixel > ANSI > Braille > ASCII
```

### Manual Backend Management

```typescript
const gm = createGraphicsManager();
registerBackend(gm, kittyBackend);
registerBackend(gm, sixelBackend);
registerBackend(gm, brailleBackend);
selectBackend(gm, 'kitty'); // or let it auto-select
```

### Backend Constants

- `KITTY_BACKEND_NAME`, `ITERM2_BACKEND_NAME`, `SIXEL_BACKEND_NAME`, `ANSI_BACKEND_NAME`, `BRAILLE_BACKEND_NAME`

### Protocol Constants

- `APC_PREFIX`, `KITTY_ST`, `OSC_1337_PREFIX`, `DCS_START`, `SIXEL_ST`

### Schemas (Zod)

- `GraphicsCapabilitiesSchema`, `GraphicsManagerConfigSchema`, `ImageDataSchema`, `GraphicsRenderOptionsSchema`, `GraphicsDetectionResultSchema`

---

## Braille Canvas (Vector Graphics Primitives)

Create a braille dot-coordinate drawing surface (2x4 dots per cell):

```typescript
import {
  createBrailleCanvas,
  drawBrailleLine, drawBrailleRect, fillBrailleRect,
  drawBrailleCircle, fillBrailleCircle,
  drawBrailleArc, drawBrailleBezier, drawBrailleEllipse,
  setDot, clearDot, getDot, setCellColor, dotToCell, cellToDot,
  brailleCanvasToString, brailleCanvasToCells,
} from 'blecsd/terminal';  // exact subpath may vary

const canvas = createBrailleCanvas(80, 48); // width x height in dot coordinates
drawBrailleLine(canvas, 0, 0, 79, 47);
drawBrailleCircle(canvas, 40, 24, 15);
fillBrailleRect(canvas, 10, 10, 30, 20);
const output = brailleCanvasToString(canvas);
```

---

## Vector-to-Pixel Bridge

Render braille canvas through the best available graphics backend:

```typescript
import { renderVector, canvasToPixelBitmap, hasPixelBackend } from 'blecsd/terminal';

// Renders BrailleCanvas through best backend (pixel or braille fallback)
renderVector(graphicsManager, brailleCanvas, { x: 0, y: 0 });

// Convert vector drawings to RGBA pixel bitmap for Kitty/iTerm2/Sixel
const bitmap = canvasToPixelBitmap(brailleCanvas, width, height);

// Check if a pixel-capable backend is active
if (hasPixelBackend(graphicsManager)) { /* use pixel rendering */ }
```

---

## Image Widget Enhancements

### Overlay Mode with GraphicsManager

```typescript
import { createImage, setGraphicsManager } from 'blecsd/widgets';

const img = createImage(world, {
  type: 'overlay',           // Use graphics protocol overlay
  graphicsManager: gm,       // Auto-detected manager
});

// Dynamically assign graphics manager
setGraphicsManager(img, gm);
```

### ANSIImage and OverlayImage Widgets (v0.7.0)

```typescript
import { ansiImage, overlayImage } from 'blecsd/widgets';

// ANSI-rendered image (works in all terminals)
const ai = ansiImage.createANSIImage(world, config);

// Overlay image (uses Kitty/iTerm2/Sixel protocol)
const oi = overlayImage.createOverlayImage(world, config);
```

### Aspect Ratio & Animation

```typescript
import { calculateAspectRatioDimensions, setAnimatedImage, startAnimation, stopAnimation, setFrame } from 'blecsd/widgets';

const { width, height } = calculateAspectRatioDimensions(srcW, srcH, targetW, targetH);

setAnimatedImage(eid, gifFrames);
startAnimation(eid);
stopAnimation(eid);
setFrame(eid, 3);
```

### Cache Management

```typescript
import { clearImageCache, clearAllImageCaches } from 'blecsd/widgets';

clearImageCache(eid);
clearAllImageCaches();
```

---

## Chart Rendering

### Braille Gauge Mode

```typescript
import { gauge } from 'blecsd/widgets';

const g = gauge.createGauge(world, {
  renderMode: 'braille',  // 4x vertical resolution
  gradientStart: '#00ff00',
  gradientEnd: '#ff0000',
});
```

### Chart Utilities

- `brailleFillPattern()` — Fill pattern for braille charts
- `renderBrailleBar()` — Single braille bar
- `renderBrailleGradientBar()` — Gradient-colored braille bar

---

## Spring Physics Animation System

```typescript
import { springSystem } from 'blecsd/systems';

// Presets: bouncy, smooth, snappy
// Config: stiffness, damping, precision
```

Smooth spring-based animations for UI transitions.

---

## Constraint Layout System

```typescript
import { constraintLayout } from 'blecsd/systems';

// Constraint types: fixed, percentage, min, max, ratio
// Functions: layoutHorizontal, layoutVertical
```

---

## Accessibility Foundation

```typescript
import { accessibility } from 'blecsd/components';

// ARIA-like roles: button, checkbox, list, textbox, dialog, menu, tree
accessibility.setRole(world, eid, 'button');
accessibility.setLabel(world, eid, 'Submit');
accessibility.announce('Item selected'); // screen reader notification
```

---

## CSS-like Stylesheet System (`blecsd/style`)

Declarative style rules with selectors by widget tag, class, and entity ID:

```typescript
import { ... } from 'blecsd/style';

// CSS-like specificity cascading with Zod validation
```

---

## Plugin/Module System

Extensible architecture for bundling components, systems, and lifecycle hooks into reusable modules with dependency resolution and priority ordering.

---

## Render Backend Abstraction

Pluggable `RenderBackend` interface with auto-detection:

- **AnsiBackend** — Standard ANSI escape sequences with optimized cursor movement
- **KittyBackend** — Kitty graphics protocol with synchronized output and image encoding
