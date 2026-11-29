<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" alt="Wishy Browse, a free open-source privacy-focused web browser for Android TV" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/chips-dark.svg">
    <img src="assets/chips-light.svg" alt="Zero trackers, no ads, open source, made for Android TV, tiny APK" height="44">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android%20TV%207.0%2B-3ddc84?logo=android&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/language-Kotlin-7f52ff?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285f4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License">
</p>

<p align="center">
  <a href="https://github.com/wishissue/WishyBrowser/releases"><img src="https://img.shields.io/github/v/release/wishissue/WishyBrowser?style=for-the-badge&logo=github&label=Version&color=1560D4&labelColor=0B1B33" alt="Latest Version"></a>
  <a href="https://github.com/wishissue/WishyBrowser/releases"><img src="https://img.shields.io/github/downloads/wishissue/WishyBrowser/total?style=for-the-badge&logo=cloud&label=Downloads&color=1560D4&labelColor=0B1B33" alt="Total Downloads"></a>
</p>

<p align="center">
  <sub>Wishy Browse is free and ad-free. A tip keeps the cat fed.</sub><br><br>
  <a href="https://ko-fi.com/wishismachine"><img src="assets/btn-coffee.svg" height="44" alt="Buy Wishy a coffee on Ko-fi"></a>
  &nbsp;
  <a href="https://wishissue.github.io/wishy-apps/donate.html"><img src="assets/btn-support.svg" height="44" alt="Support Wishy Browse"></a>
</p>

> **Heads up:** Wishy Browse is a small independent project built on your TV's system WebView, so some sites may be rough or not work on your device. Please read [Known issues and limits](#known-issues-and-limits) and [tell me](#contact-and-bug-reports) if you hit a problem.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="screenshots"></a>
## <img src="assets/icons/section-screenshots.svg" width="30" height="30" align="top"> Screenshots

<div align="center">
<table align="center">
  <tr>
    <td align="center" width="50%"><b>Home and clock</b><br><img src="images/home.png" width="100%" alt="Home screen with clock and quick access tiles"></td>
    <td align="center" width="50%"><b>Quick menu</b><br><img src="images/menu.png" width="100%" alt="Quick menu with actions"></td>
  </tr>
  <tr>
    <td align="center" width="50%"><b>Privacy protections and search engine</b><br><img src="images/privacy.png" width="100%" alt="Privacy page"></td>
    <td align="center" width="50%"><b>Settings and layout</b><br><img src="images/settings.png" width="100%" alt="Settings page"></td>
  </tr>
  <tr>
    <td align="center" width="50%"><b>Themes</b><br><img src="images/Screenshot_20261027_094636.png" width="100%" alt="Theme picker with nine palettes"></td>
    <td align="center" width="50%"><b>Pointer cursors</b><br><img src="images/Screenshot_20261027_094659.png" width="100%" alt="Cursor picker"></td>
  </tr>
  <tr>
    <td align="center" width="50%"><b>Download manager</b><br><img src="images/downloads.png" width="100%" alt="Download manager"></td>
    <td align="center" width="50%"><b>Side toolbar</b><br><img src="images/wishy%20home.png" width="100%" alt="Home screen with the toolbar on the left"></td>
  </tr>
</table>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="why-wishy"></a>
## <img src="assets/icons/section-why.svg" width="30" height="30" align="top"> Why Wishy?

TV browsers are either awkward to drive with a remote or stuffed with phone-style clutter. Wishy Browse is built for the couch.

- **Made for the remote.** D-pad focus handling, a movable pointer that snaps to links, and keyboard shortcuts if you plug one in.
- **Private by default.** No accounts, no analytics, no crash reporting. The only thing the app sends on its own is one request to GitHub, at most once a day, asking whether a newer version exists (you can switch it off).
- **Tiny.** The app has no engine of its own. It uses the system WebView, so the APK is only a few MB and one file works on every device.
- **Free for real.** No ads, no paywall, no subscription.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="features"></a>
## <img src="assets/icons/section-features.svg" width="30" height="30" align="top"> Features

### Browsing

