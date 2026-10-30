# Virtuaalikierros
Sivustoon lisätään **Marzipano Tool**-työkalulla tehdyt virtuaalikierrokset EK3A ja EK4A rakennuksissa sijaitsevista TiVi:n tiloista. Sovellus tuottaa joukon tiedostoja ja kansioita ja pakkaa ne ZIP-tiedostoon. Kansiosta `app-files` löytyy seuraavat tiedostot, jotka nimetään uudelleen ennen niiden siirtämistä tuotantopalvelimelle. Tiedostojen nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Nimi | Muutettu nimi | Tarkoitus |
|---|---|---|
`index.html` | `ek3.html` | Virtuaalikierroksen sivu, joka lataa tarvittavan datan ja javaScript-koodin
`index.js` | `ek3.js | Koodi, joka mahdollistaa tiloissa liikkumisen ja muun toiminnallisuuden
`data.js` | `ek3data.js | Kuvien ja linkkien sijaintiin ja asentoihin liittyvät tiedot
`tiles` | | Mosaiikit, joista 360-kuva muodostetaan selaimessa
`img` | | Panikkeiden ja muiden käyttöliittymäelementtien kuvakkeet
`vendor` | | Marzipanon renderöintiin liittyvä koodi

