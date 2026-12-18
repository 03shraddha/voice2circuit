<h1 align="center">🎙️ voice2circuit</h1>

<p align="center"><b>Speak a circuit description → instant schematic diagram.</b></p>

<p align="center"><img src="assets/readme/hero.png" width="900" alt="The voice2circuit workbench, waiting for a circuit description"></p>

<p align="center"><a href="https://github.com/03shraddha/voice2circuit"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/voice2circuit?logo=github&label=stars"></a> <a href="https://platform.openai.com"><img alt="works with OpenAI" src="https://img.shields.io/badge/works_with-OpenAI-1e1b4b"></a></p>

## Features

voice2circuit renders a clean schematic in seconds, live in the browser.

<p align="center">⚡<br><b>Schematic in seconds</b><br>Say the circuit, and the diagram appears while you talk.</p>

<p align="center">🗣️<br><b>Speak it naturally</b><br>"Connect a 10k resistor from VCC to the base of an NPN transistor, emitter goes to ground through a 1k resistor, collector drives an LED"</p>

<p align="center">✏️<br><b>Edit by talking</b><br>"Add a 100nF bypass cap from VCC to ground", or "Change R1 to 47k", and the drawing updates in place.</p>

<p align="center">💾<br><b>Keep the result</b><br>Export the schematic when it looks right.</p>

## How it is built

Uses the **GPT-4o Realtime API** for voice understanding and tool calling, and **Schemdraw** (Python) to render IEEE-style schematics as SVG.

```
Browser mic → PCM16 → WebSocket
  → Express server (proxy)
  → GPT-4o Realtime API (server VAD + tool calls)
  ← circuit_overwrite / circuit_modify tool call
  → Python Schemdraw sidecar → SVG
  → WebSocket → browser renders diagram
```

GPT-4o Realtime handles both transcription and circuit understanding in one WebSocket session, with no separate transcription step. Server VAD detects end of speech automatically.

Two tools keep the LLM output surface minimal:
- **`circuit_overwrite`**: full new schematic (new circuit or redesign)
- **`circuit_modify`**: targeted changes (add component, change value, remove branch)

## Supported components

| Type | Description |
|---|---|
| `resistor` | Resistor |
| `capacitor` | Capacitor |
| `inductor` | Inductor |
| `npn_bjt` / `pnp_bjt` | Bipolar junction transistors |
| `nmos` / `pmos` | MOSFETs |
| `diode` / `led` / `zener` | Diodes |
| `opamp` | Operational amplifier |
| `voltage_source` / `current_source` / `battery` | Sources |
| `ground` / `vcc` | Power rails |
| `wire` / `line` / `dot` | Wiring and junctions |

## Fit

Use it when:

- You want to sketch a circuit by describing it aloud.
- You want an IEEE-style schematic you can export.

Look elsewhere when:

- You need a KiCad netlist, because the renderer does not write one yet.
- You cannot use an OpenAI API key.

You need Node.js 18 or newer and Python 3.8 or newer, because the server runs on Node and the drawing runs on Python. You need an OpenAI API key with Realtime API access, because the speech and the circuit logic run there. To install, clone the repository, add the two sets of dependencies and your key, then start it: [CONTRIBUTING](.github/CONTRIBUTING.md) lists every command.

## Security and limits

One credential: an OpenAI API key with Realtime API access. The local server holds it and sends it in the request header of its connection to OpenAI, so the browser never sees it.

- ❌ sends your audio anywhere except OpenAI. The microphone audio goes through your local server to the OpenAI Realtime API.
- ❌ updates itself
- ❌ sends telemetry

By default the server listens on port 3000. Set `PORT` to change it.
