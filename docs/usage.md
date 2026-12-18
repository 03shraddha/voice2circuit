# Using voice2circuit

This guide covers the spoken workflow. The [README](../README.md) says what the product is, and [CONTRIBUTING](../.github/CONTRIBUTING.md) says how to start it.

1. Click **Start listening**
2. Describe your circuit naturally:
   - *"Voltage divider with 10k and 22k from 5V"*
   - *"Add a 100nF bypass cap from VCC to ground"*
   - *"Change R1 to 47k"*
3. GPT-4o interprets the speech, generates a drawing spec, Schemdraw renders it
4. Click **Export SVG** to save the schematic

## The two kinds of request

| Request | Tool used | Example |
|---|---|---|
| A new circuit, or a redesign | `circuit_overwrite` | "Voltage divider with 10k and 22k from 5V" |
| A targeted change | `circuit_modify` | "Change R1 to 47k" |

The component types the renderer draws are in the [component reference](components.md).
