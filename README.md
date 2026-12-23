
# Pohjalaisten tanssikerhon nettisivut

Nettisivut löytyvät osoitteesta https://tanssikerho.pohjalaiset.fi

Sisällöntuottajille on oma CMS-sivusto, jossa sisältöä voi muokata helposti. CMS on osoitteessa https://forestry.io

Sivujen muokkaaminen forestry.io:n kautta vaatii käyttäjätunnuksen ja salasanan.

Sivuja voi muokata myös versionhallinnan eli GitHubin kautta. Ensisijaisesti suositellaan kuitenkin CMS:n käyttöä, koska se on helpompaa. Tässä dokumentissa on kattavat ohjeet myös versionhallinnan kautta muokkaamiseen.

Sisällöntuottajille riittää kohtien ”Ohjeet sisällöntuottajille” ja ”Tietokantojen muokkaus” lukeminen. Loput ohjeet on tarkoitettu niille, jotka haluavat syventää tietojaan tai kehittää nettisivuja muutenkin kuin sisältöä tuottamalla.

## Ohjeet sisällöntuottajille

Suurin osa sivujen sisällöstä on kansioissa [content](https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/content) ja [data](https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/data).

Kansion `content` tiedostot ovat Markdown-tiedostoja (pääte .md) ja kansion `data` tiedostot JSON-tiedostoja (pääte .json).

Kansion `content` tiedostot sisältävät kirjoitettua tekstiä, ja kansio `data` toimii tietokantana. Yleissääntönä kaikki leipäteksti on `content`-kansiossa ja kaikki listamuotoinen tieto `data`-kansiossa.

### Sisällön muokkaus

Markdown on helppo tapa kirjoittaa muotoiltua tekstiä. Sen periaatteen ymmärtää yleensä jo katsomalla valmiita .md-tiedostoja. Tarkemmat ohjeet Markdownin kirjoittamiseen löytyvät sivulta https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

Nettisivujen tekstisisältöä päivitetään muokkaamalla kansion [content](https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/content) tiedostoja. Ohjeet muokkaukseen:

  1. kirjaudu sisään tanssikerhon tunnuksilla \*
  2. valitse .md-tiedosto, jota haluat muokata
  3. klikkaa kynän kuvaa avautuneen dokumentin oikeassa yläkulmassa (Edit this file)
  4. tee haluamasi muutokset
  5. paina lopuksi painiketta ”Commit changes” (muut tekstikentät voi jättää tyhjiksi)

Muutokset eivät tule suoraan nettisivuille, vaan ne tarkistetaan ennen julkaisua.

\* Sivuja voi muokata myös omilla tunnuksilla. Ilmoita tunnuksesi projektin omistajalle @Gredu, niin sinut voidaan lisätä kehittäjäryhmään. Tällöin päivityksesi hyväksytään automaattisesti ilman tarkistusta.

Jokaisen .md-tiedoston alussa on kolme viivaa `---`. Näistä viivoista ei tarvitse välittää. Älä muuta mitään, mikä on viivojen välissä.

Oikean tiedoston löytää helpoimmin sivun osoitteen perusteella. Jos osoite on esimerkiksi https://tanssikerho.pohjalaiset.fi/blogi/tanssilajit, sen loppuosa on `/blogi/tanssilajit`. Sivun sisältö on tällöin todennäköisesti tiedostossa `/content/blogi/tanssilajit.md`.

### Tietokantojen muokkaus

Tietokantamainen sisältö on kansiossa [data](https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/data).

