<a id="explicit-playback-handoff"></a>

# Passaggio esplicito della riproduzione

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Miglioramenti](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-it)

Con il lettore e la CLI di controllo aggiornati, eseguire `ott handoff SOURCE TARGET`. La sorgente continua a riprodurre. La destinazione richiede la stessa sorgente/account configurata e un ID di canale stabile e univoco. I riferimenti ai canali sono impronte locali con versione, mai ID grezzi degli elementi del fornitore. Le righe M3U classiche usano l'URL esatto del flusso solo come input dell'hash locale. Gli URL firmati o riscritti indipendentemente non vengono quindi associati, per sicurezza. Non si effettuano corrispondenze approssimative per nome e non si trasferiscono credenziali o URL riproducibili. La versione 1 supporta diretta/archivio per M3U, Xtream e Stalker; VOD/serie e sincronizzazione continua della cronologia non sono supportati.

`playback_handoff_export` accetta parametri vuoti e restituisce `data.handoff`:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

I riferimenti all'archivio usano `kind: "archive"` e un `archive_start` intero (punto di riproduzione corrente in secondi Unix). `playback_handoff_import` accetta solo `{"handoff": ...}`. Prima di inoltrare il comando, la destinazione verifica identità del catalogo, disponibilità dell'archivio, regole parentali/chiosco e titolarità corrente del controllo. Risolve i flussi tramite il proprio fornitore. Un'importazione accettata restituisce `{"status":"ok","data":{"dispatched":true,"kind":"live"}}`. L'inoltro non conferma né la decodifica video né un suono HDMI udibile.

I rifiuti espongono soltanto un codice di errore: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. I riferimenti hanno limiti; il ricevitore rifiuta campi aggiuntivi. Usare autorizzazioni di operatore limitate per esportazione/importazione e proteggere la connessione al controller. L'identità della sorgente è una chiave opaca di corrispondenza, non una credenziale di accesso trasferibile.

Eseguire `node tests/test_remote_handoff.cjs`. Consultare la [guida al controllo](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md) per autenticazione, esiti e comportamento del TTL dei comandi.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
