# FrankQR MCP server

Make static QR codes, check whether a QR link may stop working, and get the right print size from any AI assistant that supports MCP.

- Server: `https://frankqr.com/mcp` (Streamable HTTP)
- No account and no API key
- Docs: https://frankqr.com/api/
- MCP Registry name: `com.frankqr/qr-codes`

This repository holds only the description and the client settings. The server runs at frankqr.com, so there is nothing to build or host.

## Tools

| Tool | What it does |
| --- | --- |
| `generate_static_qr` | Makes a static QR code as PNG or SVG from a link or text of up to 1,000 characters. You can set the size, margin, colors, error correction, six module shapes and the look of the corner squares. |
| `check_qr_expiry_risk` | Compares the domain of a decoded link with a list of known dynamic QR and short-link services. It does not open the link. A domain that is not on the list is reported as unknown, not as safe. |
| `calculate_qr_print_size` | Gives the smallest recommended print size in millimeters, inches and pixels from the scanning distance. |

All three tools are read-only.

## Connect

Claude Code:

```
claude mcp add --transport http frankqr https://frankqr.com/mcp
```

Codex, in `~/.codex/config.toml`:

```toml
[mcp_servers.frankqr]
url = "https://frankqr.com/mcp"
```

Cursor and other clients that use an `mcpServers` file:

```json
{
  "mcpServers": {
    "frankqr": { "url": "https://frankqr.com/mcp" }
  }
}
```

Some clients also need `"type": "http"` or `"type": "streamable-http"`.

## Try

- Make a dark green QR code with round dots for https://example.com/menu
- My old flyer has a QR code that opens https://qrco.de/abc123. Could it stop working?
- How big should a QR code be on a poster that people scan from 1.5 meters away?

## Privacy and help

Privacy: https://frankqr.com/privacy/ · Terms: https://frankqr.com/terms/ · Questions: hello@frankqr.com

The files in this repository are under the MIT License. The license does not cover the FrankQR service or its name and logo.
