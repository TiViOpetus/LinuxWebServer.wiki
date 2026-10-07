# Hallintaliittymä sivuston ylläpitäjälle

1. Asennetaan Curl, joka puuttuu oletuksena Debian-jakelusta:
```shell
apt update
apt install curl
```
2. Haetaan Curl-komennolla Webminin asennusskripti Githubista ja suoritetaan se:
```shell
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sh webmin-setup-repo.sh
```
3. Asennetaam Webmin:
```shell
apt-get install --install-recommends webmin usermin
```
## Webmin-hallinta selaimella
Hallinta tapahtuu asennuksen jälkeen ottamalla yhteys selaimella palvelimeen IP-osoitteella ja antamalla porttinumeroksi `10000`. Kirjautumiseen käytetään ensimmäisellä kerralla osoitetta https://palvelimen_ip:10000. Selain ei kuitenkaan suoraan salli kirjautumista, koska palvelimella ei ole julkista sertifikaattia. Hyväksy kirjautuminen tästä huolimatta ja käytä kirjautumiseen `root`-tunnusta ja sen salasanaa.

<img alt="image" src="https://github.com/user-attachments/assets/cba5626a-fe58-4912-a66c-c62e2b0f717a" />


## Sivuston ylläpitäjän oikeuksien rajoittaminen
Sivuston ylläpitäjä ei tarvitse oikeuksia palvelimen yleiseen ylläpitoon tai web-palvelun konfiguraatioiden muuttamiseen. `root`-käyttäjällä on täydet oikeudet kaikkiin toimintoihin, jolloin sen käyttäminen voi olla riskialtista sivuston sisällön ylläpitämisessä. Tästä syystä ylläpitäjälle kannattaa tehdä erillinen tunnus. Seuraavassa esimerkissä hänelle on tehty webmin-tunnus `yllapitaja`.

<img alt="image" src="https://github.com/user-attachments/assets/f31fa413-bcd6-4bbd-9c8b-2c681ba7da24" />

_Valitse Webmin-käyttäjien hallinta (1) ja luo uusi pääkäyttäjätason tunnus (2)_

<img alt="image" src="https://github.com/user-attachments/assets/854fbba3-58b1-461b-ac19-4903fc9bd6e4" />

_Määrittele tunnus, nimitiedot ja salasana (1). Valitse tämän jälkeen moduulit, joita ylläpitäjä voi käyttää (2)._
 
<img alt="image" src="https://github.com/user-attachments/assets/a08f07e6-041c-4a5c-8b82-dc70122a4ab2" />

_Valitse sopivat työkalut, kuten tiedostohallinta `File Manager` ja lataukset `Upload and Download`. Kuvassa on valittu myös muita työkaluja. jotka eivät ole välttämättömiä. Klikkaamalla työkalun nimeä pääsee tekemään tarkempia asetuksia._

<img alt="image" src="https://github.com/user-attachments/assets/13995d46-0dcc-48f6-a4ab-000f0187eed4" />

_Oletusasetuksen `$Home` tilalle on lisätty polku `/var/www/html`, joka rajoittaa pääsyn vain sivuston ylläpidossa tarvittavaan hakemistoon._

Lataustyökalussa oletuksena latauksia voi tehdä kaikkiin hakemistoihin`/`-asetuksella. Sen tilalle voisi myös asettaa polun `/var/www/html`.

Ylläpitäjälle voi rakentaa valmiiksi työkaluja palvelimen tilan seuraamiseen. Seuraavassa kuvassa näkyy levytilan hallintaa tarkoitettu `Disk Space`-monitori, joka muuttaa tilaa, jos levytilaa on alle 10% jäljellä. Lisäksi kannattaa luoda monitorit Web-palvelun tärkeimpien palvelinten tiloista.

<img alt="image" src="https://github.com/user-attachments/assets/40a54351-5538-4f23-ba3b-31b548c5ed74" />

_Kuvassa ylläpitjä on kirjautunut omilla tunnuksillaan Webminiin. Hänellä on rajoitettu määrä tyäkaluja käytössään.  Valmiit tilan monitorointityökalut on poistettu ja niiden tilalle on tehty NGINX-palvelimen ja SSH-palvelimen toimintaa sekä vapaata levytilaa seuraavat monitorit._

<img alt="image" src="https://github.com/user-attachments/assets/67e9b706-ff46-4733-b7a4-a8669993d6fc" />

_Ylläpitäjä lataa haluamansa sivut ja niihin liittyvät resurssit `File Manager`-työkalulla. Edellä kuvatuilla asetuksilla se näyttää suoraan oikean hakemiston web-palvelimella. Huomaa, että kansioita, kuten `assets`-kansio, ladattaessa on muistettava valita `Directory Upload`-asetus._
