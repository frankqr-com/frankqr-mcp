# FrankQR MCP server

Make static QR codes, one by one or in batches, check whether a QR link may stop working, and get the right print size from any AI assistant that supports MCP. If you bought editable codes on FrankQR, you can also change their links from the chat.

- Server: `https://frankqr.com/mcp` (Streamable HTTP)
- No account and no API key for making and checking codes. Only the two tools for bought codes ask you to sign in on frankqr.com
- Docs: https://frankqr.com/api/
- MCP Registry name: `com.frankqr/qr-codes`

This repository holds only the description and the client settings. The server runs at frankqr.com, so there is nothing to build or host.

## Tools

Without signing in (read-only):

- **`generate_static_qr`**: Makes a static QR code from a link or text of up to 1,000 characters, a Wi-Fi network, a contact card or an email. You can add a caption and a PNG logo, and set the size, margin, colors, error correction, six module shapes and the look of the corner squares. Returns a PNG or SVG. Codes for links and text also get PNG, SVG, EPS and PDF download links.
- **`generate_qr_batch`**: Makes up to 48 codes in one look, each with its own caption. Returns a PDF page and a ZIP with SVG files for every 12 codes, and a PNG for each code.
- **`check_qr_expiry_risk`**: Compares the domain of a decoded link with a list of known dynamic QR and short-link services. It does not open the link. A domain that is not on the list is reported as unknown, not as safe.
- **`calculate_qr_print_size`**: Gives the smallest recommended print size in millimeters, inches and pixels from the scanning distance.

For editable codes bought on FrankQR (sign-in on frankqr.com):

- **`list_my_codes`**: Lists your editable codes with their links and status, and total scans if you ask. Read-only.
- **`change_code_link`**: Changes where a printed code leads. Every printed copy opens the new link at once.

If your app supports sign-in for MCP servers, it opens the page on frankqr.com for you. Never paste a key or access token into a chat.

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

- Make a dark green QR code with round dots and the caption "Scan me" for https://example.com/menu
- Make QR codes for tables 1 to 6. Each one opens https://example.com/?table= and the table number
- My old flyer has a QR code that opens https://qrco.de/abc123. Could it stop working?
- How big should a QR code be on a poster that people scan from 1.5 meters away?
- Show my FrankQR codes (needs editable codes and sign-in)

## Privacy and help

Privacy: https://frankqr.com/privacy/ · Terms: https://frankqr.com/terms/ · Questions: hello@frankqr.com

The files in this repository are under the MIT License. The license does not cover the FrankQR service or its name and logo.
