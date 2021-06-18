# Palvelukartan upotusohjeet

Palvelukartan yksittäisiä näkymiä voi upottaa osaksi mitä tahansa
verkkosivua.

# Upotustyökalu

Kun kartta on haluamassasi näkymässä, klikkaa sivun oikeassa
yläkulmassa olevaa menu nappia. Menusta löytyy upotustyökalu. Pääset esikatselemaan, miltä äskeisen näkymän upotettu versio
näyttäisi. Voit myös säätää upotuksen kokoa ja muita
asetuksia. Lopuksi voit kopioida sivun alalaidassa olevan upotuskoodin
osaksi haluamaasi sivua.


# Upotusnäkymien osoitteet

Jos on tarvetta luoda automaattisesti useita upotusnäkymiä eri
kriteereillä, kuvaamme seuraavaksi eri upotusnäkymien
URL-osoitteiden muodon ja parametrit eri näkymille. Mallia
upotuskoodin iframen laatimiseen voi ottaa Palvelukartanupotustyökalun
upotuskoodista.

## Upotuksen kieli

Upotuksen kieli määräytyy sen osoitteen kieliparametrin mukaan, kuten
itse palvelukartallakin. Suomenkieliset upotusosoitteet alkavat siis
 `http://palvelukartta.hel.fi/fi/embed/`, ruotsinkieliset
 `http://palvelukartta.hel.fi/sv/embed/` ja englanninkieliset
 `http://palvelukartta.hel.fi/en/embed/`

## Yleiset parametrit

### Taustakartta
Kaikissa upotusnäkymissä voi käyttää seuraavia valinnaisia
query-parametreja URL-osoittessa. Osa parametreista löytyy myös upotustyökalusta visuaalisena.

|  Parametri | Oletusarvo | Kuvaus | Arvot | |
|------------|-------------|----------|--------|--|
| `map`      |  `servicemap` | taustakartta | `servicemap` | palvelukartta | 
|            |             |             | `accessible_map` | suurikontrastinen kartta |
|            |             |             | `ortographic` | ortografinen ilmakuva |

### Toimipisterajaus
Niissä upotusnäkymissä, joissa URL-osoite ei muulla tavoin
määrää näytettäviä toimipisteitä, voidaan lisäksi käyttää
seuraavaa parametria.

| Parametri | Oletusarvo | Kuvaus | Arvot | |
|----------|-------|----------|--------|---|
| `level`    | `none`  | mitä toimipisteitä näytetään | `all` | kaikki |
|     |   | | `none` | ei mitään |
|     |   | | `common` | yleisimmät julkiset palvelut |

Arvoa `all` kannattaa välttää, sillä erilaisia toimipisteitä
tulee helposti kartalle liikaa. Yleisimmät julkiset palvelut
ovat koulut, terveysasemat ja päiväkodit.

### Alueellinen rajaus

Jos haluaa tehdä mielivaltaisen karttarajauksen, siihen
voi käyttää bbox-parametria, joka määrittää koordinaatteina
halutun alueen kartalla, jonka pitää näkyä upotuksessa.
_Parametri toimii vain näkymissä, joihin ei ole valittu
näkyviin katuosoitetta, toimipistettä tai palveluita. Jos
joku näistä on valittu, kartan rajaus mukautuu valittuihin
sisältöihin._

|  Parametri | Oletusarvo | Kuvaus | Arvot | |
|------------|-------------|----------|--------|--|
| `bbox`     |  -    | kartan rajat WGS-koordinaatteina, esim. 60.14294,24.83800,60.20365,24.99757 |  |


`bbox`-parametrin karttarajaus tulkitaan niin, että
upotuksen on pidettävä sisällään _vähintään_ määritellyt
parametrit, mutta upotuksen koosta ja muodosta riippuen
se voi sisältää laajemmankin alueen.

### Kaupunki
Kaupungit vot rajata asettamalla `city` parametrin. Jos parametria ei aseteta oletusarvoisesti rajausta kaupunkien mukaan ei tehdä. city=helsinki,espoo,kauniainen

|  Parametri | Oletusarvo | Kuvaus | Arvot | |
|------------|-------------|----------|--------|--|
| `city`     |   empty   | `city` parametrilla voi rajata minkä kaupungin alueella toimipisteitä näytetään. Arvot toimivat listana joka erotellaan pilkulla esim. `espoo,vantaa`. Jos arvoa ei anneta rajausta ei tehdä ja kaikki toimipisteet näkyvät. | `helsinki` | helsingin toimipisteet  |
| | | | `espoo` | espoon toimipisteet |
| | | | `kauniainen` | kauniaisen toimipisteet |
| | | | `vantaa` | vantaan toimipisteet |

### Toimipisteiden piilottaminen
Jos toimipisteet haluaa piilottaa onnistuu se `units=none` parametrilla

