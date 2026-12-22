# StegoJS - Hide Text Inside Images

<p align="center">
  <img src="https://raw.githubusercontent.com/aayushchouhan24/stegojs/master/docs/banner.png" alt="StegoJS: hide text inside an image or an audio file, and read it back" width="100%">
</p>

Steganography in JavaScript. StegoJS hides a text message inside an image (or an audio file) by
changing the lowest bits of its data, so the file looks and sounds the same. Anyone with StegoJS can
read the message back out.

<p align="center">
  <a href="https://www.npmjs.com/package/stegojs"><img src="https://img.shields.io/npm/v/stegojs?color=22c55e" alt="npm version"></a>
  <img src="https://img.shields.io/badge/runs%20in-the%20browser-0ea5e9" alt="Runs in the browser">
  <img src="https://img.shields.io/badge/dependencies-0-4ade80" alt="No dependencies">
</p>

The web front end built on it is [Steganography Hub](https://github.com/aayushchouhan24/Steganography-Hub).

## Install

```bash
npm install stegojs
```

Or load the browser build from a CDN, which puts everything on a global `Stego`:

```html
<script src="https://unpkg.com/stegojs/dist/Stego.js"></script>
```

## Usage

### Hide text in an image

```js
import { encodeImage_LSB, decodeImage_LSB } from 'stegojs'

// src: any image URL the page can draw on a canvas (same origin, CORS-enabled, data: or blob: URL)
encodeImage_LSB(src, 'meet at 9', (pngDataUrl) => {
  // pngDataUrl is a PNG with the message hidden in it; download it or show it
  decodeImage_LSB(pngDataUrl, (message) => {
    console.log(message) // "meet at 9"
  })
})
```

Each byte of the message is split into four 2-bit pieces, which replace the two lowest bits of four
colour channels. A pixel changes by at most 3 out of 255 per channel, which the eye cannot see.

### Hide text in an audio file (experimental)

```js
import { encodeAudio_LSB, decodeAudio_LSB } from 'stegojs'

const bytes = await file.arrayBuffer() // e.g. from an <input type="file">

encodeAudio_LSB(bytes, 'hello', (blobUrl) => {
  // blobUrl points to the new audio file
})

decodeAudio_LSB(await encodedFile.arrayBuffer(), (message) => console.log(message))
```

The audio functions write one bit into every 8th byte of the raw file. They work on the file as
bytes, not on decoded samples, so some players may refuse the result. Treat them as experimental.

## API

| Function | Arguments | Callback receives |
| --- | --- | --- |
| `encodeImage_LSB(src, text, callback)` | image URL, message | PNG data URL with the message |
| `decodeImage_LSB(src, callback)` | image URL | the hidden message |
| `encodeAudio_LSB(buffer, text, callback)` | `ArrayBuffer` or bytes, message | blob URL of the new file |
| `decodeAudio_LSB(buffer, callback)` | `ArrayBuffer` or bytes | the hidden message |

## Good to know

- **Keep the image as PNG.** Saving it as JPEG, resizing it or sending it through an app that
  recompresses images (most chat apps) destroys the message.
- **The message is not encrypted.** Anyone who knows StegoJS can read it. Encrypt it first if it must
  stay secret.
- **Size limit:** an image holds about one byte of text per pixel. An audio file holds one character
  per 64 bytes, up to 99,999 characters, and text there should be plain ASCII.
- Needs a browser (it uses `canvas`, `Image` and `Blob`), not Node.js.

## Build from source

```bash
npm install
npm run build   # writes the browser build to dist/Stego.js
```

## Structure

```
lib/Stego.js   entry: re-exports everything from Logic.js
lib/Logic.js   image and audio encode / decode
lib/Utils.js   bit packing and UTF-8 decoding
dist/Stego.js  UMD browser build (global: Stego)
```
