# Knuckle Tag repo notes
- The whole game is `index.html` (single file, three.js r128 from CDN). Site: https://bigmoneyyt.github.io/knuckle-tag/ (GitHub Pages from `main`, root).
- EVERY push that changes index.html must bump BOTH `const BUILD=N` in index.html and `{"v":N}` in version.json to the same new number. Phones cache the page; the in-game checker reloads players into the newest build only when version.json is higher than BUILD.
- Multiplayer on the site uses a public MQTT relay (topic prefix `knucktag-bmyt-v1/lobby/`) through a shim that mimics the claude.ai `room` API (`peers()`, `presence()`).
- Maintenance screen: when starting work on a change, first push version.json as {"v":<current BUILD>,"m":1,"t":<Date.now() ms>} so players get the "Game is being updated, come back soon" screen (expires after 45 min as a safety). When done, push the new build with version.json {"v":<new BUILD>} (no "m"); everyone auto-reloads into it.
- User preference: after finishing any update (pushed + live), send a PushNotification (e.g. "Knuckle update live: <what changed>") in case they left the app.
