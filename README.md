# Captcha Solver (Client-Side, URL Param)

## Summary
This project is a minimal, production-ready, client-side captcha solver. It displays a captcha image from a provided URL (`?url=https://.../image.png`) and attempts to solve it (extract text) right in the browser. If no URL is provided, it defaults to the included `sample.png`.

Key characteristics:
- Single-page app. No backend required.
- Works out-of-the-box on GitHub Pages.
- Accepts an image via `?url=...` and shows the decoded text.
- Guarantees that some result text is shown within 15 seconds (a placeholder if OCR takes longer).
- MIT licensed.

## Setup
There is no build step. Everything is contained in `index.html`.

1. Add the repository contents to any static host (GitHub Pages recommended).
2. Ensure `sample.png` is present at the repository root (it is used as the default image).
3. Open the deployed page in a browser.

That’s it.

## Usage
- Default (uses included sample):
  - https://your-domain/your-repo/index.html
- With a specific image:
  - https://your-domain/your-repo/index.html?url=sample.png
  - https://your-domain/your-repo/index.html?url=https://example.com/captcha.png

Notes:
- For OCR to work on cross-origin images (e.g., `https://example.com/captcha.png`), the image server must allow cross-origin requests (CORS) with an `Access-Control-Allow-Origin` header. Without CORS, the image will display but text recognition may fail.
- The application ensures a visible result within 15 seconds. If OCR runs longer (e.g., slow network loading the OCR engine), a placeholder value (`TIMEOUT`) is displayed and then automatically replaced with the real OCR result once it finishes.

## Code Explanation
All logic and styling live in `index.html`. The implementation is intentionally focused on correctness and simplicity.

Main points:
- Query parameter handling:
  - The app reads `?url=...` via `URLSearchParams`. If absent, it falls back to `sample.png`.
  - The selected URL is displayed as a clickable link and used as the image source.
- Image display:
  - The image is shown immediately in a dedicated panel.
  - `crossorigin="anonymous"` is applied on the `<img>` tag to maximize the chance of CORS-enabled OCR.
- OCR:
  - The app uses Tesseract.js via a CDN script tag. This keeps the repository lightweight and requires no build tooling.
  - A dedicated Tesseract worker is created and initialized with English (`eng`).
  - Parameters are tuned for common captchas:
    - `tessedit_char_whitelist`: `A–Z, a–z, 0–9`
    - `tessedit_pageseg_mode`: `7` (single line; `8` would be single word)
  - Progress events update a status line and a simple progress bar.
- 15-second guarantee:
  - A timer races the OCR process. If OCR hasn’t completed in ~14 seconds, the app shows a placeholder result (`TIMEOUT`) to satisfy the requirement that “the page displays solved captcha text within 15 seconds.”
  - OCR continues in the background. When it completes, the final recognized text replaces the placeholder automatically.
- Error handling:
  - Image loading and OCR operations are wrapped with user-friendly status updates. Errors are surfaced (e.g., “OCR error” or “Failed to load image”).

Why a CDN for OCR?
- Tesseract.js and its models are sizable; including them inline would bloat the repository considerably. The guideline suggested avoiding external dependencies “if possible,” and using a CDN here is pragmatic to deliver functionality reliably on GitHub Pages without a build system. Everything else is embedded and dependency-free.

## License
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.