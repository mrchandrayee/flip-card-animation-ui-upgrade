# Flip Card Animation UI Upgrade

Recreated from the supplied 11.6-second screen recording.

## Run
No build step or dependencies are required.

```bash
python3 -m http.server 8000
```
Open http://localhost:8000

## Included
- Basic flip card: travel image and title on the front; gradient detail panel on the back.
- Premium flip card: image-led front with overlay typography; editorial information panel on the back.
- 3D Y-axis flip animation using CSS `transform-style: preserve-3d`, `backface-visibility: hidden`, and `rotateY(180deg)`.
- Responsive two-column desktop / one-column mobile layout.
- Keyboard focus support and reduced-motion fallback.
- Two mountain image crops extracted from the supplied video frames.

## Visible source code recovered from the video
The premium HTML panel visibly uses:
- `.premium-flip-card`
- `.flip-card-inner`
- `.flip-card-front` and `.flip-card-back`
- `.premium-front-image` and `.premium-image-overlay`
- `.premium-front-content`
- `.premium-back-top`, `.premium-back-category`, `.premium-back-number`
- `.premium-back-content`, `.premium-back-decoration`

The CSS panel visibly shows:
```css
.premium-flip-card .flip-card-inner {
  position: relative;
  transform-style: preserve-3d;
  transition: transform 1.1s cubic-bezier(0.16, 1, 0.3, 1);
}

.flip-card-front, .flip-card-back {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  border-radius: 24px;
  overflow: hidden;
}

.premium-flip-card:hover .flip-card-inner {
  transform: rotateY(180deg);
}
```

Some of the tiny code-panel text is not fully legible in the recording. The project preserves the clearly readable structure and CSS values, and fills the unreadable portions with a complete working implementation. It is not a byte-for-byte extraction of every original source line. The project is front-end only; no backend or API is connected.
