<a id="recoverable-multi-key-settings"></a>

# Ajustes recuperables de varias claves

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Mejoras](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-es)

Los lotes localStorage compatibles usan `ottplaySettingsJournalV1`, un diario interno de deshacer excluido de exportaciones, cargas útiles de la nube y enumeraciones normales de ajustes. Antes de modificar los ajustes, el escritor registra la cadena anterior/nueva de cada clave (o null), vuelve a leer el diario, escribe y verifica el lote y después elimina el diario como punto de confirmación. Los cambios en ejecución solo se publican mientras siga vigente el propietario de ajustes capturado. Una importación no borra claves ajenas al lote.

La migración del PIN parental conserva en memoria el valor original exacto para comprobar conflictos, pero solo escribe su sustituto protegido como valor de reversión. Una importación fallida o una recuperación interrumpida no debe restaurar un PIN antiguo legible. El formato del diario sigue siendo la versión 1. Consulte [migración del PIN y limitaciones](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/parental-pin-storage.md) antes de actualizar o restaurar ajustes antiguos.

```mermaid
flowchart LR
  A[Capturar valores antiguos y nuevos] --> B[Escribir y releer diario de deshacer]
  B --> C[Escribir y verificar ajustes]
  C --> D[Eliminar diario: confirmar]
  B -. interrumpido .-> R[Próximo inicio: reversión protegida]
  C -. interrumpido .-> R
  R -->|éxito| H[Cargar ajustes]
  R -->|fallo| Q[Recuperación: ajustes bloqueados]
  Q -->|Reintentar| R
  Q -->|Borrado confirmado| X[Borrar ajustes del reproductor y recargar]
  D --> P[Publicar valores actuales de ejecución]
```

El arranque recupera los ajustes antes de cargarlos. Solo restaura un valor anterior si el valor almacenado aún coincide con el nuevo valor de ese lote, conservando así una modificación externa posterior. Valida el diario y la titularidad durante toda la recuperación. Un diario fallido o corrupto abre una pantalla de recuperación antes de iniciar el reproductor. No se cargan ajustes parciales de la cuenta ni valores de respaldo obsoletos de cookies; las escrituras normales de ajustes siguen bloqueadas. **Retry** repite la recuperación protegida y solo recarga tras completarla correctamente. **Clear settings** exige una segunda confirmación explícita; Cancel/Back mantiene los datos intactos. Borra localStorage del origen y las cookies registradas del reproductor en su ruta raíz. No modifica cookies ajenas. Un marcador de restablecimiento persistente y una lista de respaldo permitida vacía evitan que cookies antiguas no registradas recuperen ajustes, incluso si localStorage deja de estar disponible; las nuevas escrituras de respaldo se añaden a esa lista. La barrera del diario solo se retira después de verificar la política de restablecimiento y el borrado. Un fallo mantiene la pantalla y la barrera. Tab, flechas y Enter del teclado y las teclas del mando funcionan antes de la inicialización normal de la interfaz. Nada se restablece automáticamente y la pantalla nunca muestra el contenido del diario. Si es necesario, guarde privadamente el almacenamiento original para diagnosticarlo antes de elegir Clear settings. Límites del diario: 16 000 entradas y 2 MiB de texto serializado.

![Recuperación protegida al iniciar y flujo de restablecimiento explícito](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/settings-recovery.svg)

**Límite de la garantía:** un escritor y un almacenamiento localStorage nativo compatible. Los navegadores no ofrecen comparación e intercambio atómicos entre pestañas. No ejecute importaciones simultáneas en varias ventanas; esto no es una transacción entre pestañas ni una base de datos. La durabilidad frente a cortes de energía depende del almacenamiento del navegador/SO. Los adaptadores de cookies/sesión/dispositivos personalizados mantienen una reversión protegida de mejor esfuerzo; no obtienen un diario persistente. No hay una transacción distribuida con el controlador remoto u otro reproductor.

El diario contiene temporalmente valores de ajustes antiguos/nuevos, posiblemente incluidas credenciales del proveedor, en el mismo almacenamiento de origen que ya los guarda. No es telemetría y no debe copiarse en informes públicos de errores. Un fallo de cuota al preparar el diario detiene el proceso antes de escribir. No elimine un diario pendiente solo para ocultar una importación fallida: descartaría su información de recuperación.

Ejecute `node tests/test_settings_journal.cjs`, `node tests/test_settings_store.cjs`, `node tests/test_local_settings_backup.cjs` y `node tests/test_cloud_settings_session.cjs`. Las pruebas reinician desde instantáneas de escrituras interrumpidas, interrumpen la propia recuperación, conservan valores ajenos y ejercitan fallos de cuota/corrupción/reentrada. También cubren lecturas/escrituras aisladas, la protección real al comienzo del arranque, reintentos tras un fallo temporal de almacenamiento, confirmación explícita de restablecimiento, entrada por teclado/mando, restablecimientos interrumpidos, borrado de cookies rechazado, cookies ajenas limitadas a una ruta y respaldos nativos/de cookies tras restablecer. El cargador temprano del idioma HTML respeta la misma lista permitida de restablecimiento.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