### HSL pysäkkien näyttäminen
Jos HSL pysäkit halutaan näyttää upotuksessa voi ne asettaa näkyväksi asettamalla parametrin `transit=1`. Oletusarvoisesti pysäkkejä ei näytetä upotuksissa ja pysäkit näkyvät parametrinkin kanssa vain lähelle kohdistetuissa näkymissä.

## Näkymät

Seuraavassa kuvataan tiiviisti eri näkymien osoitteiden rakenne.
Rakenne on sama kuin itse palvelukartan URL-osoitteissa.
Palvelukartan osoitteesta saadaan upotusosoite lisäämällä
osoitteeseen `hel.fi` -merkkijonon jälkeen merkkijono `/embed`.
Helpoiten osoitteita voi siis kokeilla palvelukartan
käyttöliittymässä tai upotustyökalussa.

### Yksittäinen toimipiste

    http://palvelukartta.hel.fi/fi/embed/unit/:id

`:id` on toimipisteen tunnus.

### Toimipisteet, jotka tarjoavat tiettyä palvelua

    http://palvelukartta.hel.fi/fi/embed/service/:id

`:id` on palvelun tunnus.

Vaihtoehtoisia parametreja palvelusivulle.

|  Parametri | Oletusarvo | Kuvaus |
|------------|-------------|----------|
| `lat`      |             | Lat ja lon tiedot keskittää kartan kyseisen koordinaattiin ja zoomaa lähitasolle. latitude tieto tarvitaan longitude tiedon kanssa |
| `lon`      |             | Lat ja lon tiedot keskittää kartan kyseisen koordinaattiin ja zoomaa lähitasolle. longitude tieto tarvitaan latitude tiedon kanssa |
| `hide_marker` | `false` |  hide_marker `true` tieto piilottaa oletusarvoisen punaisen karttamerkin |

### Kaupunginosan toimipisteet

    http://palvelukartta.hel.fi/fi/embed/division/:municipality/:id

tai

    http://palvelukartta.hel.fi/fi/embed/division?ocd_id=:ocd_ids

`:municipality` voi tällä hetkellä olla vain `helsinki`.
`:id` on muotoa `kaupunginosa:KAUPUNGINOSAN_NIMI`. Jälkimmäinen
muoto tukee pilkulla eroteltuna useaa kaupunginosaa, esimerkiksi
`helsinki%2Fkaupunginosa:kallio,helsinki%2Fkaupunginosa:sörnäinen`.

### Tekstihaku

    http://palvelukartta.hel.fi/fi/embed/search?q=:hakutermi

`:hakutermi` on vapaatekstihaun parametri.

### Palveluiden haku

    http://palvelukartta.hel.fi/fi/embed/search?service_node=1065,1066,1062

`service_node` on lista palvelujen id arvoja jotka on erotettu pilkuilla. Tätä hakua käytetään kun palveluluettelosta valitaan palveluita joita halutaan hakea

### Katuosoite

    http://palvelukartta.hel.fi/fi/embed/address/:municipality/:street/:number

`:municipality` on kunta, `:street` kadunnimi ja `:number` osoitteen
numero-osa.

### Alueet
#### Palvelualueen upotus
    http://palvelukartta.hel.fi/fi/embed/area?selected=health_station_district&lat=60.2049198&lng=24.8995213

`selected` on alueen id (administrative division type palvelukartan rajapinnassa).

Vaihtoehtoiset arvot: `lat` valitun osoiteen latitude-koordinaatti ja `lng` valitun osoitteen longitude-koordinaatti
numero-osa.

#### Maantieteellisen alueen upotus
    https://palvelukartta.hel.fi/fi/embedder/area?selected=neighborhood&districts=ocd-division/country:fi/kunta:helsinki/kaupunginosa:012,ocd-division/country:fi/kunta:helsinki/kaupunginosa:006&services=57,125,155
Maantieteellisten alueiden upotuksessa voidaan käyttää lisäarvoja, joiden avulla näytetään tiettyjä alueita ja niiden toimipisteitä:

* `districts` on lista alueiden id:istä (administrative division palvelukartan rajapinnassa), joka määrittää mitkä alueet ovat valittuna.
* `services` on lista palveluista (id:t), joiden toimipisteet halutaan näyttää valittujen alueiden sisällä. Arvon pois jättäminen näyttää kaikki toimipisteet alueella.


## Muut upotukset

### Tapahtumien upotus avainsanalla

    http://palvelukartta.hel.fi/fi/embed/search?events=yso:p4354

Linked Events rajapinnan tapahtumien avainsanojen pohjalta voidaan luoda upotusnäkymä, joka näyttää tapahtumien toimipisteiden sijainnit ja listaa niiden tapahtumat. `events` arvolle voidaan antaa Linked Events rajapinnan avainsanan (keyword) id.

### Koordinaattipisteen upottaminen

    https://palvelukartta.hel.fi/fi/embed?lat=60.17174482127161&lon=24.934673309326172
