# blECSd API Surface Reference

## Tier 1: Top-Level Exports (`'blecsd'`)

### ECS Core
- `createWorld()`, `destroyWorld(world)`
- `addEntity(world)`, `removeEntity(world, eid)`
- `addComponent(world, eid, Component)`, `hasComponent(world, Component, eid)`
- Types: `Entity`, `World`, `System`

### App Helpers (DX) — New in v0.7.0
- `createApp(options?)` — Full application bootstrap (world + pipeline + input + shutdown)
- `createRenderPipeline(stream, options?)` — Wire render pipeline manually
- `onShutdown(world, options?)` — Register SIGINT/SIGTERM handlers
- `renderToString(world, cols, rows)` — Render frame to string
- Types: `App`, `AppOptions`, `RenderPipeline`, `RenderPipelineOptions`, `ShutdownOptions`

### Entity Factories
- `createScreenEntity(world, config)` — Root screen entity
- `createBoxEntity(world, config)` — Box/container (supports `title` option as of v0.7.0)
- `createTextEntity(world, config)` — Text display
- `createButtonEntity(world, config)` — Button
- `createCheckboxEntity(world, config)` — Checkbox
- `createInputEntity(world, config)` — Text input
- `createSelectEntity(world, config)` — Dropdown select
- `createListEntity(world, config)` — List

### Systems
- `inputSystem(world)` — Process keyboard/mouse
- `layoutSystem(world)` — Calculate layout
- `renderSystem(world)` — Render to buffer
- `outputSystem(world)` — Write buffer to terminal
- `animationSystem(world)` — Update animations
- `focusSystem(world)` — Manage focus
- `cleanup()`, `clearScreen()`

### Component Helpers
- `getText(world, eid)`, `setText(world, eid, text)`
- `getPosition(world, eid)`, `setPosition(world, eid, x, y)`
- `getDimensions(world, eid)`, `setDimensions(world, eid, w, h)`
- `setZIndex(world, eid, z)`, `getZIndex(world, eid)`, `normalizeZIndices(world)`
- `toggle(world, eid)` — Toggle visibility
- `scrollByLines(world, eid, delta)`, `scrollToTop/Bottom/Line(world, eid, ...)`
- `focusNext(world)`, `focusPrev(world)`
- `prepend(world, parentEid, childEid)`
- `hitTest(world, x, y)`
- `Position`, `Velocity`, `getVelocity(world, eid)`, `setVelocity(world, eid, vx, vy)`

### Terminal I/O
- `enableInput/disableInput(world)`, `enableKeys/disableKeys(world)`, `enableMouse/disableMouse(world)`
- `stripAnsi(str)`, `createDoubleBuffer(w, h)`, `getBackBuffer(db)`
- `getCell(buf, x, y)`, `setCell(buf, x, y, cell)`, `clearBuffer(buf)`, `fillRect(...)`
- `createDirtyTracker(cols, rows)` — Dirty tracking for render pipeline
- `LogLevel`, `parseKeyBuffer(buf)`, `isMouseBuffer(buf)`, `parseMouseSequence(buf)`
- Types: `KeyEvent`, `CellBuffer`, `Cell`, `KeyHandler`, `MouseHandler`, `TerminalCapabilities`, `CursorShape`

### Schemas
- `BoxConfigSchema`, `PositionValueSchema`, `TextConfigSchema`

### Utilities
- `renderText(text, options)`, `wrapText(text, width)`
- `getLine(rope, n)`, `getLines(rope)`, `getStats(rope)`
- `createCellBuffer(w, h)`

### Types
- `DimensionValue`, `BoxConfig`, `CleanupCallback`, `HitTestResult`, `PositionValue`, `TextConfig`, `Unsubscribe`, `DirtyRect`

---

## Component Namespaces (`blecsd/components`)

Each is a frozen object of pure functions. 44 namespaces total:

