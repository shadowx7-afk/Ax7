shad0w.x7 — Playing Cards Icon PWA

GitHub-ready package. Upload the contents of this ZIP directly to the root of your repository.

Included:
- index.html: latest supplied app file, with PWA metadata and service-worker registration
- manifest.webmanifest: shad0w.x7 install identity and standalone display
- sw.js: offline app-shell caching and online update behavior
- icons/: supplied playing-cards artwork in PWA sizes

Deploy using GitHub Pages (HTTPS). Open the deployed site once while online so the service worker can install and cache the app shell. Then use the browser's Install app / Add to Home Screen command. The existing app's localStorage data model is left intact. External services or remote resources used by the app are not guaranteed to work offline.
