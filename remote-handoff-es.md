<a id="explicit-playback-handoff"></a>

# Transferencia explícita de reproducción

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Mejoras](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-es)

Con el reproductor y la CLI de control actualizados, ejecute `ott handoff SOURCE TARGET`. El origen sigue reproduciendo. El destino necesita la misma fuente/cuenta configurada y un ID de canal estable y único. Las referencias de canal son huellas locales versionadas, nunca los ID de elemento sin procesar del proveedor. Las filas M3U clásicas usan la URL exacta del flujo únicamente como entrada del hash local. Por ello, las URL firmadas o reescritas de forma independiente no coinciden, por seguridad. No se realizan coincidencias aproximadas por nombre ni se transfieren credenciales o URL reproducibles. La versión 1 admite directo/archivo para M3U, Xtream y Stalker; no admite VOD/series ni sincronización continua del historial de reproducción.

`playback_handoff_export` acepta parámetros vacíos y devuelve `data.handoff`:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

Las referencias de archivo usan `kind: "archive"` y un `archive_start` entero (posición actual de reproducción en segundos Unix). `playback_handoff_import` solo acepta `{"handoff": ...}`. Antes de enviar la orden, el destino comprueba la identidad del catálogo, la disponibilidad del archivo, las políticas parentales/de quiosco y la titularidad actual del control. Resuelve los flujos mediante su propio proveedor. Una importación aceptada devuelve `{"status":"ok","data":{"dispatched":true,"kind":"live"}}`. El envío no confirma que el vídeo se haya decodificado ni que se oiga sonido por HDMI.

Los rechazos exponen únicamente un código de error: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. Las referencias tienen límites; el receptor rechaza campos adicionales. Use permisos de operador con alcance limitado para exportar/importar y proteja la conexión con el controlador. La identidad de la fuente es una clave opaca de coincidencia, no una credencial de acceso transferible.

Ejecute `node tests/test_remote_handoff.cjs`. Consulte la [guía de control](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md) para la autenticación, los resultados y el comportamiento del TTL de las órdenes.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
