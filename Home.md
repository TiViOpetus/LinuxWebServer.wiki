# NGINX-palvelimen asennus

Palvelin asennetaan VMWare-virtuaalikoneeseen, jonka käyttöjärjestelmänä on **Debian 13.6**. Käyttöjärjestelmä on asennettu suomenkielisenä, jolloin myöhemmin asennettavien tietokantojen kieliasetukset menevät oikein. 

**NGINX**-palvelin asennetaan pääteen avulla. Seuraavissa asennusohjeissa asennus tehdään `root`-tunnuksella, koska Debianissa ensimmäinen käyttäjä ei oletuksena kuulu `sudoers`-ryhmään. Näissä esimerkeissä ensimmäinen käyttäjä on `mikav`, mutta kaikki asennukset tehdään `root`-tunnuksella, jolloin useimmista ohjeista löytyvä `sudo`-komento voidaan jättää pois.

Web-palvelimen asennus aloitetaan vaihtamalla käyttäjäksi `root` ja päivittämällä asennusohjelman pakettiluettelo:

```shell
mikav@www2:~$ su
Salasana: 
root@www2:/home/mikav# apt update
Löytyi:1 http://security.debian.org/debian-security trixie-security InRelease
Löytyi:2 http://www.nic.funet.fi/debian trixie InRelease
Löytyi:3 http://www.nic.funet.fi/debian trixie-updates InRelease
All packages are up to date.                
root@www2:/home/mikav# 
```
> 💡 `~` tarkoittaa kotihakemistoa, `$` kertoo että käyttäjällä on tavallisen käyttäjän oikeudet. `#` ilmaisee, että käyttäjällä on pääkäyttöoikeudet.

Jatkossa komentojen yhteydessä näytetään vain komento, ei kehotetta. Kaikki tehdään `root`-käyttäjänä ellei erikseen mainita, että operaatio pitää tehdä tavallisena peruskäyttäjänä.

Palvelimen vaatimat asennuspaketit asennetaan komennolla:

```shell
apt install nginx
```

Web-palvelin käynnistetään komennolla
```shell
systemctl start nginx
```
`systemctl`-demoni (daemon) on ohjelma, joka huolehtii erilaisten ohjemistojen automaattisesta käynnitämisesta ja sammuttamisesta. Komennot Linuxissa noudattavat kaavaa `ohjelma verbi objekti`, esim `systemctl start nginx`: Käsketään `systemctl`-ohjelmaa tekemään käynnistys `nginx`-webpalvelimelle. Seuraavassa taulukossa on tärkeimpiä komentoja:

| Komento | Käyttötarkoitus |
|---|---|
`systemctl enable palvelunNimi` | Tekee palvelusta automaattisesti käynnistyvän
`systemctl start palvelunNimi` | Käynnistää palvelun tai ohjelman
`systemctl stop palvelunNimi` | Sammuttaa palvelun tai ohjelman
`systemctl restart palvelunNimi` | uudelleenkäynnistää palvelun tai ohjelman
`systemctl status palvelunNimi` | näyttää palvelun tai ohjelman tilan