Tietokannat on kirjoitettu JSON-muodossa. Senkin kirjoitustavan (syntaksin) ymmärtää yleensä jo tiedostoa katsomalla. JSONin kanssa on kuitenkin oltava huolellinen, sillä siihen syntyy helposti kirjoitusvirheitä. Jos epäilet virhettä, kopioi .json-tiedoston koko sisältö [tarkistimeen](https://jsonlint.com/), joka näyttää mahdolliset virheet.

Yleinen virhe JSONissa on ylimääräinen pilkku: listan viimeisen kohdan perään ei tule pilkkua.

Tietokantojen sisällöt:

  - [board.json](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/data/board.json) – hallituksen jäsenet
  - [courses.json](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/data/courses.json) – kurssiajat ja lajit
  - [courseMeta.json](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/data/courseMeta.json) – kurssien alkamis- ja päättymisajat sekä opettajat
  - [prices.json](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/data/prices.json) – kurssien hinnat

Päivämääriä muokattaessa on erityisen tärkeää säilyttää muoto `YYYY-MM-DD`. Näin sivusto ymmärtää tapahtumien keskinäisen järjestyksen eli sen, mikä tapahtuu ennen mitäkin.

**Sisällöntuottajien ei tarvitse lukea tätä pidemmälle.** Yllä olevilla ohjeilla selviää useimmista päivityksistä. Seuraavissa alaluvuissa käydään tarkemmin läpi yleisimmät tilanteet.

#### Tiedotteen muokkaaminen

Tiedote on tiedostossa [content/tiedote.md](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/content/tiedote.md). Tiedoston alussa on kenttä `draft`, jonka arvo on `true` tai `false`. Arvolla `true` tiedote on piilotettu ja arvolla `false` se näkyy sivuilla.

Tiedote näkyy etusivulla erittäin näkyvällä paikalla. Sitä kannattaa siksi käyttää vain tärkeisiin asioihin.

#### Uuden tapahtuman luominen

Uusi tapahtuma luodaan tekemällä uusi tiedosto kansioon [tapahtuma](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/content/tapahtuma/).
Helpointa on kopioida vanha tapahtuma ja muuttaa sen metatietoja. Metatiedot ovat `---`-viivojen välissä.

#### Ilmoittautumislinkin päivittäminen

Ilmoittautumislinkki päivitetään tiedostoon [config/_default/params.yaml](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/config/_default/params.yaml). Linkki kirjoitetaan kenttään `signin` lainausmerkkien väliin.

#### Etusivun ilmoittautumislaatikon päivittäminen

Laatikon painikkeen teksti (`button`) ja lyhyet faktat (`facts`) ovat tiedoston [content/etusivu.md](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/content/etusivu.md) alussa kentässä `signup`. Vaihda painikkeen tekstiin oikea kausi samalla, kun päivität ilmoittautumislinkin. Hinnat tulevat automaattisesti tiedostosta `data/prices.json` ja kurssien kellonajat tiedostosta `data/coursesMeta.json`.

Kauden toisen tunnin jälkeen painike vaihtuu automaattisesti kentän `signup.late` tekstiin ja vie sähköposti-ilmoittautumisen ohjeisiin. ”Mikä kurssi sopii minulle?” -laatikon tekstit ovat kentässä `courseGuide`.

Kun tiedostossa `data/courses.json` ei ole enää tulevia tunteja, ilmoittautumispainike piiloutuu ja sen tilalla näytetään kentän `offSeason` teksti (tiedostossa `content/etusivu.md`). Painike palaa, kun uuden kauden tunnit lisätään. Kauden nimi (esimerkiksi ”Kevät 2027”) päätellään seuraavan tunnin päivämäärästä.

#### Hallitussivun päivittäminen

Hallituksen jäsenet ovat tietokannassa [board.json](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/data/board.json). Henkilölle lisätään kuva tallentamalla se kansioon [board](https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/static/img/board) ja viittaamalla siihen board.json-tiedoston kentässä `pictures`. **Kuvan koon tulee olla 214 × 220 px tai kuvasuhteeltaan sama.**

### Monipuolisempi sisällön esittäminen

Kansio [content](https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/content) sisältää kaiken tekstisisällön Markdown-muodossa. Markdown-tiedostossa voi käyttää myös Hugon lyhytkoodeja (shortcodes). Niiden avulla tekstiin voi upottaa esimerkiksi YouTube- tai Vimeo-videoita. Jos sisällön esittämiseen tarvitaan jotain erikoisempaa, uusia lyhytkoodeja voi tehdä itse tai pyytää.

Hugon valmiiden lyhytkoodien ohjeet löytyvät [Hugon sivuilta](https://gohugo.io/content-management/shortcodes/).

Esimerkiksi YouTube-video upotetaan seuraavasti:
```
{{< youtube id="GcpiJZKgW8s" class="media">}}
```
Projektissa on lisäksi omia lyhytkoodeja, joita ei ole dokumentoitu Hugon sivuilla. Sisällöntuottajien käytössä ovat muun muassa seuraavat:

  - `{{% address %}}` – lisää Bottan osoitteen
  - `{{% bank %}}` – lisää pankkitiedot
  - `{{< footnote >}} tekstiä välissä {{< /footnote >}}` – pienentää välissä olevan tekstin; tarkoitettu alaviitteille
  - `{{< link facebook|whatsapp|signin >}}` – lisää valitun linkin
  - `{{< twoColumnImage imgPlacement="left|right" height="n" src="url" alt="kuvaus" >}}` – kuva ja teksti kahdessa sarakkeessa. `alt` on kuvan lyhyt kuvaus ruudunlukijoille. `src` viittaa kansioon https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/static/img/picture, jonka alikansioissa `mobile` ja `desktop` on oltava samannimiset kuvat. `height` määrittää kuvan vähimmäiskorkeuden; laatikko kasvaa tekstin mukana.

Lyhytkoodeissa on käytettävä oikeita merkkejä: joko `%` tai `< >`. Merkkiä `%` käytettäessä lyhytkoodin sisältö käsitellään Markdownina, merkkejä `< >` käytettäessä ei. Oikea muoto selviää lähinnä tästä dokumentista tai lyhytkoodin lähdekoodista.

### Usealla sivulla esiintyvät tiedot

Usealla sivulla toistuvat tiedot ovat tiedostossa [config/_default/params.yaml](https://github.com/pohjalaisten-tanssikerho/web-page/blob/master/config/_default/params.yaml). Tiedostossa on seuraavat kentät:

  - `address` – yhdistyksen osoite
  - `bank` – pankkitiedot
  - `links` – yleisesti käytettyjä linkkejä
    - `signin` – ilmoittautumislinkki

Tiedosto on kirjoitettu YAML-muodossa, jonka syntaksi on myös helppo omaksua.

## Ohjeet kehittäjille

Sivut on rakennettu Hugolla, joka on staattinen sivugeneraattori. Hugo on dokumentoitu kattavasti sen [kotisivuilla](https://gohugo.io), mutta pelkän dokumentaation avulla alkuun pääseminen voi olla työlästä. Aloittaa kannattaa Hugon [opetusvideoista YouTubessa](https://www.youtube.com/watch?v=qtIqKaDlqXo&list=PLLAZ4kZ9dFpOnyRlyS-liKL5ReHDcj4G3).

Projekti käyttää [SCSS:ää](https://sass-lang.com/), joka on CSS-esiprosessori. SCSS-tiedostot ovat kansiossa [assets/sass/](https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/assets/sass).

Tavoitteena on, että sivut näyttävät hyviltä 320–1920 px (Full HD) leveillä näytöillä. Tätä kapeampia tai leveämpiä näyttöjä ei tueta.

### Suositeltu tapa kehittää sivuja

Kloonaa projekti omalle koneellesi. Hugo osaa käynnistää sivut paikallisella palvelimella, jolloin tehdyt muutokset näkyvät välittömästi.

Kun Git ja Hugo on asennettu, projektin voi hakea ja palvelimen käynnistää seuraavasti:
```bash
git clone https://github.com/pohjalaisten-tanssikerho/web-page.git
cd web-page
hugo server
```
Jos muita palvelimia ei ole käynnissä, sivut näkyvät osoitteessa http://localhost:1313/tanssikerho

Älä tee muutoksia `public`-kansioon. Hugo rakentaa sen komennolla `hugo`, ja se sisältää sivuston julkaistavan version.

### Lyhytkoodit

Projektin omat lyhytkoodit ovat kansiossa [shortcodes](https://github.com/pohjalaisten-tanssikerho/web-page/tree/master/layouts/shortcodes).

### Projektin periaatteita

Sivuja päivittävät myös henkilöt, joilla ei ole ohjelmointitaustaa. Sisällön tuottaminen on siksi pidettävä mahdollisimman yksinkertaisena, eikä sisällöntuottajien pitäisi joutua koskemaan lyhytkoodien toteutukseen tai sivupohjiin (layouts). Esimerkiksi usealla sivulla toistuva tieto tallennetaan tiedostoon `config/_default/params.yaml` ja haetaan sieltä lyhytkoodeilla. Näin sisällöntuottajan tarvitsee muokata vain yhtä tiedostoa, ja tieto pysyy yhdessä paikassa helposti ylläpidettävänä.

### Projektin kieli

Koodi kirjoitetaan englanniksi, eli muuttujien ja funktioiden nimet ovat englanninkielisiä. Keskustelua voi käydä suomeksi tai englanniksi. Git-commitien otsikot kirjoitetaan mieluiten englanniksi noudattaen [hyviä commit-viestien käytäntöjä](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53). Lyhyesti:

  - käytä imperatiivia (käskymuotoa)
  - kirjoita kuin otsikko (iso alkukirjain, ei pistettä loppuun)

### Keskeneräisiä kehitysideoita ja suunnitelmia

Projektiin saa lähettää koodia. Alla on muutamia keskeneräisiä ideoita.

#### Tiedotukset ja kurssitiedot suoraan Google-kalenterista

Tiedotukset ja kurssiaikataulu kirjataan tällä hetkellä .json-tiedostoihin, mikä ei ole kovin käyttäjäystävällistä. Olisi hyvä, jos sisällöntuottajat voisivat luoda tapahtumat, tiedotukset ja kurssiaikataulut suoraan Google-kalenteriin, josta sivusto hakisi tarvitsemansa tiedot.

**Tämä toiminnallisuus on toteutettu osittain.** Kehitys keskeytettiin, koska Google-kalenterin käyttö voi olla yhtä hankalaa kuin CMS:n. Sisältö tuotetaan mieluiten CMS:llä myös hakukoneoptimoinnin vuoksi: jälkikäteen ladattava sisältö voi olla hakukoneille vaikeampi indeksoida.

Toiminnallisuuteen liittyvä koodi on kuitenkin jätetty projektiin siltä varalta, että tapahtumat ja kurssiaikataulut halutaan myöhemmin siirtää Google-kalenteriin.

#### Viestin lähettäminen lomakkeella

Sivuilla näkyvät tällä hetkellä kaikkien sähköpostiosoitteet. Parempi ratkaisu olisi oma viestinlähetyssivu, jolta viestin voi lähettää kullekin hallituksen jäsenelle tietämättä tämän sähköpostiosoitetta. Viesti välittyisi suoraan vastaanottajan sähköpostiin. Osoite saa tulla ilmi, jos hallituksen jäsen vastaa viestiin.

Netlify tukee tätä ominaisuutta, mutta ei ole varmaa, kuinka helppoa sen säätäminen on hallitukselle, jossa ei ole teknistä osaamista. Viestien lähettämisessä ei saisi ilmetä ongelmia, kun uusi hallitus aloittaa toimintansa.

#### Kurssiaikataulun parantaminen kurssisivuilla

Kurssiaikataulu näyttää hyvältä pienellä näytöllä, mutta isolla näytöllä se on liian kapea. Lisäksi jo menneet lajit olisi hyvä himmentää tai erottaa muulla tavalla, jotta käyttäjä näkee helposti, mikä laji on seuraavana vuorossa.

Yksi mahdollinen ratkaisu on kahden sarakkeen asettelu, jota varten on jo olemassa lyhytkoodi. Tarvitaan siis enää neljä kuvaa.
