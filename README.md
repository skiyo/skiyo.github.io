# skiyo.me

Skiyo’s portfolio, built as a small static website.

## Structure

- `index.html`: semantic page content and inline SVG illustrations.
- `assets/styles.<hash>.css`: styles and responsive layout.
- `assets/main.<hash>.js`: deferred language, theme and WeChat popover interactions; a tiny inline head script initializes the saved theme.
- `assets/painting-{640,1122}.<hash>.avif` / `.webp`: responsive painting, desktop only.
- `assets/painting-fallback.<hash>.jpg`: final painting format fallback.
- `assets/painting.<hash>.png`: original uploaded painting, retained unchanged as source.
- `assets/wechat-qr.<hash>.webp`: lossless QR, fetched eagerly with the page; original `.jpg` is the error fallback.
- `CNAME`: custom domain `skiyo.me`.
- `.nojekyll`: serve the plain static files without Jekyll processing.

No framework, package installation or build step is required. Run locally with:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`.

## Updates and deployment

Production at `https://skiyo.me/` is deployed by EdgeOne Pages from the repository root on `main`. `edgeone.json` defines the canonical redirects. Custom-domain bindings and TLS certificates are managed in EdgeOne Pages.

Asset filenames include the first 12 hexadecimal characters of their SHA-256
content hash. When an asset changes, rename it with its new hash and update its
reference in `index.html`. The changed URL lets browsers and the CDN fetch the
new resource. Cache response headers are controlled by the hosting platform.

Local `preview-v*/` directories, browser screenshots and verification records
are not part of the released site. Stage release files explicitly.

## Loading behavior

Desktop picture sources match the CSS desktop-only media condition. A data-URI
placeholder means hidden mobile, portrait and touch layouts request no painting.
The browser selects one AVIF, WebP or JPEG resource; sizes account for cover
height as well as the 30vw panel width and device pixel ratio. The painting
uses low fetch priority and appears after asynchronous decode; text and controls
do not wait for it. No framework, third-party runtime or loading animation.

Update active hashed references when changing content. Retired JavaScript bundles
with outdated profile copy have been removed from the current published tree.
The original PNG source is not requested by the live page.

WeChat uses a small QR-only anchored white popover: hover/focus on desktop,
tap-to-toggle on touch, Escape/outside interaction to dismiss. The panel allows
pointer movement from the icon and remains within viewport bounds. No modal or
backdrop, and no separate QR preload; the image is eagerly requested once.

## Public identity

Use Skiyo in public-facing copy, @Skiyo for the visible page heading, and
@Skiyo’s Portfolio ｜ AI Projects, Writing & Research for the browser tab and social share titles. Published
files should not include private contact details, location or identifying
details about family members. The approved artwork credit may say “my son”
without a name or other personal details.
