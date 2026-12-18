---
name: silt
description: Use when the user asks to design, mock up, or edit something on their Silt canvas, or to export a frame from it.
---

# Silt

Silt is a design canvas for Mac that works on real code. These tools act on the canvas the user has open in the Silt app.

- Silt must be open on the user's Mac and signed in. If a call says Silt isn't open, ask the user to open it and try again.
- Start with `list_canvases`, then `use_canvas` to pick the canvas to work on. `use_canvas` also brings that canvas into view in Silt.
- Build and edit frames with the canvas tools; read each tool's description before the first call.
- Use `export_image` to show the user what you made.
- Change only what the user asked for. Don't delete frames you didn't create unless asked.
