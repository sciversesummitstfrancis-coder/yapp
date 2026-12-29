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

- **Landing site** — the root page: a **100-second promo video** (`promo/yapp-promo.mp4`, captured from the real app — a tour, profile pictures, photo and video stories with filters, Server Offline mode over Wi-Fi with no internet, reels and sending a reel to a friend — with a download link; it is silent: no music track yet), features, calls live on your Wi-Fi, the screenshot gallery (28 real captures from the running app, including captures from a physical Android phone) and the download button.
- **Web app** — opens on a sign-in screen with **two doors**: **Yapp Online** (log in or sign up with a display name, handle and 4–8 digit PIN on a Yapp server, then search people who joined and say hi — the **Chats** tab has a **New on Yapp** row for the newest members and searches chats and people as you type) and **Offline / my own server** (enter or host a server, make a local account, or preview with sample chats). There are **no demo accounts**. This Pages copy is built pre-pointed at the public Yapp server that was up when it was published, so **Yapp Online** works out of the box while that server is reachable; it is a temporary tunnel address, so if it stops answering, type the new server address under **Offline / my own server → Yapp server**, or run Yapp on your own computer / phone. Offline, two things work on the hosted page with no server at all:
  - **Preview with sample chats** — a read-only look at the app with made-up people. Nothing is saved or sent.
  - **Make a local account** — a real account that lives only in that browser, with Yapp Bot as your contact and Tic-Tac-Toe / Connect Four to play.

  On a server you run yourself, you can upload a **profile picture** in **Me** (crop to square, shown everywhere), post **stories** that are photos or videos up to **1 minute** with an optional caption, overlay text and 10 filters, and the **Reels** tab plays full-screen reels from YouTube links, Instagram post links (both through those platforms' official embeds — Yapp stores only the link, never the video) and clips uploaded from your device. **Reels are public to everyone on that server** (like stories) and are not end-to-end encrypted. When the server has been given YouTube / Instagram developer credentials (see "Reels connect" below), you can also connect your own account to pick from your videos; without them the Reels tab simply says the connect option is off.

  To chat with other people, run Yapp on your own computer (`npm start`) or **on an Android phone with the APK below**, and point the app at that server under **Me → Server connection** (or open it directly on the host's address). A page served over HTTPS cannot reach a plain `http://` LAN server from a browser — mixed content is blocked by the browser itself — which is why the Android app exists for LAN and phone-hosted use, and why the hosted page needs a server with a valid HTTPS certificate.
- **Android app** — `downloads/yapp-mobile.apk` (**596,273 bytes ≈ 582 KB**, version 0.3.4). Sideload it on Android 7.0+. The public Yapp server is **built in**: a fresh install opens on the **Yapp Online** door already connected, so you can sign up right away (you can still switch to the offline/own-server door or change the address under **Me → Server connection**). The same two-door sign-in, people search and **New on Yapp** suggestions are in the app. It is the Yapp UI in a WebView shell **plus a Java port of the Yapp server inside the app**: go to **Me → Server connection → Start server on this phone** and friends on the same Wi-Fi or hotspot can join with no laptop. You can also point it at someone else's server, or use preview / a local account with no server at all. Voice notes and calls work in the app; the phone-hosted server is plain HTTP.

What is encrypted: end-to-end encryption (P-256 ECDH + AES-256-GCM) covers direct and squad text, polls, photos, videos and custom stickers. **Not encrypted:** voice notes, game moves, stories (including their photos and videos), **profile pictures**, **reels (including uploaded clips — anyone on the server can watch them)**, reactions, metadata, and local-account / preview chats. The private key lives in browser storage and the server keeps a PIN-protected backup — a 4–8 digit PIN can be brute-forced offline. Yapp is a careful self-hosted prototype, not an audited messenger.

## Reels connect (optional, your own server)

Pasting YouTube or Instagram links into Reels needs no setup. Showing **your own** videos from inside Yapp needs developer credentials on the server you run:

| Connect | Server variables | Redirect URI to register | Notes |
| --- | --- | --- | --- |
| YouTube | `YAPP_GOOGLE_CLIENT_ID`, `YAPP_GOOGLE_CLIENT_SECRET` (Google Cloud OAuth client, Web application type) | `<Yapp address>/api/youtube/callback` | Liked videos, subscriptions and channel uploads |
| Instagram | `YAPP_INSTAGRAM_APP_ID`, `YAPP_INSTAGRAM_APP_SECRET`, and optionally `YAPP_INSTAGRAM_CONFIG_ID` (Meta app with **Facebook Login for Business** — Unified login — or the older **Instagram Login** product when the config ID is unset) | `<Yapp address>/api/instagram/callback` (must be `https://`; add it to the Meta app's Valid OAuth Redirect URIs / business login configuration) | **Professional (Business or Creator) accounts only**; Unified login needs the Instagram account attached to a business portfolio that the app can access; returns only that account's **own** media; photos and albums cannot become reels; Instagram has no revoke endpoint, so Disconnect only clears the token from this device. Unified login yields a non-expiring system-user token |

Tokens are handed to the browser once, kept on the device (browser local storage), and passed to the server only for the individual refresh or feed request — they are never written to the database. Without credentials the server logs that the connect option is off and the Reels tab says so. Reels (and these connects) live in the Node server from the source tree; the phone-hosted server built into the Android app does not implement them yet.

Google only accepts `https://` redirect URIs (plus `http://localhost`), and Meta requires `https://`, so the server has to be reachable on a public HTTPS address (a tunnel or reverse proxy with a real certificate) for either sign-in to complete. Start it with `YAPP_PUBLIC_URL=https://your-address` and register the matching callback addresses above. Without `YAPP_PUBLIC_URL` the server builds the callback from the request's Host and scheme (honouring `X-Forwarded-Proto: https`), so open the app on the address registered with the developer console. While the Meta or Google app is in development/testing mode only listed admins/test users can sign in.

The source code is not in this repository, so these variables only apply if you are running the server from the source tree.

## About the source

This repository contains **only built artifacts** — the compiled landing site, the bundled web app, the signed APK, screenshots and the license. The readable source code is intentionally not published here.

Two honest notes about that:

- A web app has to send its JavaScript and CSS to the browser to run, so anyone can inspect the bundled, minified files in `app/assets/` with browser developer tools. The same is true of every website. What is *not* published is the readable source tree.
- The APK is installed and run as a normal Android app; its Java bytecode can be decompiled like any Android APK.

If you are looking for source access, contact the repository owner.

## How it is built

- `index.html`, `assets/`, `shots/`, `promo/`, `favicon.svg`, `media.json` — the landing site (Vite build, relative paths so it runs from any subpath). `promo/yapp-promo.mp4` (1 min 40 s, 1280×720, silent) and `promo/poster.jpg` are the promo video and its poster. `media.json` holds the APK's real size and SHA-256.
- `app/` — the web app (Vite + React build, relative paths, no source maps), with its manifest and icons so it can be installed to a home screen.
- `downloads/yapp-mobile.apk` — Android app (min SDK 24, target SDK 34, versionName 0.3.0, versionCode 3). Permissions: internet, record audio, modify audio settings, camera, foreground service, foreground service (data sync), post notifications, wake lock. SHA-256 `d02d7c401d43d6a1c77bc6f9531ae054b3075d0ee30fed7ebd21bb5abce53b84`.
- `.nojekyll` — tells GitHub Pages to serve the files as they are.

## Privacy

The landing site and the web app make no analytics or tracking requests and show no ads. One exception outside our control: a YouTube or Instagram reel plays from that platform's own servers (through its official embed), so YouTube or Instagram sees who watches it — the same as visiting those sites. Hosted-page preview data is made up and nothing is saved; a local account is stored in that browser's own storage on your device, and clearing site data removes it. A server you host yourself stores what you send it — chat text, photos, videos and stickers as end-to-end encrypted ciphertext and blobs, other data as described above.

## License

MIT © Yapp contributors. See [LICENSE](LICENSE).
