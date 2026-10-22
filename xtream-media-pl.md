<a id="xtream-movies-and-series"></a>

# Filmy i seriale Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Ulepszenia](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pl)

Skonfiguruj dostawcę Xtream i wczytaj jego katalog transmisji na żywo, a następnie otwórz bibliotekę multimediów. **Movies** i **Series** to oddzielne kategorie główne wczytywane na żądanie: otwarcie biblioteki nie pobiera obu katalogów. Otwarcie serialu wczytuje szczegóły odcinków. Istniejący parser Xtream we wspólnym rdzeniu tworzy tożsamości i URL strumieni; klasyczny adapter odpowiada wyłącznie za prezentację i czas życia żądań.

Każdy wybór ponownie rozwiązuje swoje stabilne żądanie względem bieżącego konta. Zapisane elementy nie zawierają uwierzytelnionego URL strumienia. Usuniętego elementu nie można przywrócić z wcześniej rozwiązanej pozycji adaptera. Zmiana danych logowania/dostawcy lub zamknięcie kontekstu właściciela anuluje oczekującą pracę; nieaktualne odpowiedzi nie mogą zapełnić ekranu następnego konta. Nazwy i grafiki dostarczone przez dostawcę pozostają jego danymi.

```mermaid
sequenceDiagram
  actor Viewer as Widz
  participant Library as Biblioteka
  participant Adapter as Adapter
  participant API as API Xtream
  Viewer->>Library: Filmy / Seriale
  Library->>Adapter: Wczytaj wybraną kategorię
  Adapter->>API: Uwierzytelnienie + wybrany katalog
  API-->>Library: Stabilne metadane elementu
  Viewer->>Library: Odtwórz element / odcinek
  Library->>Adapter: Rozwiąż bieżące odwołanie
  Adapter->>API: Bieżący katalog / szczegóły serialu
  API-->>Adapter: Bieżący element do odtworzenia
  Adapter-->>Library: URL w pamięci, własność bieżącego konta
```

Dostawca musi zezwalać na żądania klienta (CORS lub skonfigurowany transport natywny), a urządzenie musi obsługiwać zwrócone media. Nie jest to katalog offline, migracja między kontami, obejście DRM ani nowy transkoder. Aktualność katalogu wymaga żądania przy wyborze. Błędy są zgłaszane przez istniejący zlokalizowany błąd biblioteki; niedostępne wyniki nie uruchamiają odtwarzania.

Uruchom `node tests/test_xtream_media.cjs` dla kategorii na żądanie, kodowanych danych logowania, zapisanych żądań bez sekretów, usuniętych elementów i anulowania źródła, a `node tests/test_provider_drivers.cjs` dla rzeczywistego cyklu życia dostawcy.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
