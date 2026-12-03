# Blendy

A single-screen, four-flavour smoothie hero recreated from the supplied specification.

## Run

Open `index.html` directly in a browser, or serve this directory:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000. No dependencies, framework, or build step.

## Implementation

- One HTML file with inline CSS and vanilla JavaScript.
- Four embedded latin WOFF2 fonts (Poppins 500/600/700 and Baloo 2 800).
- Original transparent image sheets requested through images.higgs.ai; internet access is required for product imagery. All pieces use CSS background crops.
- Measured 970 ms panel wipe, parallax, idle fruit motion, opening sequence, and responsive scene scaling.
- Tabs, arrows, keyboard navigation, horizontal pointer swipes, and autoplay with a six-second interaction pause.
- Reduced-motion preference disables decorative movement and makes flavour changes instant.
- Cart, Register, and Shop Now are placeholder fragment links; commerce and account flows are outside the supplied hero specification.

## Verification

Visually inspected in the browser at 1440×900, 390×844, 360×640, and 844×390. Verified image loading, flavour selection, autoplay, keyboard wraparound, and no horizontal overflow at 360px. Browser console showed no errors. Reduced-motion and touch swipe handling were reviewed in source but not device-tested.
