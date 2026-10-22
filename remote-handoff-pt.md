<a id="explicit-playback-handoff"></a>

# Transferência explícita da reprodução

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Melhorias](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pt)

Com o leitor e a CLI de controlo atualizados, execute `ott handoff SOURCE TARGET`. A origem continua a reproduzir. O destino precisa da mesma fonte/conta configurada e de um ID de canal estável e único. As referências de canal são impressões digitais locais com versão, nunca IDs brutos dos itens do fornecedor. As linhas M3U clássicas usam o URL exato do fluxo apenas como entrada do hash local. Por segurança, URLs assinados ou reescritos de forma independente não correspondem. Não há correspondência aproximada por nome nem transferência de credenciais ou URLs reproduzíveis. A versão 1 suporta direto/arquivo para M3U, Xtream e Stalker; VOD/séries e sincronização contínua do histórico não são suportados.

`playback_handoff_export` aceita parâmetros vazios e devolve `data.handoff`:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

As referências de arquivo usam `kind: "archive"` e um `archive_start` inteiro (posição atual da reprodução em segundos Unix). `playback_handoff_import` aceita apenas `{"handoff": ...}`. Antes de enviar a ordem, o destino verifica a identidade do catálogo, disponibilidade do arquivo, políticas parentais/de quiosque e titularidade atual do controlo. Resolve os fluxos através do seu próprio fornecedor. Uma importação aceite devolve `{"status":"ok","data":{"dispatched":true,"kind":"live"}}`. O envio não confirma vídeo descodificado nem som HDMI audível.

As rejeições expõem apenas um código de erro: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. As referências têm limites; o recetor rejeita campos adicionais. Use permissões de operador limitadas para exportação/importação e proteja a ligação ao controlador. A identidade da fonte é uma chave opaca de correspondência, não uma credencial de acesso transferível.

Execute `node tests/test_remote_handoff.cjs`. Consulte o [guia de controlo](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md) para autenticação, resultados e comportamento do TTL das ordens.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
