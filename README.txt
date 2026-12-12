VIDEO DOWNLOADER PRO MOBILE

This is a mobile-first installable web app (PWA).

RUN:
- For testing, open index.html in a browser. Some PWA install/offline features require HTTPS or localhost.
- To install as an app: host this folder on an HTTPS static host, open the site in Android Chrome, then use browser menu > Install app / Add to Home screen.

FEATURES:
- Mobile responsive interface
- Paste direct video URL
- Browser download request
- Quality selector UI (Original/360p/480p/720p/1080p)

IMPORTANT LIMITATIONS:
- The quality selector is a UI selection only. It cannot manufacture alternate qualities. The URL must point to the chosen quality file, or a future backend/player integration must parse a permitted non-DRM playlist.
- A website cannot inspect a different Chrome tab or extract hidden media streams.
- Browser download may be blocked by CORS, authentication, content disposition, or website restrictions.
- Does not bypass DRM or access controls.
- Actual download progress is managed by the browser and is not reported by this static PWA.
