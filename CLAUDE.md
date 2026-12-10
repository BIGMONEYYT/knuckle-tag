# Knuckle Tag repo notes
- The whole game is `index.html` (single file, three.js r128 from CDN). Site: https://bigmoneyyt.github.io/knuckle-tag/ (GitHub Pages from `main`, root).
- EVERY push that changes index.html must bump BOTH `const BUILD=N` in index.html and `{"v":N}` in ver.json to the same new number. The in-game checker (build 83+) reads ver.json and only SHOWS a "New version available, close the app/link to update" notice; it never reloads or kicks anyone.
- NEVER change version.json again: it is frozen at {"v":82} so that old (build 82 and earlier) clients, whose code auto-reloads/kicks from version.json, are not kicked.
- Multiplayer on the site uses a public MQTT relay (topic prefix `knucktag-bmyt-v1/lobby/`) through a shim that mimics the claude.ai `room` API (`peers()`, `presence()`).
- No maintenance screen anymore (user asked not to kick players during updates). Do not push version.json with "m".
- User preference: after finishing any update (pushed + live), send a PushNotification (e.g. "Knuckle update live: <what changed>") in case they left the app.
- VR version: `?vr` query (link: /vr/ redirects to ../?vr). WebXR code lives in index.html (search 'VR (WebXR'). Test with /tmp/xremu.js style fake navigator.xr.
