---
title: Pohjalaisten tanssikerho (POT)
categories:
- etusivu
description: Opetusta, bileitä ja ekskursioita. Pohjalaisten tanssikerho tuo opiskelijan
  elämään tanssin iloa.
# Etusivun ilmoittautumislaatikko. Linkki on tiedostossa config/_default/params.yaml (signin)
signup:
  button: Ilmoittaudu kevään kursseille
  facts:
  - Tule yksin tai parin kanssa
  - Kaksi ensimmäistä kertaa ilmaiseksi
  # Näytetään automaattisesti kauden toisen tunnin jälkeen
  late:
    button: Kysy paikkaa kesken kauden
    facts:
    - Tule yksin tai parin kanssa
    - Yksi ilmainen kokeilukerta
# "Mikä kurssi sopii minulle?" -laatikko. showDances näyttää alkeiskurssin lajit tiedostosta data/courses.json
courseGuide:
- who: En ole tanssinut ennen
  course: Alkeet
  page: /kurssi/kausi/alkeet.md
  showDances: true
- who: Olen käynyt alkeet tai tanssinut muualla
  course: Alkeisjatko
  page: /kurssi/kausi/alkeisjatko.md
  note: Kaksi ryhmää, joissa on eri lajit.
- who: Perusteet ovat jo hallussa
  course: Jatko
  page: /kurssi/kausi/jatkokurssi.md
# Näytetään automaattisesti, kun data/courses.json-tiedostossa ei ole enää tulevia tunteja
offSeason: Kausi on päättynyt. Seuraavan kauden kurssit julkaistaan näillä sivuilla.
---
# Paritanssin huumaa opiskelijoille!

{{< twoColumnImage imgPlacement="right" height="400" src="annika-juuso.jpg" alt="Tanssipari tanssii lähekkäin" >}}
## Tule sellaisena kuin olet

POT on opiskelijoiden ja opiskelijamielisten oma tanssikerho. Alkeiskurssilla et tarvitse aiempaa kokemusta etkä omaa paria: tunneilla paria vaihdetaan, joten tutustut samalla uusiin ihmisiin.

Tunneilla opettavat ammattiopettajat, joilla on monen vuoden kokemus. Myös kerhon lämminhenkinen yhteisö auttaa alkuun.

Kurssit kestävät lukukauden, ja opetuskertoja on 14.
{{< /twoColumnImage >}}

{{< twoColumnImage imgPlacement="left" height="400" src="minttu-ilmari.jpg" alt="Hymyilevä tanssipari tanssilattialla" >}}
## Monta lajia, monta tunnelmaa

Kursseillamme opit yleisimmät lajit, joita suomalaisilla tanssilavoilla tanssitaan. Alkeissa aloitetaan muutamasta lajista, ja myöhemmillä kursseilla niitä tulee lisää. Niillä pärjäät myös häissä ja opiskelijabileissä. Tangossa on draamaa, fuskussa leikillisyyttä, buggissa vauhtia, valssissa arvokkuutta ja bachatassa herkkyyttä. Varmasti jokaiselle löytyy oma suosikki!

Viikoittaisten kurssien lisäksi järjestämme tanssibileitä, tiiviskursseja ja ekskursioita. Kurssilaisena pääset myös Hämäläis-Osakunnan tanssikerhon tanssibileisiin.

Tervetuloa iloiseen joukkoomme! Nähdään tanssilattialla!
{{< /twoColumnImage >}}

# Pohjalaiset osakunnat

Pohjalaisten tanssikerho ry on itsenäinen voittoa tavoittelematon yhdistys, jonka juuret ovat Pohjalaisissa osakunnissa. Osakuntalaiselle (VN, PPO, EPO) opiskelijalle tanssikerho tarjoaa kursseja [alennettuun hintaan]({{< ref "/kurssi/hinnasto-ja-maksaminen.md" >}}).

{{< center >}} {{< figure class="logo" caption="Vasa Nation" alt="Vasa Nation osakunnan vaakuna" link="http://vasa.nation.fi" src="/img/logo/vn.png" width="220" height="220" >}} {{< figure class="logo" caption="Pohjois-Pohjalainen osakunta" alt="Pohjois-Pohjalaisen osakunnan vaakuna" link="http://pohjoispohjalaiset.fi" src="/img/logo/ppo.png" width="220" height="220" >}} {{< figure class="logo" caption="Etelä-Pohjalainen osakunta" alt="Etelä-Pohjalaisen osakunnan vaakuna" link="http://epo.osakunta.fi" src="/img/logo/epoOriginal.png" width="250" height="220" >}} {{</ center >}}

[Lue lisää osakunnista ja Pohjalaisten valtuuskunnasta]({{< ref "/ry/pohjalaisten-valtuuskunta.md" >}})
