<a id="xtream-movies-and-series"></a>

# Films et séries Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Améliorations](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fr)

Configurez le fournisseur Xtream et chargez son catalogue en direct, puis ouvrez la médiathèque. **Movies** et **Series** sont deux racines distinctes chargées à la demande : ouvrir la bibliothèque ne télécharge pas les deux catalogues. Ouvrir une série charge les détails de ses épisodes. L'analyseur Xtream existant du noyau partagé crée les identités et les URL de flux ; l'adaptateur classique ne gère que la présentation et la durée de vie des requêtes.

Chaque sélection résout à nouveau sa requête stable dans le compte actuel. Les éléments enregistrés ne contiennent pas l'URL authentifiée du flux. Un élément supprimé ne peut pas être ressuscité depuis une ancienne ligne résolue par l'adaptateur. Remplacer les identifiants/le fournisseur ou fermer le contexte propriétaire annule les opérations en cours ; des réponses périmées ne peuvent pas remplir l'écran du compte suivant. Les noms et illustrations fournis restent des données du fournisseur.

```mermaid
sequenceDiagram
  actor Viewer as Spectateur
  participant Library as Bibliothèque
  participant Adapter as Adaptateur
  participant API as API Xtream
  Viewer->>Library: Films / Séries
  Library->>Adapter: Charger la racine choisie
  Adapter->>API: Authentification + catalogue choisi
  API-->>Library: Métadonnées stables de l'élément
  Viewer->>Library: Lire l'élément / épisode
  Library->>Adapter: Résoudre la référence actuelle
  Adapter->>API: Catalogue actuel / détails de série
  API-->>Adapter: Élément actuellement lisible
  Adapter-->>Library: URL en mémoire, appartenant au compte actuel
```

Le fournisseur doit autoriser les requêtes du client (CORS ou transport natif configuré), et l'appareil doit prendre en charge les médias retournés. Ce n'est ni un catalogue hors ligne, ni une migration entre comptes, ni un contournement DRM, ni un nouveau transcodeur. La fraîcheur du catalogue exige une requête à chaque sélection. Les erreurs utilisent le message localisé existant de la bibliothèque ; les résultats indisponibles ne déclenchent pas la lecture.

Exécutez `node tests/test_xtream_media.cjs` pour les racines à la demande, les identifiants encodés, les requêtes enregistrées sans secrets, les éléments supprimés et l'annulation de source, puis `node tests/test_provider_drivers.cjs` pour le cycle de vie réel du fournisseur.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
