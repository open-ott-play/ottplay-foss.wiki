<a id="xtream-movies-and-series"></a>

# Film e serie Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Miglioramenti](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-it)

Configurare il fornitore Xtream e caricare il suo catalogo in diretta, quindi aprire la libreria multimediale. **Movies** e **Series** sono radici separate caricate su richiesta: aprire la libreria non scarica entrambi i cataloghi. Aprire una serie carica i dettagli degli episodi. Il parser Xtream esistente nel nucleo condiviso crea identità e URL dei flussi; l'adattatore classico gestisce solo presentazione e durata delle richieste.

Ogni selezione risolve nuovamente la propria richiesta stabile rispetto all'account corrente. Gli elementi salvati omettono l'URL autenticato del flusso. Un elemento rimosso non può essere ripristinato dalla riga risolta in precedenza dall'adattatore. Sostituire credenziali/fornitore o chiudere il contesto proprietario annulla il lavoro in sospeso; le risposte obsolete non possono riempire la schermata dell'account successivo. Nomi e immagini forniti restano dati del fornitore.

```mermaid
sequenceDiagram
  actor Viewer as Spettatore
  participant Library as Libreria
  participant Adapter as Adattatore
  participant API as API Xtream
  Viewer->>Library: Film / Serie
  Library->>Adapter: Caricare la radice selezionata
  Adapter->>API: Autenticare + catalogo selezionato
  API-->>Library: Metadati stabili dell'elemento
  Viewer->>Library: Riprodurre elemento / episodio
  Library->>Adapter: Risolvere il riferimento corrente
  Adapter->>API: Catalogo corrente / dettagli della serie
  API-->>Adapter: Elemento attualmente riproducibile
  Adapter-->>Library: URL in memoria, di proprietà dell'account corrente
```

Il fornitore deve consentire le richieste del client (CORS o trasporto nativo configurato) e il dispositivo deve supportare i contenuti restituiti. Non si tratta di un catalogo offline, una migrazione tra account, un aggiramento DRM o un nuovo transcodificatore. Mantenere il catalogo aggiornato richiede una richiesta alla selezione. Gli errori sono segnalati tramite il messaggio localizzato esistente della libreria; risultati non disponibili non avviano la riproduzione.

Eseguire `node tests/test_xtream_media.cjs` per radici su richiesta, credenziali codificate, richieste salvate senza segreti, elementi rimossi e annullamento della sorgente, e `node tests/test_provider_drivers.cjs` per l'effettivo ciclo di vita del fornitore.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