| Namespace | Purpose | Key Functions |
|-----------|---------|---------------|
| `accessibility` | ARIA-like roles, labels, announcements | `setRole`, `setLabel`, `announce` |
| `animation` | Animation state | `set`, `get` |
| `behavior` | AI/movement behaviors | `set`, `get` |
| `border` | Border style | `set`, `get`, `hasBorder` |
| `button` | Button state | `set`, `get` |
| `camera` | Camera viewport | `set`, `get`, `setTarget` |
| `checkbox` | Checkbox state | `set`, `get` |
| `collision` | Hit detection | `set`, `get`, `isEnabled` |
| `content` | Text content | `set`, `get`, `setText`, `getText` |
| `dimensions` | width, height | `set`, `get` |
| `focus` | Focus management | `setFocusable`, `isFocused` |
| `form` | Form state | `set`, `get` |
| `health` | Entity health/HP | `set`, `get`, `damage`, `heal` |
| `hierarchy` | Parent-child tree | `setParent`, `getParent`, `getChildren`, `prepend` |
| `interactive` | Click/hover | `set`, `isInteractive` |
| `label` | Text labels | `set`, `get` |
| `list` | List state | `set`, `get` |
| `padding` | Inner padding | `set`, `get` |
| `particle` | Particle emitter | `set`, `get` |
| `position` | x, y, z coordinates | `set`, `get`, `setZIndex`, `getZIndex`, `moveBy` |
| `progressBar` | Progress indicator | `set`, `get` |
| `radio` | Radio button | `set`, `get` |
| `renderable` | Visibility, style | `toggle`, `setVisible`, `isVisible` |
| `screenComponent` | Screen properties | `set`, `get` |
| `scroll` | Scroll state | `set`, `get`, `scrollBy` |
| `select` | Select/dropdown | `set`, `get` |
| `shadow` | Shadow effects | `set`, `get` |
| `slider` | Slider state | `set`, `get` |
| `spinner` | Spinner state | `set`, `get` |
| `sprite` | Sprite data | `set`, `get`, `setFrame` |
| `stateMachine` | FSM state | `set`, `get`, `transition` |
| `table` | Table data | `set`, `get` |
| `textInput` | Text input state | `set`, `get` |
| `tilemap` | Tile grid data | `set`, `get` |
| `timer` | Countdown/stopwatch | `set`, `get`, `start`, `stop` |
| `userData` | Custom data store | `set`, `get` |
| `velocity` | Movement speed | `set`, `get` |

---

## Widget Namespaces (`blecsd/widgets`)

63 widget namespaces. All follow `createXxx(world, config)` → entity ID pattern:

| Namespace | Purpose | Factory |
|-----------|---------|---------|
| `accordion` | Collapsible sections | `createAccordion` |
| `ansiImage` | ANSI-rendered image display | `createANSIImage` |
| `autocomplete` | Autocomplete input | `createAutocomplete` |
| `barChart` | Bar chart | `createBarChart` |
| `bigText` | Large ASCII text | `createBigText` |
| `box` | Container with border, padding | `createBox` |
| `buttonWidget` | Clickable button | `createButton` |
| `calendar` | Date picker calendar | `createCalendar` |
| `canvas` | Drawing canvas | `createCanvas` |
| `chartUtils` | Shared chart utilities | — |
| `checkboxWidget` | Toggle checkbox | `createCheckbox` |
| `collapsible` | Collapsible panel | `createCollapsible` |
| `commandPalette` | Command palette (Ctrl+P) | `createCommandPalette` |
| `contentManipulation` | Content manipulation helpers | — |
| `contextMenu` | Right-click menu | `createContextMenu` |
| `devTools` | ECS inspector | `createDevTools` |
| `fileManager` | File browser | `createFileManager` |
| `flexbox` | Flex layout | `createFlexContainer` |
| `fonts` | Font management | — |
| `footer` | Footer bar | `createFooter` |
| `formWidget` | Form with fields | `createForm` |
| `gauge` | Gauge/meter | `createGauge` |
| `grid` | Grid layout | `createGrid` |
| `header` | Header bar | `createHeader` |
| `hoverText` | Hover tooltip | `createHoverText` |
| `image` | Image display (overlay/inline) | `createImage` |
| `layoutWidget` | Layout helpers | — |
| `line` | Horizontal/vertical line | `createLine` |
| `lineChart` | Line chart | `createLineChart` |
| `listbar` | List bar | `createListbar` |
| `listTable` | Tabular list | `createListTable` |
| `listWidget` | Selectable list | `createList` |
| `loading` | Loading spinner | `createLoading` |
| `log` | Log output | `createLog` |
| `message` | Status message | `showInfo/showError/showWarning/showSuccess` |
| `modal` | Modal dialog | `createModal` |
| `multiSelect` | Multi-select with checkboxes | `createMultiSelect` |
| `overlayImage` | Overlay image (graphics protocol) | `createOverlayImage` |
| `panel` | Titled panel | `createPanel` |
| `progressBarWidget` | Progress bar | `createProgressBar` |
| `promptWidget` | Prompt dialog | `createPrompt` |
| `question` | Question dialog | `createQuestion` |
| `radioWidget` | Radio button group | `createRadioGroup` |
| `registry` | Widget registry | — |
| `scrollableBox` | Scrollable container | `createScrollableBox` |
| `scrollableText` | Scrollable text | `createScrollableText` |
| `searchableList` | List with inline filter | `createSearchableList` |
| `searchOverlay` | Search overlay (regex/plain) | `createSearchOverlay` |
| `sparkline` | Inline chart | `createSparkline` |
| `splitPane` | Resizable split view | `createSplitPane` |
| `streamingText` | Streaming text display | `createStreamingText` |
| `switchWidget` | Toggle switch | `createSwitch` |
| `tableWidget` | Data table | `createTable` |
| `tabs` | Tab container | `createTabs` |
| `terminalWidget` | Embedded terminal | `createTerminal` |
| `text` | Static text display | `createText` |
| `timerWidget` | Timer/stopwatch | `createTimer` |
| `toast` | Toast notifications | `showInfoToast/showErrorToast/...` |
| `tree` | Tree view | `createTree` |
| `virtualizedList` | Performant large list | `createVirtualizedList` |

