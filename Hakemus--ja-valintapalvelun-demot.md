# 30.10.2020
* Uudessa tarjonnassa luodun haun asetusten asettaminen [uudella käyttöliittymällä](https://virkailija.testiopintopolku.fi/hakukohderyhmapalvelu/haun-asetukset?hakuOid=1.2.246.562.29.00000000000000000114)

# 18.9.2020

* Hakemusten käsittely: jos kevyt valinta käytössä, niin näytettävä kevyt valinta-tiedot suodatussarakkeessa
  * [Kevyt valinta käytössä kaikilla haun hakukohteilla](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.35456084439?ensisijaisesti=false)
  * [Valintakäsittelymerkintä kaikilla haun hakukohteilla](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.59888772437?ensisijaisesti=false)

# 21.8.2020
* Hakemuspalvelu: Monivalintakysymyksen vastausarvon perusteella suodatus
  * Käsitelläään hakua [Ammattiopisto Tavastia jatkuva haku pt 2020, 11.3.-19.4.2020](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.80272956394?ensisijaisesti=false)
  * [Hakija muokkaa hakemustaan](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.80272956394?application-key=1.2.246.562.11.00000000000000570455&ensisijaisesti=false&term=) => Muokkaa
  * Uutela-Testi, Jonathan
  * Haetko oppisopimuskoulutukseen? => Kyllä
  * Mikäli oppisopimus ei jostain syystä toteudu, haluatko siitä huolimatta hakea koulutukseen? => Ei
  * Lähetä hakemus
  * Mennään suodattamaan oppisopimuskysymyksillä [hakemusten käsittelyssä](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.80272956394?ensisijaisesti=false)
  * Rajaa hakemuksia (177)
  * "KYSYMYS / LIITEPYYNTÖ"
  * "oppisopimus" => "Haetko oppisopimuskoulutukseen?" => "Kyllä"
  * "Ota käyttöön" => löytyy kaksi hakemusta, myös Uutela-Testi
  * Rajaa uudestaan kysymyksellä "Mikäli oppisopimus ei jostain syystä toteudu, haluatko siitä huolimatta hakea koulutukseen? => Ei"
  * => Vain Uutela löytyy
  * Haku on käytössä vain monivalintatyyppisille kysymyksille (alasvetovalikot, painikkeet ym) riippumatta siitä, tulevatko vastausvaihtoehdot lomakkeelta vai koodistosta.
  * Rajaukseen voi laittaa vain yhden kysymyksen, mutta monta vastausvaihtoehtoa
  * Huom: jos haun syöttökenttä toimii huonosti, kannattaa varmistaa, että on uusi selainversio käytössä. Ainakin vanhalla Microsoft Edge -selaimella oli ongelmia.

# 26.6.2020
* Hakemuspalvelu: Lisäkysymys arvon perusteella tekstikentälle

# 12.6.2020
* Hakemuspalvelu: Painikkeet, yksi valittavissa: vastausvaihtoehdot koodistosta
* Hakemuspalvelu: Lisäkysymys tekstikentälle

# 15.5.2020
* Lisäkysymykset kysymysryhmässä
  * [Lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/ce1d92f1-4d9e-4fdf-8800-01a7199236be)
  * [Hakemuksen käsittely](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=240989-065T)
* Peruskoulun arvosanat hakemuspalvelussa

# 17.4.2020

* Liitetiedostojen tiedostonnimien merkistöjen korjaus [HLE-1185](https://jira.oph.ware.fi/jira/browse/HLE-1185)
  * [Lomake, tiedostonnimet eivät korjaannu](https://untuvaopintopolku.fi/hakemus/7baa7ce6-8430-4a55-b301-d758120f8ad5?lang=fi)
  * [Hakemus, tiedostonnimessä erikoismerkkejä, ei korjaannu](https://virkailija.untuvaopintopolku.fi/lomake-editori/applications/7baa7ce6-8430-4a55-b301-d758120f8ad5?application-key=1.2.246.562.11.00000000000000399812&ensisijaisesti=false)
  * [Lomake, erikoismerkit korjaantuvat](https://hahtuvaopintopolku.fi/hakemus/b2315685-5c07-4f2a-9ffe-da074f5b942a?lang=fi)
  * [Jätetyt hakemukset, erikoismerkit korjaantuvat](https://virkailija.hahtuvaopintopolku.fi/lomake-editori/applications/b2315685-5c07-4f2a-9ffe-da074f5b942a?ensisijaisesti=false)

# 3.4.2020

* Hakemuksen passivoinnin esto, jos hakemuksella on jokin valinnan tulos
  * Hahtuva-ympäristö (ei julkinen)
    * [Hakemuspalvelu](https://virkailija.hahtuvaopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.627594458110?ensisijaisesti=false)
    * [Valintojen toteuttaminen](https://virkailija.hahtuvaopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.627594458110/hakukohde/1.2.246.562.20.31472514517/erillishaku)
  * QA-ympäristö
    * [Hakemuspalvelu](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.627594458110?ensisijaisesti=false)
    * [Valintojen toteuttaminen](https://virkailija.testiopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.627594458110/hakukohde/1.2.246.562.20.31472514517/erillishaku)

# 20.3.2020

* Ehdollinen hyväksyntä usealla hakukohteella
  * [Hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.13162281318?application-key=1.2.246.562.11.00000000000000349709&ensisijaisesti=false)

# 6.3.2020
* Hakemusten rajaaminen liitepyynnön käsittelymerkinnällä

# 21.2.2020

* Näytetään jonokohtaisten tulostietojen pisteet hakijalle omatsivut -palvelussa
  * [Valintojen toteuttaminen #1](https://virkailija.testiopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.70000333388/henkiloittain/1.2.246.562.11.00000000000000256839/henkilotiedot/id_1.2.246.562.11.00000000000000256839#id_1.2.246.562.11.00000000000000256839)
  * [Valintojen toteuttaminen #2](https://virkailija.testiopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.70000333388/henkiloittain/1.2.246.562.11.00000000000000242757/henkilotiedot/id_1.2.246.562.11.00000000000000242757#id_1.2.246.562.11.00000000000000242757)

# 7.2.2020

* Ei lasketa valintatapajonoa annetun päivämäärän jälkeen [VTKU-129](https://jira.oph.ware.fi/jira/browse/VTKU-129)
  * [Valintojen toteuttaminen](https://virkailija.testiopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.66593343719/hakukohde/1.2.246.562.20.833675974210/pistesyotto)
  * [Valintaperusteiden mallinnus](https://virkailija.testiopintopolku.fi/valintaperusteet-ui/app/index.html#/hakukohde/1.2.246.562.20.833675974210)

# 24.1.2020

* Kevytvalinnan hylkäyksen syy -painikkeen ulkoasu ([hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=1.2.246.562.11.00000000000000084347))
* [HLE-1093](https://jira.oph.ware.fi/jira/browse/HLE-1093) Ehdollisesti hyväksyttävissä -tieto hakemuspalvelun Excel-tiedostoon ([hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/hakukohde/1.2.246.562.20.62077877272?application-key=1.2.246.562.11.00000000000000316669&ensisijaisesti=false))

# 13.12.2019

* Valintojen toteuttaminen hakemuspalvelussa ammatillisissa jatkuvissa hauissa ja KK-erillishauissa
  * [Valintalaskenta](https://virkailija.testiopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.89284287409/hakukohde/1.2.246.562.20.89331151905/erillishaku)
  * [Hakemuspalvelu](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=1.2.246.562.11.00000000000000049541)

# 26.11.2019
* Ehdollisesti hyväksyttävissä osana hakemusten käsittelyä
  * [Hakemus](https://virkailija.untuvaopintopolku.fi/lomake-editori/applications/hakukohde/1.2.246.562.20.40115753457?application-key=1.2.246.562.11.00000000000000135434&ensisijaisesti=false)
  * [Ensimmäinen hakutoive, jossa ehdollinen valinta](https://virkailija.untuvaopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.70000333388/hakukohde/1.2.246.562.20.16384541898/sijoitteluntulos)

# 22.11.2019
* VTKU-94: saavutettava HTML-muotoinen hyväksymiskirje korkeakoulujen syksyn 2019 yhteishakuun.
  * [Valintojen toteuttamisnäkymä](https://virkailija.testiopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.13444604212/yhteisvalinnanhallinta)
  * [Suomenkielinen hyväksymiskirje (saavutettava HTML)](https://virkailija.testiopintopolku.fi/viestintapalvelu/api/v1/reporting/letter?id=35903556)
  * [Suomenkielinen hyväksymiskirje (PDF)](https://virkailija.testiopintopolku.fi/viestintapalvelu/api/v1/reporting/letter?id=35902964)

# 8.11.2019
*8.11 https://connect.funet.fi/pkivsatyvi4w/
* VTKU-6: mahdollisuus täyttää hylkäyksen syy erillishaussa
  * [Valintojen toteuttaminen](https://virkailija.testiopintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.86197271827/hakukohde/1.2.246.562.20.971817191510/erillishaku)

# 1.11.2019
*1.11 https://connect.funet.fi/pjs3kgw6er91/
* Liitepyyntökohtainen deadline
  * [hakemus](https://virkailija.hahtuvaopintopolku.fi/lomake-editori/applications/search?term=1.2.246.562.11.00000000000000081500)
  * [hakijan muokkauslinkki](https://hahtuvaopintopolku.fi/hakemus?modify=4MmB_SOjOpJBJTdTfq4IvRU_RmQXmRiPVoKVqIwTDQZyVw)

# 25.10.2019 
* https://connect.funet.fi/prz3uxpwv5ks/
* Liitteen lisäys ja PDF:n esikatselu
  * Lataa [sota ja rauha.txt](http://www.gutenberg.org/cache/epub/45271/pg45271.txt)
  * Avaa [PDF-muunnin](https://www.pdfconvertonline.com/txt-to-pdf-online.html) selaimessa, syötä siihen ladattu tekstitiedosto ja lataa tuloksena tuleva PDF-tiedosto
  * (*vaihtoehtoisesti*: lataa [esimerkki-pdf täältä](https://css4.pub/2015/textbook/somatosensory.pdf) )
  * [Muokkaa hakemusta](https://virkailija.testiopintopolku.fi/lomake-editori/api/applications/1.2.246.562.11.00000000000000322667/modify)
    (Tai virkailija:
    * Avaa [hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.66593343719?attachment-state-filter=not-checked%2Cchecked%2Cincomplete-attachment%2Coverdue%2Cno-requirements&ensisijaisesti=false&term=1.2.246.562.11.00000000000000322667)
    * Klikkaa oikealta alhaalta "Muokkaa hakemusta")
  * Etsi kohta "Suomalaisella ammattikorkeakoulututkinnolla"
  * Klikkaa "Lisää liite", ja valitse PDF-tiedosto
  * Paina yläpalkista "Tallenna muutokset"
  * Mene takaisin [hakemukseen](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.66593343719?attachment-state-filter=not-checked%2Cchecked%2Cincomplete-attachment%2Coverdue%2Cno-requirements&ensisijaisesti=false&term=1.2.246.562.11.00000000000000322667) (lataa virkailijan sivu uudelleen tai avaa uusi välilehti)
  * Klikkaa auki liitepyynnöt
  * Klikkaa liitettä "Sota ja Rauha" -> PDF:n esikatselu näkyy
* (Varasuunnitelma, valmis PDF) PDF-tiedostojen esikatselu, valmis hakemus
  * [Hakemus jossa on liitteitä](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.66593343719?ensisijaisesti=false&term=1.2.246.562.24.49458884363)
  * Klikkaa oikealta alhaalta liitepyynnöt auki
  * Klikkaa liitettä "what_men_live_by_and_other_tales_by_graf_leo_tolstoy.pdf (89.6 kB)"
  * Esikatselu aukeaa
  * Skrollaa sivua alaspäin (näkyy 20 sivua)
  * Siirry liitteissä taaksepäin ylhäällä oikealla olevalla navigointinapilla (tekstitiedostolla ei esikatselua)
  * Siirry liitteissä taaksepäin ylhäällä oikealla olevalla navigointinapilla (kuvan esikatselu)
  
# 11.10.2019 
* https://connect.funet.fi/plft05y2fuer/
* Käsittelymerkintöjen käyttäminen laskennassa 
* Palautepalvelun ensimmäinen versio hakemuspalveluun
 
# 4.10.2019 
*https://connect.funet.fi/p3d2p9wych99/
* Hakemuspalvelun virkailijanäkymän liitepyyntöjen käsittelyjen tiloihin päivitys
  * [haku](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.66593343719)
* Valintapisteiden näkyminen Oma Opintopolussa
  * [proto, korkeakoulut](https://www.figma.com/proto/ThZ56qz4iXcGDjnvp99wOR/Valintapisteiden-n%C3%A4kyminen?node-id=0%3A2&viewport=355%2C641%2C0.125&scaling=min-zoom)
* Valintapalvelun operaatioiden tekeminen Hakemuspalvelussa
  * prototyyppi: https://reaktor.invisionapp.com/share/EVTVZWNJPFS#/383581928_valinta01

# 27.9.2019 
*https://connect.funet.fi/pvkx9qfjtnt1/
* Hakemuspalvelun virkailijanäkymän liitteiden esikatselutoiminnallisuuden uusien ominaisuuksien esittely
  * [hakemus](https://virkailija.hahtuvaopintopolku.fi/lomake-editori/applications/search?term=1.2.246.562.11.00000000000000070989)

# 20.9.2019 
* https://connect.funet.fi/pzi10brhh7ws/
* Hakemuspalvelun virkailijanäkymän liitteiden esikatselutoiminnallisuuden työversion esittely

# 13.9.2019 
*https://connect.funet.fi/pk5y14q5bktq/
* Virkailijan organisaatiotieto muutoshistoriaan
    * [hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?application-key=1.2.246.562.11.00000000000000280533&term=020202A0202)
    * [virkailijan organisaatiot](https://virkailija.testiopintopolku.fi/henkilo-ui/omattiedot)
* Korjattu infotekstin linkki [lomake](https://testiopintopolku.fi/hakemus/183bd46d-7276-4aaf-9540-333def9f5685?lang=fi)
* Kysymyksen tai osion lukitseminen editorissa [lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/fc47234d-a2c6-4d1e-99f3-4c25f033b370)
    * Lukitun kysymyksen kopiointi
* Erityisen tunnisteen omaava kysymys
* Lakkautetut koodiarvot vastausvaihtoehtoina
* Hakukohdekohtaiset vastausvaihtoehdot [lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/b973a9e8-3774-41cf-b062-4335d5073a08)

# 7.6.2019
* Sähköpostiosoitteen uusi ohjeteksti [lomake](https://testiopintopolku.fi/hakemus/haku/1.2.246.562.29.70000333388?lang=fi)
* Automaattinen ei maksuvelvollinen -päättely [hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?application-key=1.2.246.562.11.00000000000000278527&term=24.09.1989)

# 24.5.2019
* Liitteen lataaminen hakemuksen muokkausnäkymästä [hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/api/applications/1.2.246.562.11.00000000000000278524/modify)
* Koodistoa käyttävät kysymyksen eroteltu
* Hakemuslistauksen vakiojärjestys aakkosittain
* Hetu tai syntymäaika hakemuslistauksessa
* Automaattinen hakukelpoisuus -rajain vain jos toiminto käytössä hakukohteessa
* Uusi liitekäsittelymerkintä Myöhässä
* Usean liitteen lataus ZIP pakettina
 

# 26.4.2019
* Autocomplete poistettu
* Komponentin piilotus
* Numeerisen arvon rajaus

# 12.4.2019
* Muokkausnäkymässä näkyvä infoteksti joka sisältää hakijan henkilöoidin [OID](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?application-key=1.2.246.562.11.00000000000000183848&term=150750-9540)
* Hakukohdekohtaiset muistiinpanot [haku](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.92384231418?application-key=1.2.246.562.11.00000000000000081415&ensisijaisesti=false)

# 15.3.2019
* Rajoitettu valinta lomakkeella. [lomake](https://virkailija.untuvaopintopolku.fi/lomake-editori/editor/a5ea34f2-f51f-42f3-81d8-3e56686991bd)
* Uusittu ilmoitus päättyvästä hakuajasta [lomake](https://hahtuvaopintopolku.fi/hakemus/haku/1.2.246.562.29.70000333388?lang=fi)
* Listattuna vain haut joissa hakukierros käynnissä [Lomakkeet](https://virkailija.hahtuvaopintopolku.fi/lomake-editori/)
* Hakemuslistauksen sivutus [Hakemukset](https://virkailija.hahtuvaopintopolku.fi/lomake-editori/applications/)

# 15.2.2019
* Excelin luonti valituista kysymyksistä (8fd1b473-fd03-4ae5-8da4-0bc4cfd53d24)
* Hakukohteen nimi käsittelymerkinnän muutoksesta kertovassa tapahtumamerkinnässä [hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=1.2.246.562.11.00000000000000103613)
* Hakukohteen tarjoajan nimi hakijalle lähtevässä sähköpostissa [sähköposti](https://fakemailer.testiopintopolku.fi/1550217010.32-0.589103391864.eml)

# 1.2.2019
* Organisaatiovalintaan lisätty hakukohderyhmät ja parannettu hakua
* Ota käyttöön rajaimet -painike
* Kysymysten kopio, leikkaa ja liimaa
* Ehdollisesti hakukelpoinen ja automaattinen hakukelpoisuus [hakukohde](https://virkailija.hahtuvaopintopolku.fi/lomake-editori/applications/hakukohde/1.2.246.562.20.87229071573)
* Hakemusnumeron loppuosalla hakeminen [hakutulos](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=79619)
* Tarkkeiden poisto nimihaussa [hakutulos](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=Penttila)

# 11.1.2019
* Hakukohteen tekstihaku
* Sivutettu hakemuslistaus
* Usean hakukohteen käsittely kerralla [hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/hakukohde/1.2.246.562.20.744691051710?application-key=1.2.246.562.11.00000000000000081058)
* Rajattu haku henkilötiedoilla
* Piste-kenttään mahdollisuus suurempiin lukuihin ja desimaaleihin

# 23.11.2018
* Lomakkeen automaattisen tallennuksen kytkeminen pois päältä [lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/fc47234d-a2c6-4d1e-99f3-4c25f033b370)
* Rajaavat ja priorisoivat hakukohderyhmät [hakulomakkeen hallinta](https://virkailija.testiopintopolku.fi/hakulomakkeenhallinta-ui/app/index.html#/applicationSystemForm), [lomake](https://virkailija.testiopintopolku.fi/lomake-editori/api/preview/haku/1.2.246.562.29.70000333388?lang=fi)

# 9.11.2018
* Liitetiedostotoiminnallisuuksia ([lomake](http://localhost:8351/hakemus/c0994b4c-934a-4c36-ad83-95fe3b564af1?lang=fi)):
  * Tuki suurille tiedostoille (1 GB)
  * Tuki audio- ja videotiedostoille
  * Katkenneen tiedonsiirron jatkaminen
* Kuuluu hakukohteisiin tieto infoelementeissä
* Osion sisällä voi sulkea kysymyselementtejä
* Osiot suljettu oletusarvoisesti
* Postitettava liitepyyntö

# 26.10.2018
* Vastausmuutosnäkymän käyttöliittymämuutokset [hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?application-key=1.2.246.562.11.00000000000000079619&term=Virtanen)
* Liitepyynnön hakijalle näkyvät käyttöliittymämuutokset
  * Liitekohtainen palautuksen takaraja
  * Liitteen latauksen edistyminen
* Vahvistussähköpostissa näkyvät liitepyynnöt

# 5.10.2018
* Hakemuslistauksen käyttöliittymämuutokset
  * Käsittelyvaiherajaimen hakemusmäärät
  * Hakemuksen avaaminen "hakukohteeseen hakeneet" listauksesta valitsee ko. hakukohteen
  * Valittu hakukohde korostettuna "hakukohteeseen hakeneet" listauksessa
  * Edellinen ja seuraava hakemus painikkeet
* Haku listauksen käyttöliittymämuutokset
  * Haun hakukohteet aakkosjärjestyksessä
  * Haun ja hakukohteiden hakemusmäärät eivät sisällä passiivisia hakemuksia

# 21.9.2018
* Uusia hakukriteereitä/suodattimia hakemuslistaukseen
  * Aktiivinen/passiivinen
  * Hetu/ei hetua
* Hakukohderyhmä-Excel
* Suorituskykyparannuksia hakijan ja virkailijan käyttöliittymiin

# 31.8.2018
* Uusi esikatselunappi
* Selkeämpi ilmoitus vastaanotetusta hakemuksesta
* Sähköpostille varmistuskenttä (yhteishakuun)
* Hakukohteella rajaus, kun hakukohderyhmä on valittuna (hakemukset näkymässä)

# 17.8.2018
* Massasähköpostiviestin lähetys hakijoille
* Muistiinpanot Excel-tiedostoihin
* Käyttöliittymäparannuksia virkailijalle:
  * Selkeämmät sulkuraksit popup-ikkunoihin
* Käyttöliittymäparannuksia hakijalle:
  * Dialogi sähköpostin varmistukseen
  * Korostevärejä monivalintojen vaihtoehtoihin ja nappeihin

# 20.7.2018
* Pohjakoulutus hakukriteeriksi hakemuslistauksessa ([haku](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.25191045126))
* Henkilötiedot näkyviin ja muokattavaksi virkailijan hakemusmuokkauksessa ([hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.52922621538?application-key=1.2.246.562.8.00000000000000000953))

# 8.6.2018
* Monikansallisuustuki
* Ilmoitus riittämättömästä pohjakoulutuksesta ([lomake](https://virkailija.testiopintopolku.fi/lomake-editori/api/preview/haku/1.2.246.562.29.67341206166?lang=fi))
* Kysymysryhmän otsikko
* Puuttuvat liitteet sähköpostiin
* Hakemuksen katseluoikeudet virkailijalla ([hakemus](https://virkailija.untuvaopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.56225926536?application-key=1.2.246.562.11.00000000000000005441))

# 25.5.2018
* Lomakkeen lukitseminen
* Hakemuksen virkailijatäyttö ja -testaus
* Hakuaika päättymässä -ilmoitus
* Ylioppilastutkinto antaa hakukelpoisuuden
* Hakemuslistauksen lisärajaimet

# 11.5.2018
* Organisaatiovalinta
* Sähköpostit kokonaan muokattaviksi
* Hakukohteet valintaan hakemusten käsittelyssä tarjoajanimet
* Hakemuksen jättöpäivä ([lomake](https://virkailija.testiopintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.67341206166))

# 27.4.2018
* Koodiston lisäkysymykset
* Kysymysten siirtäminen ja lisäkysymysten piilottaminen
* Liitemerkinnät ([hakemus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/hakukohde/1.2.246.562.20.91276104279?application-key=1.2.246.562.11.00000000000000005582))
* Ensisijaisesti hakeneet ([hakemustenkäsittely](https://virkailija.testiopintopolku.fi/lomake-editori/applications/hakukohde/1.2.246.562.20.91276104279))
* Hakemustenkäsittely usean oppilaitoksen haussa

# 13.4.2018
* Lomakkeen kysymyksiä voi asettaa hakutoiveiden valinnan yläpuolelle
* Varoitus sulkiessa selaimessa tallentamatonta hakemussivua ([lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/37e9cadb-da24-42f6-86df-807f0f8ab946))

# 6.4.2018
* Yhtäaikaisen muokkauksen tuki
* Hakemuksen esikatselu ([hakulomake](https://testiopintopolku.fi/hakemus/haku/1.2.246.562.29.25191045126))
* Haun nimi näkyviin hakemusten käsittelyssä ([hakemukset](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?application-key=1.2.246.562.11.00000000000000005433&term=1.2.246.562.24.50824244678))
* Yksittäisten osioiden avaaminen ja sulkeminen ([lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/6c14cdf1-6b8b-42bb-b9b8-684d27ccf302))
* Kysymyksen tekijän ja muokkaajan nimi näkyviin ([lomake](https://virkailija.untuvaopintopolku.fi/lomake-editori/editor/ce640691-8e9c-4d6d-b17e-b639520a95d9))

# 16.3.2018
* Muokattava vahvistussähköposti
* Lisäkysymyksen lisäkysymys

# 2.3.2018
* Hakutoivehaun toiminta: usea hakuehto ja aakkosjärjestys ([lomake](https://untuvaopintopolku.fi/hakemus/haku/1.2.246.562.29.75203638285))
* Hakemuksen etsiminen hakemus- ja oppijanumerolla ([oppija-oid](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=1.2.246.562.11.00000000000000005477)) ([hakemus-oid](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=1.2.246.562.11.00000000000000005477))
* Hakukohderyhmäkohtaiset kysymykset ([lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/81e35b13-8bef-4218-83bb-ee85e6646ab2)) ([hakemuksen täyttö](https://testiopintopolku.fi/hakemus/haku/1.2.246.562.29.94968429889))
* Lukuarvovastaus tekstikenttään ([lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/81e35b13-8bef-4218-83bb-ee85e6646ab2))
* Yksilöimättömät hakijat listaus ([hakemuslistaus](https://virkailija.testiopintopolku.fi/lomake-editori/applications/81e35b13-8bef-4218-83bb-ee85e6646ab2))
* Muutoslogin ja muistiinpanojen järjestys käännetty ([esimerkki](https://virkailija.testiopintopolku.fi/lomake-editori/applications/search?term=1.2.246.562.11.00000000000000005477))

# 16.2.2018
* Hakemuksen muokkauslinkki kertakäyttöiseksi + uuden linkin tilaaminen
* Excel-taulukkoon henkilötiedot ONR:stä
* Hakukohdekohtaisten hakuaikojen huomioitin lomakkeen luonnissa ja muokkauksessa
* Kotikunta koodistoarvoksi uusiin lomakkeisiin ([lomake](https://virkailija.testiopintopolku.fi/lomake-editori/editor/d3e52f73-ccee-4427-815e-fe46aa1fc2c1))
* Hakemuksen muokkaushistoria [hakemus](https://virkailija.untuvaopintopolku.fi/lomake-editori/applications/search?application-key=1.2.246.562.8.00000000000000005197&term=caselius)

# 31.1.2018
* Uusittu design haku- ja hakemuslistasivuille ([haut](https://testi.virkailija.opintopolku.fi/lomake-editori/applications))
* Hakukohdekohtaisiin kysymyksiin hakukohteiden nimet näkyville [lomake](https://oppija.untuva.aws.opintopolku.fi/hakemus/haku/1.2.246.562.29.44593583527)
* Hakukohteiden priorisointi [hakemus](https://oppija.untuva.aws.opintopolku.fi/hakemus/haku/1.2.246.562.29.44593583527), [käsittely](https://virkailija.untuva.aws.opintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.44593583527)
* Kysymysten poiston vahvistus

# 24.1.2018
Peruutettiin koska ei saatu videojakoa toimimaan.

# 10.1.2018

* Valintakäyttöliittymä ([hakeneet-välilehti](https://testi.virkailija.opintopolku.fi/valintalaskenta-ui/app/index.html#/haku/1.2.246.562.29.44593583527/hakukohde/1.2.246.562.20.45312310829/perustiedot))

# 13.12.2017

* Virkailijan muistiinpanot tallennuskohtaisiksi ([hakemusten käsittely](https://testi.virkailija.opintopolku.fi/lomake-editori/applications/242fb426-d2db-4488-affb-0d25178b5efe))
* Jatkuva haku / ei hakuaikaa: hakija voi muokata tietojaan, kun hakemus tilassa täydennyspyyntö ([hakemusten käsittely](https://testi.virkailija.opintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.64944541586?application-key=1.2.246.562.11.00000000000000005379)) ([hakemuksen muokkaus](https://testi.opintopolku.fi/hakemus?modify=zfjSGxUBTTLwsUMOCrChVtbz7z6evAET91o6ZWg8REpcQQ))
* Turvakielto ja yksilöintitieto hakemuksen käsittelyyn ([hakemus](https://testi.virkailija.opintopolku.fi/lomake-editori/applications/ce640691-8e9c-4d6d-b17e-b639520a95d9?application-key=1.2.246.562.11.00000000000000005387))
* Hakemusten tilat hakukohdekohtaisiksi ja uusi hakemuslistaus

# 29.11.2017

* Parannuksia hakemuslistauksen navigaatioon 
* Excel-vientiin hakukohdekohtaiset tilat ([haku](https://testi.virkailija.opintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.46696136335)) ([monta hakukohdetta hakemuksella](https://testi.virkailija.opintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.714277015210))
* Virkailijan asetukset

# 15.11.2017

* Muokkauslinkin lähettäminen uudelleen hakijalle
* Hakemuslistaukselle uusittu layout ja valinnan tila ([hakemukset](https://testi.virkailija.opintopolku.fi/lomake-editori/applications/haku/1.2.246.562.29.31587915971))
* Lomakeosioiden kutistaminen editorinäkymässä ([lomake](https://testi.virkailija.opintopolku.fi/lomake-editori/editor/03e6e643-9ba4-45a0-a463-e41a4a967f7d))
* Tekstialueen vastauksen kappalejaot ([hakemus](https://testi.virkailija.opintopolku.fi/lomake-editori/applications/search?application-key=1.2.246.562.11.00000000000000005341&term=240989-065T))

# 1.11.2017

* Täydennyspyyntö ([sähköposti](http://shibboleth2.qa.oph.ware.fi/ryhmasahkoposti-emails/1509456271.57-0.294180094239.eml))
* Massamuokkaus
* Hakija näkee hakemuksensa hakuajan päätyttyä ([hakemus](https://testi.opintopolku.fi/hakemus?modify=8sviVs6yYBRJUr71ffTwBAEGzWN4Uc4SmNzj6sFk8d3qBw))

# 18.10.2017

* Hakemuksen tilat ja merkinnät hakukohteittain
* Hakija näkee hakemuksensa hakuajan päätyttyä
* Vain yksi hakemus per haku -tuki
* Kysymysryhmä

# 4.10.2017

* Hakemusten haku hakijan nimellä
* Excel sisältää hakukohteiden nimet oidien lisäksi
* Hakemuksen liitteitä voi muokata 14 (demossa 10) päivää hakuajan päättymisen jälkeen

# 20.9.2017

* Suora linkki hakemukselle
* Linkki suodatettuun hakemuslistaan
* Hakukohdekohtaisen sisällön luonti mahdollista vain lomaketta käyttäviin hakukohteisiin
* Linkki henkilöpalveluun
* Lisäkysymysten siirtäminen drag 'n' drop

# 6.9.2017

* Usean hakukohteen tuki
* Hakukohdekohtaiset kysymykset
* Hakemuksen muokkaus virkailijan toimesta
* Hetuttomalle hakijalle lisäkysymyksiä henkilötietomoduliin
* Maksimimerkkimäärä tekstialueelle
* Jos jatkuva haku ja hakemus otettu käsittelyyn, hakemus ei muokattavissa