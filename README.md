# transcode

A single-file, fully offline tool for converting text to and from **Base58**, **Base64**, and **Base122**, with live QR code generation.

No build step. No dependencies to install. No network calls. Just open the HTML file in a browser.

## Features

- **Three encodings**
  - **Base64** — standard, UTF-8 safe, tolerates URL-safe variants on decode
  - **Base58** — Bitcoin alphabet, BigInt-based, preserves leading zero bytes as `1`
  - **Base122** — Kevin Albertson's algorithm, denser than Base64 for binary payloads
- **Live QR code** of the converted value, with adjustable controls
  - Error correction: L / M / Q / H
  - Density (pixels per module): 2–14
  - Quiet zone (margin): 0–8
- **PNG download** of the rendered QR
- **Bidirectional** — encode or decode, with a swap button that flips both
- **Self-test on load** — silently verifies all three codecs round-trip on startup

## Security

This is a single static file designed to handle sensitive input safely.

- **Zero network requests.** All fonts use the system stack, the QR library is inlined, and a strict `Content-Security-Policy` meta tag (`default-src 'none'; connect-src 'none'; form-action 'none'`) blocks any network activity at the browser level.
- **No telemetry, no analytics, no service workers, no storage.** Nothing is persisted between page loads.
- **Works fully air-gapped.** Disconnect your machine and the tool behaves identically.
- **Verifiable.** Open the file in a text editor — there is exactly one `<script>` tag, no `<link>` tags, and no `src=` attributes pointing anywhere. Reload with the browser's Network tab open and you should see the document load and nothing else.

## Usage

```
git clone https://github.com/<your-username>/transcode.git
cd transcode
open transcode.html
```

Or just download `transcode.html` and double-click it. Works in any modern browser, online or offline.

### How it works

1. Pick an encoding tab (Base64 / Base58 / Base122) and a direction (Encode / Decode).
2. Type or paste in the top box. The output and QR code update on every keystroke.
3. The swap button (between the two boxes) flips direction and moves the output up to become the new input — useful for round-tripping.
4. The QR controls under the output are independent of the encoding choice; they re-render the existing output. The status line below reports actual rendered dimensions, module count, and error correction level.
5. Hit **Download PNG** to save the QR as a timestamped image.

If the encoded payload exceeds what fits in a QR code at the chosen error correction level, the QR area shows the library's error message in red. Lower the error correction (`H` → `M` → `L`) to fit larger payloads.

## Algorithms

**Base58** uses arbitrary-precision arithmetic via `BigInt`. Leading zero bytes in the input map to leading `1` characters in the output (Bitcoin convention).

**Base64** bridges UTF-8 strings through a Latin-1 binary string before calling `btoa`/`atob`, with `String.fromCharCode` chunked at `0x8000` to avoid argument-list limits. Decode tolerates whitespace and URL-safe variants (`-`/`_` → `+`/`/`) and re-pads if needed.

**Base122** is [Kevin Albertson's algorithm](https://github.com/kevinAlbs/Base122). It packs 7-bit chunks into UTF-8 codepoints, falling back to a 2-byte form (`0b110_iii_1d 0b10_dddddd`) only when a chunk would produce one of six illegal bytes (`NUL`, `LF`, `CR`, `"`, `&`, `\`). The 2-byte form encodes a 3-bit illegal-byte index plus 7 bits of the next data chunk. A reserved index value (`0b111`) marks a final partial chunk.

## Project structure

```
transcode.html    # The entire tool. One file.
LICENSE           # MIT
README.md         # This file.
```

That's it.

## License

[MIT](LICENSE).

This project bundles [`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4 by Kazuhiko Arase, also MIT-licensed. The license header is preserved inline in `transcode.html`.
