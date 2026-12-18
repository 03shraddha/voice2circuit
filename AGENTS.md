# Agent notes for voice2circuit

voice2circuit turns a spoken circuit description into a schematic. A Node server proxies the browser to the OpenAI Realtime API. A Python process draws the schematic.

## Where to read

- [README](README.md): what the product does and what it needs.
- [CONTRIBUTING](.github/CONTRIBUTING.md): setup, scripts, how the pieces fit, configuration, how to extend.
- [Usage guide](docs/usage.md): the spoken workflow.
- [Component reference](docs/components.md): every component type the renderer accepts.
- [Changelog](docs/changelog.md): what changed and when.

## Rules for changes

- Run `npm test` before you finish.
- Add a component type in three places: `ELEMENT_MAP` in `python/renderer.py`, `ComponentTypeEnum` in `src/circuit-schema.js`, and the system prompt in `src/circuit-tools.js`. Then update `docs/components.md`.
- Keep the README free of commands. Commands go in CONTRIBUTING.
- Never commit `.env` or a key. The settings file lives outside the repository.
- Do not call the OpenAI API in tests. Use `POST /api/inject` to draw a circuit without voice.
