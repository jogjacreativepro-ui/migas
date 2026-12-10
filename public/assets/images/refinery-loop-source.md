# Home refinery animation

Source: [Industrial Night Photography, Oil Refinery Complex, Blue Hour Cityscape](https://pixabay.com/videos/industrial-night-photography-330501/) by Solarselle77 on Pixabay.

License: [Pixabay Content License](https://pixabay.com/service/license-summary/), checked 5 November 2026. Used as an adapted website background, not as a standalone stock download.

Processing: take seconds 2–7 of the 3872 × 2160 source, slow to half speed, scale/crop to 1920 × 1080 at 25 fps. Blend the final two seconds with the first two seconds, then join the middle portion and blended seam into an eight-second repeating animation. Apply a five-frame weighted temporal blend across repeated cycles to smooth motion, retaining the middle cycle so the filter also covers the loop boundary. No reversing, camera zoom, or JavaScript frame switching.

- `refinery-loop-hd.webp`: 1920 × 1080, eight seconds, infinite loop; desktop.
- `refinery-loop-mobile.webp`: 720 × 960 crop, eight seconds, infinite loop; small screens.
- `refinery-loop.gif`: 1280 × 720, 200 frames, infinite loop; GIF fallback.
- `refinery-loop-poster.jpg` / `refinery-loop-mobile-poster.jpg`: matching first loop frames; initial display, reduced motion, and paused background.

The HTML picture element selects animated WebP where supported to avoid downloading the larger GIF. All assets are served locally. The earlier kilang video is retained but is no longer referenced by the home hero.
