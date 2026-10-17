# OTT-play documentation wiki

[Русский](https://github.com/open-ott-play/ottplay-foss/wiki/Home-RU) · [README](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/README.md) · [All interface languages](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/readme/README.md)

This is the versioned documentation home in the source repository. GitHub can
render these Markdown pages directly; maintaining them here keeps the instructions,
diagrams and tests in the same review as the code. The separate [GitHub Wiki](https://github.com/open-ott-play/ottplay-foss/wiki)
is exported from these sources and identifies its source revision on each page.
See the [publishing instructions](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/wiki-publishing.md).

## Start and install

- [English practical guide](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/README.md) and [Russian practical guide](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/README.ru.md).
- [Localized quick starts for all 88 interface languages](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/readme/README.md).
  These reuse translated UI captions and navigation steps. They are not 88
  translated engineering manuals; detailed guides are maintained in EN/RU.
- [Android Full/API 22 packages and updates](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/android-distributions.md),
  [Android build](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/android/README.md) and [Capacitor iOS/Android](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/capacitor-mobile.md).
- [Desktop delivery on macOS](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/macos-local-delivery.md),
  [Tauri signing/updater](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/tauri-updater-notarize.md) and
  [local HTTP instances](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/local-http-deployment.md).

## Process and results

- [Browser qualification and candidate verification](https://github.com/open-ott-play/ottplay-foss/wiki/browser-compatibility)
  ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/browser-compatibility-RU)): configured targets, colorful diagrams,
  exact-package checks and the separate local results.

- [Implementation report and colored diagrams](https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report)
  ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-RU)): reviewed changes, fixed regressions,
  measured output and remaining release gates.

## Use the new capabilities

- [Feature delivery and platform boundaries](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery)
  ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-RU)).
- [Quality ceilings, explicit live backups and bounded recovery](https://github.com/open-ott-play/ottplay-foss/wiki/playback-stream-policy)
  ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/playback-stream-policy-RU)).
- [Manual XMLTV binding and classic accessibility](https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility)
  ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-RU)).
- [Hosted picture-and-sound check](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check)
  ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-RU)): **Information → Audio → Play**,
  expected tones, hosting diagram and return to live TV. The clip is fetched
  on demand, requires internet and is absent from player packages.
  The separate online moving-pattern demo is silent.
- [Xtream movie/series library](https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media) ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU)).
- [Same-source player handoff](https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff) ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU)).
- [Local settings journal and recovery](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery) ([Русский](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU)).
- [Reliable control, resumable profiles and handoff](https://github.com/open-ott-play/ottplay-control-server/blob/9b28c08eefca3948c78336e7e16a45e6fc492e31/docs/reliable-control.md)
  ([Русский](https://github.com/open-ott-play/ottplay-control-server/blob/9b28c08eefca3948c78336e7e16a45e6fc492e31/docs/reliable-control.ru.md)).
  Requires a matching controller/CLI revision and configured permissions.
- [Semantic audio/subtitle preferences in native Android](https://github.com/open-ott-play/ottplay-android/blob/be0d8008c75b0badede7022dbb9096e11914227f/docs/TRACK-PREFERENCES.md)
  ([Русский](https://github.com/open-ott-play/ottplay-android/blob/be0d8008c75b0badede7022dbb9096e11914227f/docs/TRACK-PREFERENCES.ru.md)).
  The native Kotlin application is separate from this repository's Capacitor APKs.

## Configure sources and inspect problems

- [Plex sign-in and playback](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/plex-provider.md), [server-side media library](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/synology-library.md),
  [guide architecture](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/guide-architecture.md) and [hosted EPG diagnostics](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/hosted-epg-diagnostics.md).
- [Interface settings](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/interface-settings.md), [design history and credits](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/interface-history.md)
  and [language catalogs/keyboards](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/localization.md).
- [Remote workbench](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/remote-workbench.md), [runtime diagnostics](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/runtime-debug.md)
  and [diagnostic consent, redaction and retention](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/diagnostic-security.md).
- [Native device checklist](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/mode-b-device-smoke.md), [Tauri device checklist](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/mode-b-tauri-smoke.md)
  and [browser window controls](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/browser-window-controls.md).

- [Measured feature cost](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size), raw evidence and SVG chart.

## Develop and release

- [Architecture and ownership](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/architecture.md), [playback sessions](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/playback-session-architecture.md)
  and [classic ES5 build](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/build-pipeline.md).
- [Runtime asset names](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/asset-layout.md), [release policy](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/RELEASING.md),
  [release operator runbook](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/release-workflow.md) and [RC fuzzing](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/FUZZING.md).
- [Privacy policy](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/privacy-policy.md) and [MIT license](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/LICENSE).

For documentation changes, run `npm run docs:generate` when a UI caption or
quick-start template changes, then `npm run check:docs`. Keep EN/RU guides paired,
keep capability restrictions next to claims, and distinguish local validation
from physical device testing. Diagrams are reviewable repository assets; see
[the guide binding SVG](https://github.com/open-ott-play/ottplay-foss/blob/eacb6a64a81e0eb7c37e79d18d1771690982d7b4/docs/images/guide-binding.svg) and the diagrams linked from
the feature guides. The checker validates relative file destinations, not remote
website uptime or every Markdown heading anchor.

---

Source revision: [eacb6a64](https://github.com/open-ott-play/ottplay-foss/tree/eacb6a64a81e0eb7c37e79d18d1771690982d7b4). This documentation may describe changes awaiting release; use the matching build.
