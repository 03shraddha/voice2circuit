# Contributing to voice2circuit

## Prerequisites

- **Node.js** ≥ 18
- **Python** ≥ 3.8
- **OpenAI API key** with Realtime API access (`gpt-4o-realtime-preview`)

## Setup

```bash
# 1. Install Python dependencies
pip3 install schemdraw matplotlib

# 2. Install Node dependencies
npm install

# 3. Set your OpenAI API key
cp .env.example .env
# Edit .env and add: OPENAI_API_KEY=sk-...

# 4. Run
npm start
```

The browser opens automatically at `http://localhost:3000`.

## Scripts

| Script | What it runs |
|---|---|
| `npm start` | `node src/cli.js` |
| `npm run setup` | `pip3 install schemdraw matplotlib && npm install` |
| `npm test` | `vitest run`, with the tests in `src/__tests__` |

## How it works

The [README](../README.md#how-it-is-built) has the pipeline and the two tools.

## How the pieces fit

A request starts in the browser, which captures the microphone and sends audio to the local server. The server forwards it to OpenAI and waits for a tool call. When the call arrives, the server checks it, updates the current circuit, and hands the circuit to a Python process. The process returns an SVG, and the server sends it to the browser. The server then reports the result back to OpenAI, so the next spoken change starts from the current drawing.

| Piece | File | Job |
|---|---|---|
| Entry point | `src/cli.js` | Starts the server and opens the browser |
| Orchestrator | `src/server.js` | Connects the browser, OpenAI and the renderer. Also serves `POST /api/inject`, which draws a circuit from JSON without voice |
| OpenAI client | `src/realtime-session.js` | Holds the Realtime API session and emits its events |
| Tools and prompt | `src/circuit-tools.js` | Defines the two tools and the system prompt |
| Validation | `src/circuit-schema.js` | Zod schemas for every circuit and every change |
| State | `src/circuit-state.js` | Applies `circuit_modify` operations to the current circuit |
| Renderer bridge | `src/schemdraw-sidecar.js` | Runs the Python process and returns its SVG |
| Renderer | `python/renderer.py` | Reads a circuit as JSON on stdin and writes the SVG as JSON on stdout |
| Settings | `src/settings-store.js` | Reads the API key from the environment or the settings file |
| Browser app | `public/app.js`, `public/index.html` | Captures audio, talks to the server, shows the SVG |

## Project structure

```
voice2circuit/
├── src/
│   ├── cli.js                # Entry point — starts server, opens browser
│   ├── server.js             # Express + WebSocket orchestrator
│   ├── realtime-session.js   # GPT-4o Realtime API client
│   ├── circuit-tools.js      # Tool definitions + system prompt
│   ├── circuit-schema.js     # Zod validation schemas
│   ├── circuit-state.js      # Apply circuit_modify operations
│   ├── schemdraw-sidecar.js  # Python subprocess manager
│   └── settings-store.js     # API key / config persistence
├── python/
│   └── renderer.py           # Schemdraw renderer (stdin JSON → stdout SVG)
├── public/
│   ├── index.html            # App shell
│   └── app.js                # Audio capture, WebSocket, SVG display
└── .env.example
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `OPENAI_API_KEY` | None | Required. OpenAI API key. |
| `PORT` | `3000` | HTTP port for the local server. |

Settings can also be stored in `~/.config/voice2circuit/settings.json`.

## Extending

**Add a new component type:** Add it to `ELEMENT_MAP` in `python/renderer.py` and `ComponentTypeEnum` in `src/circuit-schema.js`. Update the system prompt in `src/circuit-tools.js`.

**KiCad netlist export:** The Python renderer can be extended to also output a KiCad `.net` file from the drawing spec. The component IDs and connections are already structured for this.

**Different LLM:** Swap `realtime-session.js` to use another Realtime-capable provider. The tool schemas and server orchestration remain unchanged.

## More

The [usage guide](../docs/usage.md), the [component reference](../docs/components.md) and the [changelog](../docs/changelog.md) sit in `docs`. The [README](../README.md) holds the overview.