| Feature | Details |
| --- | --- |
| <img src="assets/icons/remote.svg" width="28" height="28" align="absmiddle">&nbsp; **Remote navigation** | D-pad focus handling, with the pointer snapping to clickable links |
| <img src="assets/icons/pointer.svg" width="28" height="28" align="absmiddle">&nbsp; **Pointer mode** | A smooth on-screen pointer for sites that need a mouse or touch. Choose from an open-source cursor pack, or add your own picture, and pick its size |
| <img src="assets/icons/search.svg" width="28" height="28" align="absmiddle">&nbsp; **Search engines** | DuckDuckGo (default), DuckDuckGo Lite, Startpage, Brave Search, Qwant, Mojeek, Ecosia, Google and Bing |
| <img src="assets/icons/reader.svg" width="28" height="28" align="absmiddle">&nbsp; **Reader view** | Turns an article into clean, distraction-free text (shown in the menu when a page supports it) |
| <img src="assets/icons/find.svg" width="28" height="28" align="absmiddle">&nbsp; **Find in page** | Search the words on the page |
| <img src="assets/icons/bookmarks.svg" width="28" height="28" align="absmiddle">&nbsp; **Bookmarks and page previews** | Save pages and get a preview of each one |
| <img src="assets/icons/desktop.svg" width="28" height="28" align="absmiddle">&nbsp; **Desktop site** | Ask sites for their full desktop version (on by default for new installs) |
| <img src="assets/icons/textsize.svg" width="28" height="28" align="absmiddle">&nbsp; **Text size** | Adjustable page text size |
| <img src="assets/icons/fullscreen.svg" width="28" height="28" align="absmiddle">&nbsp; **Full-screen video** | Expand web video players to full screen with the remote |

### Layout

| Feature | Details |
| --- | --- |
| <img src="assets/icons/toolbar.svg" width="28" height="28" align="absmiddle">&nbsp; **Toolbar position** | Top, bottom, left or right (Settings > Layout). Left and right use a column of icon buttons, and the address opens as a sheet |
| <img src="assets/icons/fsmode.svg" width="28" height="28" align="absmiddle">&nbsp; **Full-screen mode** | Hides the toolbar and the system bars. Bring the toolbar back by dragging in from the edge, pushing the pointer against that edge, pressing `SEARCH`, or holding `MENU`. It floats over the page, so the page is never resized |
| <img src="assets/icons/themes.svg" width="28" height="28" align="absmiddle">&nbsp; **Themes** | Nine palettes (Wishy Blue, Orion, Ocean, Forest, Sunset, Rose, Mono, Grape, Mint), each in Dark, Light, Dusk or AMOLED mode, with a live preview |

### Privacy and blocking

18 protections you can switch on or off one by one on the **Privacy** page, plus **Turn every protection on** in one press. Two more switches are off by default: Lite mode and Safe Browsing.

| Group | What it does |
| --- | --- |
| <img src="assets/icons/blocking.svg" width="28" height="28" align="absmiddle">&nbsp; **Blocking** | Ads and trackers (about 46,000 hosts, plus ad paths on Google, Facebook and X), cookie pop-ups, YouTube ads, empty ad boxes, pop-ups, autoplay |
| <img src="assets/icons/tracking.svg" width="28" height="28" align="absmiddle">&nbsp; **Tracking** | Third-party cookies, tracking links (`utm_`, `fbclid`, `gclid` and similar, plus link pings), referrer, Global Privacy Control and Do Not Track |
| <img src="assets/icons/identity.svg" width="28" height="28" align="absmiddle">&nbsp; **Identity** | Fingerprint protection (canvas noise, graphics card name, audio, battery, memory and CPU details), a common browser identity, WebRTC leak blocking (off by default, because it stops video calls) |
| <img src="assets/icons/connection.svg" width="28" height="28" align="absmiddle">&nbsp; **Connection** | Upgrade `http://` pages to HTTPS when the site supports it |
| <img src="assets/icons/device.svg" width="28" height="28" align="absmiddle">&nbsp; **Device** | Block location, don't save passwords or forms, ask before downloading, wipe data at exit |
| <img src="assets/icons/optional.svg" width="28" height="28" align="absmiddle">&nbsp; **Optional** | **Lite mode** (no images, for weak TVs) and **Safe Browsing** (off by default: it warns about phishing and malware but sends short address hashes to Google) |

