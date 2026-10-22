# Recoverable multi-key settings

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Improvements](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery)

Supported localStorage batches use `ottplaySettingsJournalV1`, an internal undo
journal excluded from export, cloud payloads and ordinary setting enumeration.
Before mutating settings, the writer records each key's rollback/new string
(or null), reads the journal back, writes and verifies the batch, then removes
the journal as its commit point. Runtime changes publish only while the captured
settings owner remains current. Unrelated keys are not cleared by an import.

Parental PIN migration keeps the exact original value in memory for conflict
checks, but writes only its protected replacement as the rollback value. A failed
import or interrupted recovery must not restore a readable legacy PIN. The journal
format remains version 1. See [PIN migration and limitations](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/parental-pin-storage.md)
before updating or restoring older settings.

```mermaid
flowchart LR
  A[Capture old and new values] --> B[Write and read back undo journal]
  B --> C[Write and verify settings]
  C --> D[Remove journal: commit]
  B -. interrupted .-> R[Next bootstrap: guarded undo]
  C -. interrupted .-> R
  R -->|success| H[Hydrate settings]
  R -->|failure| Q[Recovery screen: settings blocked]
  Q -->|Retry| R
  Q -->|Confirmed clear| X[Clear player settings and reload]
  D --> P[Publish current runtime values]
```

Bootstrap recovers before hydrating settings. It restores an old value only
while the stored value still equals this batch's new value, preserving a later
foreign edit. It validates the journal and ownership throughout recovery.
A failed or corrupt journal opens a recovery screen before the player starts.
No partial account settings or stale cookie fallback values are loaded, and
ordinary setting writes remain blocked. **Retry** repeats the guarded recovery
and reloads only after success. **Clear settings** requires a second explicit
confirmation; Cancel/Back leaves data intact. It clears origin localStorage and
the recorded player cookies at their root path. Foreign cookies are left alone.
A persistent reset marker and empty fallback allowlist prevent unrecorded legacy
cookies from reviving settings, including when localStorage becomes unavailable;
new fallback writes enter the allowlist. The journal barrier is removed only
after the reset policy and deletion are verified. Failure keeps the recovery
screen and barrier. Keyboard Tab/arrows/Enter and
device remote keys work before normal UI initialization. Nothing is reset
automatically, and the screen never prints journal contents. If needed, preserve
the original storage privately for diagnosis before choosing Clear settings.
Journal limits: 16,000 entries and 2 MiB serialized text.

![Guarded startup recovery and explicit reset flow](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/settings-recovery.svg)

**Guarantee boundary:** one writer, one supported native localStorage backing
store. Browsers provide no atomic compare-and-swap across tabs. Do not run
concurrent imports in multiple windows; this is not a multi-tab transaction or
database. Power-loss durability is limited by the browser/OS storage itself.
Cookie/session/custom device adapters keep guarded best-effort rollback; they
do not gain persistent journaling. There is no distributed transaction with
the remote controller or another player.

The journal temporarily contains old/new setting values, potentially including
provider credentials, in the same origin storage that already holds them.
It is not telemetry and must not be copied into public bug reports. Quota failure
while preparing the journal stops before writes. Do not remove a pending journal
just to hide a failed import; that discards its recovery information.

Run `node tests/test_settings_journal.cjs`, `node tests/test_settings_store.cjs`,
`node tests/test_local_settings_backup.cjs` and
`node tests/test_cloud_settings_session.cjs`. Tests restart from snapshots of
interrupted writes, interrupt recovery itself, preserve foreign values and
exercise quota/corruption/reentrancy failures. Recovery tests also cover
quarantined reads/writes, the actual early startup guard, retry after a temporary
storage failure, explicit reset confirmation, keyboard/remote input, interrupted
resets, rejected cookie deletion, foreign path-scoped cookies, and native/cookie
fallbacks after a reset. The early HTML language loader follows the same reset
allowlist.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
