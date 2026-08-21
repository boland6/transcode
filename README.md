# transcode

A single-file, fully offline tool for converting text to and from **Base58**, **Base64**, and **Base122**, with live QR code generation — and a QR reader for the trip back.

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
- **QR decoding, in the page** — drop an image anywhere on the tab, click the box beside the input to browse, or paste a screenshot with `⌘V`. The payload lands in the input box.
  - Reads PNG, JPEG, WEBP, GIF and BMP, including photographs: rotated, tilted, blurred, noisy, unevenly lit, inverted, or transparent-background symbols
  - Every version (1–40) and error correction level, with Reed-Solomon repair of damaged or partly obscured codes
  - Numeric, alphanumeric, byte, kanji, ECI, FNC1 and structured-append segments; mirrored symbols are handled automatically
  - Reports what it read: version, error correction level, mask, module count, source resolution and decode time
- **Bidirectional** — encode or decode, with a swap button that flips both
- **Self-test on load** — silently verifies that all three codecs round-trip, and that generated QR symbols read back through the decoder

## Security

This is a single static file designed to handle sensitive input safely.

- **Zero network requests.** All fonts use the system stack, the QR library is inlined, and a strict `Content-Security-Policy` meta tag (`default-src 'none'; connect-src 'none'; form-action 'none'`) blocks any network activity at the browser level.
- **Images never leave the page.** A dropped or pasted QR image is read with `createImageBitmap` (falling back to `FileReader` and a `data:` URL), painted to an off-screen canvas, and decoded by code inlined in the same file. Nothing is uploaded and no worker or remote service is involved.
- **No telemetry, no analytics, no service workers, no storage.** Nothing is persisted between page loads.
- **Works fully air-gapped.** Disconnect your machine and the tool behaves identically.
- **Verifiable.** Open the file in a text editor — there is exactly one `<script>` tag, no `<link>` tags, and nothing addressing a remote host; the only `src` the code ever assigns is a `data:` URL built from a file you handed it. Reload with the browser's Network tab open and you should see the document load and nothing else, decoding included.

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
6. To read a code, switch to **Decode**: a drop box appears beside the input. Drop a QR image on it (anywhere on the page works), click it to browse, or paste a screenshot. The decoded payload is loaded into the input and converted below, and the line under the input reports what the symbol was. Dropping an image while in **Encode** still works — if the payload turns out to be encoded text, the direction flips to Decode so you land on the original plaintext.

If the encoded payload exceeds what fits in a QR code at the chosen error correction level, the QR area shows the library's error message in red. Lower the error correction (`H` → `M` → `L`) to fit larger payloads.

## Algorithms

**Base58** uses arbitrary-precision arithmetic via `BigInt`. Leading zero bytes in the input map to leading `1` characters in the output (Bitcoin convention).

**Base64** bridges UTF-8 strings through a Latin-1 binary string before calling `btoa`/`atob`, with `String.fromCharCode` chunked at `0x8000` to avoid argument-list limits. Decode tolerates whitespace and URL-safe variants (`-`/`_` → `+`/`/`) and re-pads if needed.

**Base122** is [Kevin Albertson's algorithm](https://github.com/kevinAlbs/Base122). It packs 7-bit chunks into UTF-8 codepoints, falling back to a 2-byte form (`0b110_iii_1d 0b10_dddddd`) only when a chunk would produce one of six illegal bytes (`NUL`, `LF`, `CR`, `"`, `&`, `\`). The 2-byte form encodes a 3-bit illegal-byte index plus 7 bits of the next data chunk. A reserved index value (`0b111`) marks a final partial chunk.

**QR decoding** runs the whole detection pipeline in the page. Three binarizations are tried in turn — block-local (for uneven lighting), global Otsu (for clean renders), and adaptive mean — each in both polarities. Finder patterns are located by scanning rows for the 1:1:3:1:1 run signature and cross-checking each candidate vertically, horizontally and diagonally; the best-scoring trio of centres fixes a perspective transform, refined by the bottom-right alignment pattern on versions that have one. The sampled module grid then yields format information (BCH-protected), is unmasked, de-interleaved into blocks, and repaired with Reed-Solomon over GF(256) before the bit stream is parsed into segments. Crisp, axis-aligned renders — this tool's own PNG export among them — skip the search entirely and are read straight off the grid.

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

The QR decoder is an independent implementation written for this project. Its algorithms follow those of [ZXing](https://github.com/zxing/zxing) (Apache License 2.0); no ZXing code is bundled.
