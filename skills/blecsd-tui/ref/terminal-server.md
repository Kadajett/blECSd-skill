# Terminal & Server Reference

## Terminal Control Functions

All available from `blecsd/terminal` or `blecsd`:

### Cursor & Screen
- `cursorHome()` — Move cursor to 0,0
- `clearScreen()` — Clear terminal
- `enterAlternateScreen()` / `leaveAlternateScreen()` — Alternate buffer
- `hideCursor()` / `showCursor()` — Cursor visibility
- `moveTo(x, y)` — Move cursor to absolute position (0-indexed)
- `saveCursorPosition()` / `restoreCursorPosition()` — DEC cursor save/restore
- `setCursorShape(shape)` — Set cursor to `'block'`, `'underline'`, or `'bar'`
- `bell()` — Ring terminal bell
- `setWindowTitle(title)` — Set terminal window title via OSC 2
- `writeRaw(data)` — Write raw data to output

### Mouse Tracking
- `enableMouseTracking(mode)` — Enable with `'normal'`, `'button'`, or `'any'` modes
- `disableMouseTracking()` — Disable all mouse tracking

### Output Modes
- `beginSyncOutput()` / `endSyncOutput()` — Synchronized output (DEC 2026) for flicker-free rendering
- `enableBracketedPasteMode()` / `disableBracketedPasteMode()` — Bracketed paste
- `enableFocusReporting()` / `disableFocusReporting()` — Terminal focus events
- `setOutputStream(stream)` — Set output target
- `setOutputBuffer(db)` — Set output double buffer
- `setRenderBuffer(tracker, backBuffer)` — Set render buffer

### Input Parsing
- `createProgram(config?)` — Create terminal program for input handling
- `parseKeyBuffer(buf)` — Parse raw key buffer to KeyEvent
- `isMouseBuffer(buf)` / `parseMouseSequence(buf)` — Mouse input parsing
- `createInputHandler(config)` — Input stream handler

### Screen Buffers
- `createDoubleBuffer(w, h)` — Create double buffer for flicker-free output
- `getBackBuffer(db)` — Get back buffer reference
- `clearDirtyRegions(db)` — Clear tracked dirty regions
- `getCell(buf, x, y)` / `setCell(buf, x, y, cell)` — Cell operations
- `clearBuffer(buf)` / `fillRect(buf, x, y, w, h, cell)` — Buffer operations

### Colors
- `CSS_COLORS` — Named CSS colors map
- `matchColor(r, g, b)` / `matchColorCached(r, g, b)` — Find nearest 256-color
- `nameToColor(name)` — CSS color name to RGB

### Detection
- Terminal capability detection, color support probing

---

## Vi Mode (`blecsd/input`)

Vi-style navigation for scrollable elements:

```typescript
import { createViState, createViConfig, processViKey } from 'blecsd/input';

const state = createViState();
const config = createViConfig({ enabled: true, viewportHeight: 40 });

const [action, newState] = processViKey(keyEvent, state, config);
// action.type: 'scroll' | 'jump' | 'page' | 'search' | 'searchNext' | 'enterSearch' | 'exitSearch' | 'searchInput' | 'none'
```

**Modes:** `'normal'` | `'search'` | `'command'`

**Key bindings (normal mode):**
- `j/k` — Scroll down/up
- `h/l` — Scroll left/right
- `gg/G` — Jump to top/bottom
- `H/M/L` — Jump to high/middle/low of viewport
- `Ctrl+d/Ctrl+u` — Half page down/up
- `Ctrl+f/Ctrl+b` — Full page down/up
- `/` — Enter search mode (forward)
- `?` — Enter search mode (backward)
- `n/N` — Next/prev search match

---

## Process Utilities (`blecsd/terminal`)

Spawn processes with automatic terminal state management:

```typescript
import { spawn, exec, execSync, readEditor, getDefaultEditor } from 'blecsd/terminal';

// Spawn child process (saves/restores terminal state)
spawn('vim', ['file.txt'], { stdio: 'inherit' });

// Execute command
const result = await exec('ls -la');

// Sync execution
const output = execSync('echo hello');

// Open external editor (respects $EDITOR)
const content = await readEditor({ initialContent: 'Edit me', suffix: '.md' });

// Get default editor
const editor = getDefaultEditor(); // $EDITOR or 'vi'
```

The `processUtils` namespace groups these:
```typescript
import { process as proc } from 'blecsd/terminal';
proc.spawn('ls', ['-la']);
```

---

## Server-Side (SSH, Telnet, WebSocket, TCP)

### Unified Server App

```typescript
import { createServerApp } from 'blecsd/terminal';

const app = createServerApp({
  mode: 'telnet',  // 'tcp' | 'telnet' | 'ssh'
  port: 2323,
  onSession: (session) => {
    writeToSession(session, 'Welcome!\r\n');
  },
});
```

### SSH Server

```typescript
import { createSSHServer, startSSHServer, stopSSHServer, getSSHClientCount } from 'blecsd/terminal';

const server = createSSHServer({
  port: 2222,
  hostKey: fs.readFileSync('/path/to/host_key'),
  authorizedKeys: [{ key: publicKeyData, username: 'admin' }],
  onSession: (session) => { /* StreamSession */ },
});

startSSHServer(server);
```

Features: public key auth, password auth, PTY support with window resize, multi-client.
Peer dependency: `ssh2`.

### Telnet Server

```typescript
import { createTelnetServer, startTelnetServer, stopTelnetServer } from 'blecsd/terminal';

const server = createTelnetServer({
  port: 2323,
  onSession: (session) => {
    writeToSession(session, 'Welcome!\r\n');
    session.onData((data) => console.log('Input:', data));
  },
});

startTelnetServer(server);
```

Protocol support: NAWS, TTYPE, SGA, ECHO.

### WebSocket Server (Browser Rendering)

```typescript
import { createWebServer, startWebServer, stopWebServer, webBroadcast } from 'blecsd/terminal';

const server = createWebServer({
  port: 8080,
  title: 'My Terminal App',
  authToken: 'secret',
});

startWebServer(server);
webBroadcast(server, '\x1b[2J\x1b[HHello from blECSd!');
```

### High-Level serveWeb

```typescript
import { serveWeb } from 'blecsd/terminal';

const { server, stop } = await serveWeb(world, {
  port: 8080,
  title: 'My Terminal App',
});
// Open http://localhost:8080 in browser
```

### Custom Streams

```typescript
import { createStreamSession, writeToSession, endSession } from 'blecsd/terminal';

const session = createStreamSession({
  input: readableStream,
  output: writableStream,
  cols: 80,
  rows: 24,
  onData: (data) => { /* handle input */ },
  onResize: (cols, rows) => { /* handle resize */ },
  onClose: () => { /* cleanup */ },
});

writeToSession(session, 'Hello!\r\n');
endSession(session);
```

---

## Terminal Cleanup

```typescript
import { cleanup, restoreTerminal } from 'blecsd';

// cleanup() disables ALL terminal modes on exit:
// - Mouse tracking
// - Bracketed paste
// - Focus reporting
// - Synchronized output
// - Kitty keyboard protocol
// - Alternate screen
// - Cursor visibility
// - Style reset
```

`OutputState` tracks: `mouseTracking`, `mouseMode`, `syncOutput`, `bracketedPaste`, `focusReporting`.
