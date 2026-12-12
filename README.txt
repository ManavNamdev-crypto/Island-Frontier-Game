iMeasure — Professional AR (PWA starter)

FILES
- index.html: app UI
- style.css: professional dark interface
- app.js: camera, manual calibration, point measurement, capture, history, AR capability check
- manifest.webmanifest + sw.js: installable/offline PWA
- icon.svg: app icon

RUN / INSTALL
1. Upload the complete folder to an HTTPS host (GitHub Pages, Netlify, or your own hosting).
2. Open the HTTPS URL in Chrome on Android.
3. Allow camera permission.
4. Chrome menu > Install app / Add to Home screen.

IMPORTANT ACCURACY NOTES
- Manual mode measures pixel distance against a known-size reference placed in the same camera plane. It is an estimate; perspective, angle, camera lens distortion and depth differences affect accuracy.
- This starter detects whether immersive WebXR AR is supported, but does not yet implement a full AR hit-test / plane-tracking session. Browser support varies. Do not present the manual result as certified or survey-grade.
- Camera access and PWA installation require HTTPS (localhost is allowed for development).
- For true live AR measurement, the next development step is a tested WebXR hit-test + anchor implementation for supported Android browsers, or a native ARCore app for broader reliable access.
