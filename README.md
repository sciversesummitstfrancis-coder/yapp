# Yapp — hosted demo

**less lurking, more yapping.**

This repository is the **published, ready-to-run build** of Yapp: the 3D landing site, the web app and the Android APK, served with GitHub Pages.

| What | Where |
| --- | --- |
| Landing site | https://sciversesummitstfrancis-coder.github.io/yapp/ |
| Web app (PWA) | https://sciversesummitstfrancis-coder.github.io/yapp/app/ |
| Android APK | https://sciversesummitstfrancis-coder.github.io/yapp/downloads/yapp-mobile.apk |
| Screenshot gallery | on the landing site, or `shots/` in this repo |

## Try it

- **Landing site** — the root page: features, call demos, the screenshot gallery (18 real captures, including captures from a physical Android phone) and the download button.
- **Web app** — opens straight into **Offline on this device**: a local sandbox saved in your browser with a sample squad (Maya, Zane, Ivy, Theo, Nova), chats, stories and polls. No account, server or network needed, and nothing leaves your browser. Voice notes and calls are switched off in this mode. To chat live between people, the app needs a Yapp server running on your own machine or network — open **Me → Connection** and enter the server address. (A page served over HTTPS cannot reach a plain `http://` LAN server from the browser; mixed content is blocked by the browser itself, which is why the hosted app starts offline.)
- **Android app** — `downloads/yapp-mobile.apk` (482 KB). Sideload it on Android 7.0+; the APK talks to any Yapp server on your Wi-Fi, and works offline on the phone too.

## About the source

This repository contains **only built artifacts** — the compiled landing site, the bundled web app, the signed APK, screenshots and the license. The readable source code is intentionally not published here.

Two honest notes about that:

- A web app has to send its JavaScript and CSS to the browser to run, so anyone can inspect the bundled, minified files in `app/assets/` with browser developer tools. The same is true of every website. What is *not* published is the readable source tree.
- The APK is installed and run as a normal Android app; its Java bytecode can be decompiled like any Android APK.

If you are looking for source access, contact the repository owner.

## How it is built

- `index.html`, `assets/`, `shots/`, `favicon.svg`, `media.json` — the landing site (Vite build, relative paths so it runs from any subpath). `media.json` holds the APK's real size and SHA-256.
- `app/` — the web app (Vite + React build, relative paths, no source maps), with its manifest and icons so it can be installed to a home screen.
- `downloads/yapp-mobile.apk` — Android WebView shell (min SDK 24, target SDK 34). SHA-256 `e0410242b4329b15ae47c4715a8a0569fd4e974d39368da7c72ccbfb7ea97c77`.
- `.nojekyll` — tells GitHub Pages to serve the files as they are.

## Privacy

The landing site and the web app make no analytics or tracking requests and show no ads. The hosted web app stores its offline data in your browser's `localStorage` on your own device; clearing site data removes it.

## License

MIT © Yapp contributors. See [LICENSE](LICENSE).
