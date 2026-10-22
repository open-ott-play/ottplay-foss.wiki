<a id="xtream-movies-and-series"></a>

# Películas y series de Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Mejoras](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-es)

Configure el proveedor Xtream y cargue su catálogo en directo; después abra la Biblioteca multimedia. **Movies** y **Series** son raíces separadas que se cargan bajo demanda: abrir la biblioteca no descarga ambos catálogos. Al abrir una serie se cargan los detalles de sus episodios. El analizador Xtream existente del núcleo compartido crea identidades y URL de flujo; el adaptador clásico solo gestiona la presentación y la duración de las solicitudes.

Cada selección vuelve a resolver su solicitud estable contra la cuenta actual. Los elementos guardados omiten la URL autenticada del flujo. Un elemento eliminado no puede recuperarse de la fila que el adaptador resolvió anteriormente. Cambiar credenciales/proveedor o cerrar el contexto propietario cancela el trabajo pendiente; las respuestas obsoletas no pueden llenar la pantalla de la siguiente cuenta. Los nombres e imágenes suministrados por el proveedor siguen siendo datos del proveedor.

```mermaid
sequenceDiagram
  actor Viewer as Espectador
  participant Library as Biblioteca
  participant Adapter as Adaptador
  participant API as API de Xtream
  Viewer->>Library: Películas / Series
  Library->>Adapter: Cargar raíz seleccionada
  Adapter->>API: Autenticar + catálogo seleccionado
  API-->>Library: Metadatos estables del elemento
  Viewer->>Library: Reproducir elemento / episodio
  Library->>Adapter: Resolver referencia actual del elemento
  Adapter->>API: Catálogo actual / detalles de la serie
  API-->>Adapter: Elemento reproducible actual
  Adapter-->>Library: URL en memoria, de la cuenta actual
```

El proveedor debe permitir las solicitudes del cliente (CORS o el transporte nativo configurado), y el dispositivo debe admitir los medios devueltos. Esto no es un catálogo sin conexión, una migración entre cuentas, una forma de eludir DRM ni un nuevo transcodificador. Mantener actualizado el catálogo requiere una solicitud al seleccionar. Los errores se notifican mediante el error localizado existente de la biblioteca; los resultados no disponibles no inician la reproducción.

Ejecute `node tests/test_xtream_media.cjs` para comprobar raíces bajo demanda, credenciales codificadas, solicitudes guardadas sin secretos, elementos eliminados y cancelación de la fuente, y `node tests/test_provider_drivers.cjs` para el ciclo de vida real del proveedor.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
