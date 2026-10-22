<a id="recoverable-multi-key-settings"></a>

# Herstelbare instellingen over meerdere sleutels

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Verbeteringen](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-nl)

Ondersteunde localStorage-batches gebruiken `ottplaySettingsJournalV1`, een intern terugdraailogboek dat is uitgesloten van exports, cloudinhoud en normale overzichten van instellingen. Voor een wijziging legt de schrijver de oude/nieuwe tekenreeks van elke sleutel (of null) vast, leest het logboek terug, schrijft en controleert de batch en verwijdert vervolgens het logboek als vastleggingspunt. Runtimewijzigingen worden alleen gepubliceerd zolang de vastgelegde eigenaar van de instellingen nog actueel is. Een import wist geen niet-betrokken sleutels.

Bij migratie van de pincode voor ouderlijk toezicht blijft de exacte oorspronkelijke waarde in het geheugen voor conflictcontroles, maar wordt alleen de beschermde vervanging als terugrolwaarde geschreven. Een mislukte import of onderbroken herstelactie mag geen leesbare oude pincode herstellen. Het logboekformaat blijft versie 1. Lees [pincodemigratie en beperkingen](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/parental-pin-storage.md) voordat u oudere instellingen bijwerkt of herstelt.

```mermaid
flowchart LR
  A[Oude en nieuwe waarden vastleggen] --> B[Terugdraailogboek schrijven en teruglezen]
  B --> C[Instellingen schrijven en controleren]
  C --> D[Logboek verwijderen: vastleggen]
  B -. onderbroken .-> R[Volgende start: beschermd terugdraaien]
  C -. onderbroken .-> R
  R -->|succes| H[Instellingen laden]
  R -->|mislukking| Q[Herstel: instellingen geblokkeerd]
  Q -->|Opnieuw proberen| R
  Q -->|Wissen bevestigd| X[Spelerinstellingen wissen en herladen]
  D --> P[Huidige runtimewaarden publiceren]
```

Bij het opstarten vindt herstel plaats voordat instellingen worden ingeladen. Een oude waarde wordt alleen hersteld zolang de opgeslagen waarde nog gelijk is aan de nieuwe waarde van deze batch; latere externe wijzigingen blijven behouden. Tijdens het hele herstel worden logboek en eigenaarschap gecontroleerd. Een mislukt of beschadigd logboek opent vóór de spelerstart een herstelscherm. Gedeeltelijke accountinstellingen en verouderde cookieterugvalwaarden worden niet geladen, en gewone schrijfopdrachten blijven geblokkeerd. **Retry** herhaalt het beschermde herstel en herlaadt alleen na succes. **Clear settings** vereist een tweede expliciete bevestiging; Cancel/Back laat de gegevens intact. Het wist de localStorage van de origin en de geregistreerde spelercookies op hun hoofdpad. Andere cookies blijven ongemoeid. Een blijvende resetmarkering en een lege terugvaltoelatingslijst voorkomen dat niet-geregistreerde oude cookies instellingen terugbrengen, ook als localStorage niet meer beschikbaar is; nieuwe terugvalschrijfopdrachten komen op de toelatingslijst. De logboekbarrière verdwijnt pas nadat resetbeleid en verwijdering zijn gecontroleerd. Bij mislukking blijven herstelscherm en barrière bestaan. Tab, pijlen, Enter en afstandsbedieningstoetsen werken vóór de normale initialisatie van de interface. Niets wordt automatisch gereset en het scherm toont nooit logboekinhoud. Bewaar indien nodig de oorspronkelijke opslag privé voor diagnose voordat u Clear settings kiest. Logboeklimieten: 16 000 vermeldingen en 2 MiB geserialiseerde tekst.

![Beschermd herstel bij opstarten en expliciete resetprocedure](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/settings-recovery.svg)

**Garantiegrens:** één schrijver en één ondersteunde native localStorage-opslag. Browsers bieden geen atomische compare-and-swap tussen tabbladen. Voer geen gelijktijdige imports in meerdere vensters uit; dit is geen transactie over tabbladen of database. Duurzaamheid bij stroomuitval wordt beperkt door de browser-/OS-opslag zelf. Cookie-/sessie-/aangepaste apparaatadapters behouden hun beschermde terugrol naar beste vermogen; zij krijgen geen blijvend logboek. Er is geen gedistribueerde transactie met de externe controller of een andere speler.

Het logboek bevat tijdelijk oude/nieuwe instellingswaarden, mogelijk met inloggegevens van providers, in dezelfde originopslag waar die al staan. Het is geen telemetrie en mag niet naar openbare foutrapporten worden gekopieerd. Een quotafout bij het voorbereiden van het logboek stopt vóór het schrijven. Verwijder geen openstaand logboek alleen om een mislukte import te verbergen; daarmee gooit u de herstelinformatie weg.

Voer `node tests/test_settings_journal.cjs`, `node tests/test_settings_store.cjs`, `node tests/test_local_settings_backup.cjs` en `node tests/test_cloud_settings_session.cjs` uit. Tests starten opnieuw vanuit momentopnamen van onderbroken schrijfacties, onderbreken het herstel zelf, behouden externe waarden en testen quota-/corruptie-/herintredingsfouten. Hersteltests omvatten ook afgeschermde lees-/schrijfacties, de werkelijke vroege opstartbeveiliging, opnieuw proberen na tijdelijke opslaguitval, expliciete resetbevestiging, toetsenbord-/afstandsbedieningsinvoer, onderbroken resets, geweigerde cookieverwijdering, externe padgebonden cookies en native/cookieterugval na een reset. De vroege HTML-taallader volgt dezelfde resettoelatingslijst.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