- <img src="assets/icons/shields.svg" width="28" height="28" align="absmiddle">&nbsp; **Shields per site:** one switch turns the ad layer off for a site that breaks.
- **Clear browsing data now:** cookies, storage, cache, history and previews in one go.
- **YouTube:** ad data is removed from the page before the player sees it, on every path it can arrive by, with a skip-and-mute fallback and a clean-up of the "ad blockers are not allowed" pop-up.
- **No blocker can promise every ad.** YouTube changes its code often, so expect to need updates.

### <img src="assets/icons/downloads.svg" width="28" height="28" align="absmiddle"> Downloads

A built-in OkHttp download manager that runs as a foreground service, so transfers continue when you leave the app: pause, resume (also after a dropped connection), cancel, retry, and a progress notification. Files go to your Downloads folder, and nothing starts without your OK while **Ask before downloading** is on. Cookies are read at request time and never stored, each redirect only gets its own cookies, and https-to-http redirects are refused.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="finding-your-way-around"></a>
## <img src="assets/icons/section-controls.svg" width="30" height="30" align="top"> Finding your way around

| Control | What it does |
| --- | --- |
| **D-pad** | Move focus, or move the pointer when Pointer mode is on. **OK** clicks |
| **Pointer button** (toolbar) | Turn Pointer mode on or off |
| **`SEARCH`** or **F6** | Open the address bar |
| **Hold `MENU`** | Open the quick menu (and show the toolbar in full-screen mode) |
| **Back** | Back a page |
| **Alt + Left / Right** | Back and forward (keyboard) |
| **Ctrl + F** | Find in page (keyboard) |
| **Ctrl + Shift + C** | Copy link (keyboard) |
| **Home / End** | Page up / page down (keyboard) |
| **Shields** (toolbar) | Turn ad blocking off or on for the current site |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="getting-started"></a>
## <img src="assets/icons/section-start.svg" width="30" height="30" align="top"> Getting started

### Easiest: download the APK

