# Yapp — hosted build

**less lurking, more yapping.**

This repository is the **published, ready-to-run build** of Yapp: the 3D landing site, the web app and the Android APK, served with GitHub Pages.

| What | Where |
| --- | --- |
| Landing site | https://sciversesummitstfrancis-coder.github.io/yapp/ |
| Web app (PWA) | https://sciversesummitstfrancis-coder.github.io/yapp/app/ |
| Android APK | https://sciversesummitstfrancis-coder.github.io/yapp/downloads/yapp-mobile.apk |
| Screenshot gallery | on the landing site, or `shots/` in this repo |

## Try it

- **Landing site** — the root page: features, calls live on your Wi-Fi, the screenshot gallery (28 real captures from the running app, including captures from a physical Android phone) and the download button.
- **Web app** — opens on a real **Log in / Sign up** screen. There are **no demo accounts**: sign up with a display name, a handle and a 4–8 digit PIN against a Yapp server you run yourself (there is no Yapp server behind this Pages site, so online sign-in on Pages will tell you no server is reachable). Two things work on the hosted page with no server at all:
  - **Preview with sample chats** — a read-only look at the app with made-up people. Nothing is saved or sent.
  - **Make a local account** — a real account that lives only in that browser, with Yapp Bot as your contact and Tic-Tac-Toe / Connect Four to play.

  To chat with other people, run Yapp on your own computer (`npm start`) or **on an Android phone with the APK below**, and point the app at that server under **Me → Server connection** (or open it directly on the host's address). A page served over HTTPS cannot reach a plain `http://` LAN server from a browser — mixed content is blocked by the browser itself — which is why the Android app exists for LAN and phone-hosted use, and why the hosted page needs a server with a valid HTTPS certificate.
- **Android app** — `downloads/yapp-mobile.apk` (**563,505 bytes ≈ 564 KB**, version 0.2.0). Sideload it on Android 7.0+. It is the Yapp UI in a WebView shell **plus a Java port of the Yapp server inside the app**: go to **Me → Server connection → Start server on this phone** and friends on the same Wi-Fi or hotspot can join with no laptop. You can also point it at someone else's server, or use preview / a local account with no server at all. Voice notes and calls work in the app; the phone-hosted server is plain HTTP.

What is encrypted: end-to-end encryption (P-256 ECDH + AES-256-GCM) covers direct and squad text, polls, photos, videos and custom stickers. **Not encrypted:** voice notes, game moves, stories, reactions, metadata, and local-account / preview chats. The private key lives in browser storage and the server keeps a PIN-protected backup — a 4–8 digit PIN can be brute-forced offline. Yapp is a careful self-hosted prototype, not an audited messenger.

## About the source

This repository contains **only built artifacts** — the compiled landing site, the bundled web app, the signed APK, screenshots and the license. The readable source code is intentionally not published here.

Two honest notes about that:

- A web app has to send its JavaScript and CSS to the browser to run, so anyone can inspect the bundled, minified files in `app/assets/` with browser developer tools. The same is true of every website. What is *not* published is the readable source tree.
- The APK is installed and run as a normal Android app; its Java bytecode can be decompiled like any Android APK.

If you are looking for source access, contact the repository owner.

## How it is built

- `index.html`, `assets/`, `shots/`, `favicon.svg`, `media.json` — the landing site (Vite build, relative paths so it runs from any subpath). `media.json` holds the APK's real size and SHA-256.
- `app/` — the web app (Vite + React build, relative paths, no source maps), with its manifest and icons so it can be installed to a home screen.
- `downloads/yapp-mobile.apk` — Android app (min SDK 24, target SDK 34, versionName 0.2.0, versionCode 2). Permissions: internet, record audio, modify audio settings, camera, foreground service, foreground service (data sync), post notifications, wake lock. SHA-256 `61491a0e303dd23b47c6d1c834807a28acac5ee9e047e4920c7134be3aea3b4e`.
- `.nojekyll` — tells GitHub Pages to serve the files as they are.

## Privacy

The landing site and the web app make no analytics or tracking requests and show no ads. Hosted-page preview data is made up and nothing is saved; a local account is stored in that browser's own storage on your device, and clearing site data removes it. A server you host yourself stores what you send it — chat text, photos, videos and stickers as end-to-end encrypted ciphertext and blobs, other data as described above.

## License

MIT © Yapp contributors. See [LICENSE](LICENSE).