---

## Systems (`blecsd/systems`)

| System | Purpose | Phase |
|--------|---------|-------|
| `inputSystem` | Process keyboard/mouse events | INPUT |
| `focusSystem` | Tab navigation, focus management | INPUT |
| `animationSystem` | Tweens, springs, easing | ANIMATION |
| `layoutSystem` | Position/size calculation | LAYOUT |
| `renderSystem` | Write entities to screen buffer | RENDER |
| `outputSystem` | Flush buffer to terminal | POST_RENDER |
| `collisionSystem` | AABB collision detection | UPDATE |
| `cameraSystem` | Camera viewport tracking | UPDATE |
| `particleSystem` | Particle emitter/updater | ANIMATION |
| `createBehaviorSystem` | AI/movement behaviors (factory) | UPDATE |
| `sceneGraphSystem` | Transform hierarchy | EARLY_UPDATE |
| `stateMachineSystem` | FSM transitions | UPDATE |
| `smoothScrollSystem` | Momentum scrolling | ANIMATION |
| `gameLoopSystem` | Fixed timestep physics | UPDATE |
| `workerPoolSystem` | Web worker management | UPDATE |
| `constraintLayout` | Constraint-based layout | LAYOUT |
| `frameBudgetSystem` | Frame time monitoring | POST_RENDER |
| `dragSystem` | Drag-and-drop | UPDATE |
| `movementSystem` | Entity movement | UPDATE |
| `panelMovementSystem` | Panel dragging | UPDATE |
| `spatialHashSystem` | Spatial hash for collision | UPDATE |
| `tilemapRenderSystem` | Tilemap rendering | RENDER |
| `virtualizedRenderSystem` | Virtualized content rendering | RENDER |
| `visibilityCullingSystem` | Off-screen culling | RENDER |
| `springSystem` | Spring physics animations | ANIMATION |
| `createReactiveSystem` | Reactive data binding | varies |

---

## Other Subpath Modules

| Module | Key Exports |
|--------|-------------|
| `blecsd/core` | `createWorld`, `addEntity`, `addComponent`, `hasComponent`, `removeEntity`, `destroyWorld`, `createScheduler`, `PhaseType`, `createGameLoop`, entity factories, event bus, serialization, scenes, key bindings, key lock, lazy init, input actions, input state, hit test |
| `blecsd/schemas` | Zod schemas for all config objects |
| `blecsd/style` | Style module for CSS-like stylesheets |
| `blecsd/debug` | `enableDebugOverlay`, memory profiler, debug overlay |
| `blecsd/errors` | `ok`, `err`, `isOk`, `isErr`, `map`, Result types |
| `blecsd/input` | `queueKeyEvent`, `createViState`, `createViConfig`, `processViKey` (vi mode), input event buffer |
| `blecsd/text` | Text processing utilities |
| `blecsd/testing` | Snapshot testing, visual diff, test helpers |
| `blecsd/widgets/bigText` | Big text widget with fonts |
| `blecsd/widgets/fonts` | Font definitions |
