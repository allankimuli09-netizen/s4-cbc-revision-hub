S.4 CBC REVISION HUB — SETUP

1. Extract the ZIP file.
2. Open index.html in a modern browser to preview. For full installable/offline PWA behavior, publish the folder to a static HTTPS host first.
3. On the first opening, create your app password. Later openings on that browser/device require the same password.
4. Choose a subject, then upload a PDF or image paper. It is saved in that browser's local IndexedDB storage.
5. Use the browser's Add to Home Screen option after opening the hosted HTTPS link.

IMPORTANT:
- The app works offline after its first successful load from a secure hosted link and after the service worker caches the app.
- Uploaded papers are stored locally on that device/browser. They do not automatically sync to another phone and are not included when you share the app link.
- The password is a simple local access gate, not server-grade security. Do not store confidential records.
- To share a web link, upload the extracted folder to a static web host (for example, GitHub Pages or Netlify). Hosting is a separate step; this ZIP itself is not a public web link.
