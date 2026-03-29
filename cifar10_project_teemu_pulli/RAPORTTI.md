# CIFAR-10-luokitteluprojekti – raportti

**Nimi:** Teemu Pulli  
**Päivämäärä:** 29.03.2026  

---

## 1. Johdanto

Tässä projektissa toteutettiin CIFAR-10-kuvaluokittelu kahdella eri neuroverkkoarkkitehtuurilla: täysin yhdistetyllä neuroverkolla (FCN) ja konvoluutioneuroverkolla (CNN).

Projektin tavoitteena oli vertailla mallien:
- suorituskykyä  
- oppimiskäyriä  
- parametrien määrää  
- opetusaikaa  

sekä analysoida, miksi CNN soveltuu kuvadatalle paremmin kuin FCN.

CIFAR-10 sisältää 60 000 värikuvaa, jotka kuuluvat 10 eri luokkaan. Kuvien koko on 32×32 pikseliä ja niissä on kolme värikanavaa. Tämä tekee tehtävästä huomattavasti haastavamman kuin esimerkiksi MNIST-numeroiden luokittelu.

---

## 2. Data ja esikäsittely

Molemmissa malleissa:
- kuvat normalisoitiin välille 0–1 jakamalla pikseliarvot luvulla 255  

FCN-mallia varten:
- kuvat litistettiin 3072-ulotteisiksi vektoreiksi  

CNN-mallissa:
- kuvat säilytettiin muodossa `(32, 32, 3)`  

Lisäksi CNN:ssä käytettiin **data augmentationia**:
- peilaus  
- rotaatio  
- zoomaus  

Tämä paransi mallin yleistymiskykyä ja vähensi ylisovittamista.

---

## 3. Toteutetut mallit

### FCN-malli

FCN koostui:
- Dense-kerroksista  
- batch normalizationista  
- dropoutista  

Heikkous:
- ei hyödynnä kuvan spatiaalista rakennetta  

---

### CNN-malli

CNN sisälsi:
- konvoluutiokerroksia  
- max pooling -kerroksia  
- batch normalizationia  
- dropoutia  
- data augmentationia  

CNN oppii:
- reunoja  
- kulmia  
- tekstuureja  
- muotoja  

---

## 4. Tulokset

| Mittari | FCN | CNN |
|--------|-----|-----|
| Test accuracy | 49,81 % | 81,97 % |
| Parametrit | 1 741 962 | 305 706 |
| Opetusaika | 180,63 s | 1115,54 s |
| Paras validation accuracy | 50,0 % | 83,04 % |

**Havainnot:**
- CNN oli selvästi tarkempi  
- CNN käytti vähemmän parametreja  
- FCN oli nopeampi, mutta heikompi  

---

## 5. Oppimiskäyrien analyysi

### FCN
- oppi peruspiirteitä  
- jäi rajalliseksi  
- ei muodostanut vahvoja yleistyviä piirteitä  

### CNN
- parempi validation accuracy  
- parempi yleistyminen  
- vähemmän ylisovittamista  

---

## 6. Parametrien määrä ja opetusaika

- FCN: **1 741 962 parametria**
- CNN: **305 706 parametria**

CNN oli:
- tehokkaampi  
- tarkempi  

Opetusaika:
- FCN: nopeampi  
- CNN: hitaampi (konvoluutiot lisäävät laskentaa)  

---

## 7. Visualisoinnit ja virheanalyysi

CNN:
- antoi useammin oikealle luokalle korkeimman todennäköisyyden  

Vaikeat tilanteet:
- epäselvät kuvat  
- osittain peittyneet kohteet  
- häiritsevä tausta  
- visuaalisesti samankaltaiset luokat  

Tyypilliset sekoittuvat luokat:
- cat ↔ dog  
- automobile ↔ truck  
- deer ↔ horse  
- ship ↔ airplane  

Confusion matrix auttoi tunnistamaan virheet.

---

## 8. Miksi CNN toimii paremmin kuin FCN?

**1. Paikallinen rakenne**
- CNN tunnistaa pieniä kuvioita (reunat, tekstuurit)

**2. Spatiaalinen informaatio säilyy**
- FCN menettää rakenteen litistyksessä  

**3. Parametrien tehokkuus**
- CNN käyttää vähemmän parametreja paremmin  

---

## 9. Kokeilut ja jatkokehitys

Käytetyt tekniikat:
- dropout  
- batch normalization  
- data augmentation  
- early stopping  
- ReduceLROnPlateau  

Mahdollinen jatkokehitys:
- syvempi CNN  
- lisää augmentointia  
- eri optimointialgoritmit  
- learning rate -säätö  
- FCN:n optimointi  
- valmiit arkkitehtuurit (esim. ResNet)  

---

## 10. Johtopäätökset

CNN oli selvästi parempi:

- FCN: **49,81 %**
- CNN: **81,97 %**

Lisäksi:
- CNN käytti vähemmän parametreja  
- arkkitehtuuri ratkaisee enemmän kuin mallin koko  

Vaikka CNN oli hitaampi:
-> sen suorituskyky oli ylivoimainen  

---

## 11. Tekoälyn käyttö

Tekoälyä käytettiin:

- koodirungon ideointiin  
- visualisointien suunnitteluun  
- raportin rakenteen hahmotteluun  
- virhetilanteiden ratkaisuun  

Kaikki ratkaisut:
- testattiin  
- tarkistettiin  
- muokattiin itse ennen palautusta