Grab the latest APK from the [Releases page](https://github.com/wishissue/WishyBrowser/releases). There is one universal file for every device. Copy it to your TV or box (USB drive, a file-transfer app, or `adb`) and open it. Android will ask you to allow installs from that app the first time.

### Install over `adb`

```bash
adb connect <tv-ip-address>:5555
adb install -r WishyBrowser.apk
```

### Build it yourself

Requirements: **Android Studio** with the Android SDK, and **JDK 17 or newer** (the GitHub workflow uses JDK 21).

```bash
git clone https://github.com/wishissue/WishyBrowser.git
cd WishyBrowser

./gradlew assembleDebug      # debug APK
./gradlew assembleRelease    # shrunk release APK
```

Finished APKs are also copied to `output/` and `dist/` (both git-ignored).

### Release signing

Updates only install over an existing copy when both APKs are signed with the same key. Create a key once and keep it safe:

```bash
keytool -genkeypair -v -keystore wishy.jks -alias wishy -keyalg RSA -keysize 4096 -validity 10000
```

Locally, provide `WISHY_KEYSTORE`, `WISHY_KEYSTORE_PASSWORD`, `WISHY_KEY_ALIAS` and `WISHY_KEY_PASSWORD` as environment variables or in `~/.gradle/gradle.properties` (your user-level file, **never** the one in this repository). On GitHub, add the repository secrets `WISHY_KEYSTORE_BASE64` (`base64 -w0 wishy.jks`), `WISHY_KEYSTORE_PASSWORD`, `WISHY_KEY_ALIAS` and `WISHY_KEY_PASSWORD`. Without them the debug key is used. Never commit the keystore, its Base64 form or its password.

### Let GitHub build it for you

The **Build APK** workflow (`.github/workflows/build.yml`) builds a universal APK on every push and pull request, writes a SHA-256 checksum for each file, and attaches both to a GitHub Release when you push a version tag:

```bash
git tag v4.3.1
git push origin v4.3.1
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="compatibility"></a>
## <img src="assets/icons/section-compat.svg" width="30" height="30" align="top"> Compatibility

- **Android 7.0 (API 24) and newer.** Built against API 37, targeting API 36.
- **Android TV, Fire TV, projectors and generic TV boxes.** The app declares itself for both the Leanback launcher and the normal launcher, and does not require a touchscreen, camera or microphone, so it installs on devices that lack them.
- **Landscape only.** The app is designed for a TV screen.
- **System WebView.** Website compatibility depends on the Android System WebView version on your device. Streaming services that need specific DRM may vary by hardware.
- **Permissions:**
  - Internet and network state, to browse.
  - Camera and microphone, only asked for at the moment a site requests them (for example a video call).
  - A foreground service and notifications, for download progress.
  - Storage write access on Android 8 to 9 only, to save downloads (newer versions save without it).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="whats-stored-and-what-isnt"></a>
## <img src="assets/icons/section-stored.svg" width="30" height="30" align="top"> What's stored, and what isn't

- **No accounts, no cloud sync, no analytics, ad or crash-reporting SDKs.** Android backup is switched off for the app, and the system WebView's usage metrics are switched off.
- **Browsing data stays on your device:** bookmarks, history, page previews, settings and your downloads list. **Clear browsing data now** removes cookies, storage, cache, history and previews, and **Wipe data at exit** does it every time the app closes and starts.
- **Safe Browsing is off by default,** so nothing about the pages you visit is sent to Google. Turn it on in the Privacy page if you want phishing and malware warnings and accept the trade-off.
- **Encrypted DNS** can't be set per app on Android. Turn on Private DNS in your TV's system settings if you want it.
- **Two things the app does on its own:** once a day it asks GitHub for the latest release tag (nothing is downloaded, no device or user information is sent, and you can switch it off under *Settings > Updates*), and it shows a small, dismissible "buy me a coffee" card one month after you first use it and then every three months.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="updates-and-releases"></a>
## <img src="assets/icons/section-updates.svg" width="30" height="30" align="top"> Updates and releases

When a newer release exists, Wishy Browse shows one card telling you about it. It **only informs**: nothing is downloaded or installed for you, so get the new APK from the [Releases page](https://github.com/wishissue/WishyBrowser/releases) and install it over the old one. This works as long as both are signed with the same key (see [Release signing](#release-signing)).

Publish releases with tags like `v4.3.1`: the app compares the tag number with its own version.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="under-the-hood"></a>
## <img src="assets/icons/section-hood.svg" width="30" height="30" align="top"> Under the hood

| Layer | Choice |
| --- | --- |
| **Language** | Kotlin (Kotlin 2.4.20, built into Android Gradle Plugin 9.4.1) |
| **UI** | Jetpack Compose with Material 3 Expressive, Plus Jakarta Sans for the interface and Bagel Fat One for the app name |
| **Engine** | The system Android WebView (since 4.0.0), with document-start scripts through `androidx.webkit` |
| **Ad and privacy layer** | A host list of about 46,000 entries (`blocklist.txt`), request rules in `AdBlock.kt`, and the injected scripts `adblock.js`, `privacy.js` and `wishy.js` |
| **Downloads** | OkHttp 4.12 in a foreground service |
| **Pointer** | A native `PointerView` drawn on top of the page |
| **Tests** | `tools/adblock-test`: a simulated-browser check of `adblock.js` against YouTube-shaped data, and a plain-JVM check of the request rules |

### Where things live

| Path | Responsibility |
| --- | --- |
| `app/src/main/java/org/wishy/browser/` | Browser controller, engine and privacy options, downloads, preferences, ad-block rules, pointer, updates |
| `.../ui/` | Home screen, menu, find bar, overlays, notifications, components |
| `.../ui/pages/` | Privacy, Shields, Downloads, Library (bookmarks, themes, cursors, settings) and About pages |
| `.../ui/theme/` | Palettes and the Wishy brand design |
| `app/src/main/assets/` | `blocklist.txt`, the three scripts, and the cursor pack |
| `tools/adblock-test/` | Ad-blocking tests (see its README) |

### Developer notes

- **Toolchain:** Gradle wrapper, Android Gradle Plugin 9.4.1, Kotlin 2.4.20, Compose BOM 2026.09.00, compile SDK 37, target SDK 36, min SDK 24.
- **Run the ad-block tests:** `cd tools/adblock-test && npm install && npm test`. After changing the ad layer, still watch a few videos on a real device.
- **YouTube changes its code often.** When it does, add the new data shape to `tools/adblock-test/fixtures/yt.js` first, watch the test fail, then fix `adblock.js`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="known-issues-and-limits"></a>
## <img src="assets/icons/section-issues.svg" width="30" height="30" align="top"> Known issues and limits

- **Site compatibility depends on the system WebView** on your device. An old or missing WebView update can break modern sites.
- **Ad blocking is not perfect.** YouTube in particular changes its code often, so ads can come back until the next update. If a site breaks, turn Shields off for it.
- **Not available yet:** `blob:` downloads (files a page builds in memory) and installing APKs from the browser.
- **Block WebRTC leaks** stops video calls, which is why it is off by default.
- **Lite mode** hides images to load pages faster on weak TVs, and is off by default.
- **Streaming services** that need specific DRM may not play on every device.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="support-the-project"></a>
## <img src="assets/icons/section-support.svg" width="30" height="30" align="top"> Support the project

Wishy Browse is free, has no ads and no tracking, and is built in spare time. If it is useful to you, a tip helps me keep it going. It is completely optional.

<p align="center">
  <a href="https://ko-fi.com/wishismachine"><img src="assets/btn-coffee.svg" height="48" alt="Buy Wishy a coffee on Ko-fi"></a>
  &nbsp;
  <a href="https://wishissue.github.io/wishy-apps/donate.html"><img src="assets/btn-support.svg" height="48" alt="Support Wishy Browse"></a>
</p>

Not able to donate? Starring the repo and sharing it with a friend helps just as much.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="contact-and-bug-reports"></a>
## <img src="assets/icons/section-contact.svg" width="30" height="30" align="top"> Contact and bug reports

Something not working on your TV? I want to hear about it.

- **Report a bug or ask a question:** open an issue at [github.com/wishissue/WishyBrowser/issues](https://github.com/wishissue/WishyBrowser/issues)
- **Contact me directly:** [github.com/wishissue](https://github.com/wishissue)

A good bug report includes:
- your TV or box model and Android version,
- the address of the site that failed,
- what you did and what happened instead,
- a screenshot or photo if possible,
- the log, if you can get it: `adb logcat -d | grep -i -E "wishy|AndroidRuntime"`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<a id="credits-and-licenses"></a>
## <img src="assets/icons/section-credits.svg" width="30" height="30" align="top"> Credits and licenses

- **Code:** [GNU General Public License v3.0](LICENSE)
- **Libraries:** AndroidX, Jetpack Compose, Material 3, `androidx.webkit` and OkHttp (Apache-2.0)
- **Icons:** [Material Symbols](https://fonts.google.com/icons) Rounded (Apache-2.0), used in the banner and tiles under `assets/`. License copy: [`assets/icons/LICENSE-MaterialSymbols.txt`](assets/icons/LICENSE-MaterialSymbols.txt)
- **Fonts:** Plus Jakarta Sans and Bagel Fat One (SIL OFL 1.1, see [`OFL-PlusJakartaSans.txt`](OFL-PlusJakartaSans.txt))
- **Pointer cursors:** Bibata, XCursor Pro, Phinger, Capitaine and Vimix, each under its own license. See [`CURSOR_CREDITS.md`](CURSOR_CREDITS.md)
- **App and design:** made by [WishIssue](https://github.com/wishissue) (including the Wishy Blue palette and typography)

See [`NOTICE.md`](NOTICE.md) and [`CURSOR_CREDITS.md`](CURSOR_CREDITS.md) for the full accounting. The changelog is in [`CHANGELOG.md`](CHANGELOG.md).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <img src="assets/divider-light.svg" alt="" width="100%">
  </picture>
</p>

<p align="center">
  <b>Wishy Browse: the web, on your TV.</b><br>
  <a href="https://github.com/wishissue/WishyBrowser">GitHub repository</a> ·
  <a href="https://github.com/wishissue/WishyBrowser/releases">Releases</a> ·
  <a href="https://github.com/wishissue/WishyBrowser/issues">Issues</a>
</p>
