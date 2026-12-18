# Motocross Bikes 3D

A 3D motocross bike showcase for Adrin Studio. The site uses plain HTML, CSS and JavaScript, with three.js for the 3D stage.

Three bikes are on the dark stage:

- Yamaha YZ250F
- KTM 250 SX-F
- Kawasaki KX250

Switch bikes with the tabs or arrows, drag the bike to rotate it, and read the spec cards. When WebGL or three.js is not available, the page shows a 2D fallback with a bike graphic, and every bike and spec still works.

## Live site

https://adrin-studio-motocross-tudz2o-preview.freebuff.site/

## Files

- `index.html` — page markup
- `styles.css` — layout and styling
- `app.js` — UI, motion and the 3D stage
- `assets/fonts/` — local WOFF2 fonts

The page tries `vendor/three.min.js` first, and loads three.js from the jsDelivr CDN if that file is not present.

Power figures are estimates. Bike models are stylised and not manufacturer CAD.
