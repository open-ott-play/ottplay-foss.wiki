<a id="recoverable-multi-key-settings"></a>

# Odzyskiwalne ustawienia wielu kluczy

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Ulepszenia](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pl)

Obsługiwane partie localStorage korzystają z `ottplaySettingsJournalV1`, wewnętrznego dziennika cofania wyłączonego z eksportu, danych wysyłanych do chmury i zwykłego wyliczania ustawień. Przed zmianą zapisujący zapisuje poprzedni/nowy ciąg każdego klucza (lub null), odczytuje dziennik, zapisuje i weryfikuje partię, a następnie usuwa dziennik jako punkt zatwierdzenia. Zmiany w czasie działania są publikowane tylko, dopóki uchwycony właściciel ustawień pozostaje bieżący. Import nie usuwa niezwiązanych kluczy.

Migracja PIN-u rodzicielskiego zachowuje dokładną pierwotną wartość w pamięci do wykrywania konfliktów, ale jako wartość cofania zapisuje tylko jej chroniony zamiennik. Nieudany import lub przerwane odzyskiwanie nie może przywrócić czytelnego starego PIN-u. Format dziennika pozostaje w wersji 1. Przed aktualizacją lub odtworzeniem starszych ustawień przeczytaj [migrację PIN-u i ograniczenia](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/parental-pin-storage.md).

```mermaid
flowchart LR
  A[Zarejestruj stare i nowe wartości] --> B[Zapisz i odczytaj dziennik cofania]
  B --> C[Zapisz i zweryfikuj ustawienia]
  C --> D[Usuń dziennik: zatwierdź]
  B -. przerwano .-> R[Następny start: chronione cofnięcie]
  C -. przerwano .-> R
  R -->|sukces| H[Wczytaj ustawienia]
  R -->|błąd| Q[Odzyskiwanie: ustawienia zablokowane]
  Q -->|Ponów| R
  Q -->|Potwierdzono czyszczenie| X[Wyczyść ustawienia i przeładuj]
  D --> P[Opublikuj bieżące wartości wykonania]
```

Rozruch wykonuje odzyskiwanie przed wczytaniem ustawień. Przywraca starą wartość tylko wtedy, gdy zapisana wartość nadal odpowiada nowej wartości tej partii, zachowując późniejszą obcą zmianę. Przez cały proces sprawdza dziennik i własność. Błąd lub uszkodzenie dziennika otwiera ekran odzyskiwania przed uruchomieniem odtwarzacza. Nie są wczytywane częściowe ustawienia konta ani nieaktualne wartości zastępcze cookies, a zwykłe zapisy ustawień pozostają zablokowane. **Retry** powtarza chronione odzyskiwanie i przeładowuje dopiero po sukcesie. **Clear settings** wymaga drugiego jawnego potwierdzenia; Cancel/Back pozostawia dane bez zmian. Czyści localStorage originu i zarejestrowane cookies odtwarzacza w ich ścieżce głównej. Obce cookies pozostają nietknięte. Trwały znacznik resetu i pusta lista dozwolonych wartości zastępczych zapobiegają odtwarzaniu ustawień z niezarejestrowanych starych cookies, także gdy localStorage stanie się niedostępne; nowe zapisy zastępcze trafiają na listę. Bariera dziennika znika dopiero po sprawdzeniu zasad resetu i usunięcia danych. Błąd zachowuje ekran i barierę. Tab, strzałki, Enter i przyciski pilota działają przed zwykłą inicjalizacją interfejsu. Nic nie jest resetowane automatycznie, a ekran nigdy nie pokazuje zawartości dziennika. W razie potrzeby przed Clear settings zachowaj prywatnie oryginalny magazyn do diagnostyki. Limity dziennika: 16 000 wpisów i 2 MiB tekstu po serializacji.

![Chronione odzyskiwanie przy starcie i jawny reset](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/settings-recovery.svg)

**Granica gwarancji:** jeden zapisujący i jeden obsługiwany natywny magazyn localStorage. Przeglądarki nie zapewniają atomowej operacji compare-and-swap między kartami. Nie uruchamiaj jednoczesnych importów w wielu oknach; to nie transakcja wielokartowa ani baza danych. Trwałość przy utracie zasilania ogranicza sam magazyn przeglądarki/systemu. Adaptery cookies/sesji/niestandardowych urządzeń zachowują chronione cofanie według najlepszych możliwości; nie otrzymują trwałego dziennika. Nie ma transakcji rozproszonej ze zdalnym kontrolerem ani innym odtwarzaczem.

Dziennik tymczasowo zawiera stare/nowe wartości ustawień, potencjalnie dane logowania dostawcy, w tym samym magazynie originu, który już je przechowuje. To nie telemetria i nie wolno kopiować go do publicznych zgłoszeń błędów. Błąd limitu miejsca podczas przygotowania dziennika zatrzymuje operację przed zapisami. Nie usuwaj oczekującego dziennika tylko po to, by ukryć nieudany import: odrzucisz informacje potrzebne do odzyskania.

Uruchom `node tests/test_settings_journal.cjs`, `node tests/test_settings_store.cjs`, `node tests/test_local_settings_backup.cjs` i `node tests/test_cloud_settings_session.cjs`. Testy restartują ze zrzutów przerwanych zapisów, przerywają samo odzyskiwanie, zachowują obce wartości i sprawdzają błędy limitu/uszkodzenia/ponownego wejścia. Obejmują też odizolowane odczyty i zapisy, rzeczywistą wczesną ochronę rozruchu, ponowienie po chwilowej awarii magazynu, jawne potwierdzenie resetu, wejście klawiatury/pilota, przerwane resety, odrzucone usuwanie cookies, obce cookies ograniczone ścieżką i natywne/cookie mechanizmy zastępcze po resecie. Wczesny moduł HTML wczytujący język przestrzega tej samej listy dozwolonej po resecie.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
