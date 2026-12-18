<p><img src="assets/header.png" alt="Silt for Grok: design on your Silt canvas from Grok Bot and Grok Build" width="100%"></p>

# Silt for Grok

[Silt](https://silt.app) is a design canvas for Mac that works on your real code. This plugin lets Grok work on the canvas you have open: create and edit frames, bring in components from your codebase, and export images.

The plugin has no code of its own. It points Grok at Silt's hosted MCP server and adds a short skill.

## What you need

- The Silt Mac app, signed in and **open** while Grok works. Download it at https://silt.app.
- A connector key from Silt: **Settings → Agents → Add remote agent**.

## Setup

1. Open Silt and open or create a canvas.
2. In Silt, go to **Settings → Agents → Add remote agent**, name the connection, and copy its key.
3. In Grok Bot, go to **Connect apps → Add a custom connector → Remote HTTPS**, with
   - Server URL: `https://mcp.silt.app/mcp`
   - Header: `Authorization: Bearer <your key>`

In Grok Build, install this plugin and set `SILT_CONNECTOR_KEY` to the key.

Then try: "List my Silt canvases and add a pricing section to the one that's open." And: "Export that frame as an image."

<p>
  <img src="assets/grok-answer.png" alt="Grok Bot reporting the pricing frame it built and the exported image" width="49%">
  <img src="assets/silt-result.png" alt="The pricing frame on the canvas in Silt" width="49%">
</p>

## What Grok can do

The server exposes Silt's canvas tools, 133 in all. They read the canvas, create and edit frames and layers, and delete them. Each tool is annotated as read-only or not, so Grok can ask before it changes something.

A key reaches the canvases of the account that created it, on the Mac where Silt is open. It reaches no other account and nothing outside Silt.

## How it works

- Grok sends MCP requests to `https://mcp.silt.app/mcp` with your key.
- Silt's relay forwards them to the Silt app on your Mac over a connection the app opened. Nothing reaches your Mac unless Silt is open and signed in to the account that made the key.
- Remove the connection in Silt's Settings to revoke the key at once.

## Network and data

- Endpoint: `https://mcp.silt.app` only.
- Credential: one connector key, sent as a bearer token. The plugin reads no files and no other environment variables, and runs no code on your machine.
- What passes through: each request from Grok and the app's answer, which can include canvas content, exported images and component source. The relay forwards them and stores neither. Its logs hold connection errors, not content.
- What Grok receives is handled under xAI's own terms.

## Links

- Privacy policy: https://silt.app/privacy-policy
- Terms of service: https://silt.app/terms-of-service
- Support: support@silt.app

Silt publishes on GitHub as [Siltai](https://github.com/Siltai).

MIT licensed. See [LICENSE](LICENSE).
