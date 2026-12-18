<p><img src="assets/header.png" alt="Silt for Grok: design on your Silt canvas from Grok Bot and Grok Build" width="100%"></p>

# Silt for Grok

[Silt](https://silt.app) is a design canvas for Mac that works on your real code. This plugin lets Grok work on the canvas you have open: create and edit frames, bring in components from your codebase, and export images.

The plugin has no code of its own. It points Grok at Silt's hosted MCP server and adds a short skill.

## What you need

- The Silt Mac app, signed in and **open** while Grok works. Download it at https://silt.app.
- A connector key from Silt: **Settings → Agents → Add remote agent**.

## Setup

1. In Silt, create a connection and copy its key.
2. Install this plugin in Grok.
3. Give Grok the key as `SILT_CONNECTOR_KEY`.

Without the plugin, you can add Silt by hand in Grok Bot: **Connect apps → Add a custom connector → Remote HTTPS**, with

- Server URL: `https://mcp.silt.app/mcp`
- Header: `Authorization: Bearer <your key>`

Then try: "List my Silt canvases and add a pricing section to the one that's open."

## How it works

- Grok sends MCP requests to `https://mcp.silt.app/mcp` with your key.
- Silt's relay forwards them to the Silt app on your Mac over a connection the app opened. Nothing reaches your Mac unless Silt is open and signed in to the account that made the key.
- Remove the connection in Silt's Settings to revoke the key at once.

## Network and credentials

- Endpoint: `https://mcp.silt.app` only.
- Credential: one connector key, sent as a bearer token. The plugin reads no files and no other environment variables, and runs no code on your machine.

## Links

- Privacy policy: https://silt.app/privacy-policy
- Terms of service: https://silt.app/terms-of-service
- Support: support@silt.app

MIT licensed. See [LICENSE](LICENSE).
