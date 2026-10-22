<a id="xtream-movies-and-series"></a>

# Filmes e séries Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Melhorias](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pt)

Configure o fornecedor Xtream e carregue o seu catálogo em direto; depois abra a biblioteca multimédia. **Movies** e **Series** são raízes separadas carregadas a pedido: abrir a biblioteca não descarrega ambos os catálogos. Abrir uma série carrega os detalhes dos episódios. O analisador Xtream existente no núcleo partilhado cria identidades e URLs de fluxos; o adaptador clássico apenas gere a apresentação e a duração dos pedidos.

Cada seleção volta a resolver o seu pedido estável na conta atual. Os itens guardados omitem o URL autenticado do fluxo. Um item removido não pode ser recuperado da linha anteriormente resolvida pelo adaptador. Substituir credenciais/fornecedor ou fechar o contexto proprietário cancela o trabalho pendente; respostas desatualizadas não podem preencher o ecrã da conta seguinte. Os nomes e imagens fornecidos continuam a ser dados do fornecedor.

```mermaid
sequenceDiagram
  actor Viewer as Espectador
  participant Library as Biblioteca
  participant Adapter as Adaptador
  participant API as API Xtream
  Viewer->>Library: Filmes / Séries
  Library->>Adapter: Carregar raiz selecionada
  Adapter->>API: Autenticar + catálogo selecionado
  API-->>Library: Metadados estáveis do item
  Viewer->>Library: Reproduzir item / episódio
  Library->>Adapter: Resolver referência atual do item
  Adapter->>API: Catálogo atual / detalhes da série
  API-->>Adapter: Item atualmente reproduzível
  Adapter-->>Library: URL em memória, pertencente à conta atual
```

O fornecedor deve permitir os pedidos do cliente (CORS ou transporte nativo configurado), e o dispositivo deve suportar os conteúdos devolvidos. Isto não é um catálogo offline, uma migração entre contas, uma forma de contornar DRM nem um novo transcodificador. Manter o catálogo atualizado exige um pedido na seleção. Os erros são comunicados através do erro localizado existente da biblioteca; resultados indisponíveis não iniciam a reprodução.

Execute `node tests/test_xtream_media.cjs` para raízes a pedido, credenciais codificadas, pedidos guardados sem segredos, itens removidos e cancelamento da fonte, e `node tests/test_provider_drivers.cjs` para o ciclo de vida real do fornecedor.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
