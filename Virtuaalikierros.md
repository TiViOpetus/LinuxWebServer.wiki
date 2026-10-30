# Virtuaalikierros
Sivustoon lisätään **Marzipano Tool**-työkalulla tehdyt virtuaalikierrokset EK3A ja EK4A rakennuksissa sijaitsevista TiVi:n tiloista. Sovellus tuottaa joukon tiedostoja ja kansioita ja pakkaa ne ZIP-tiedostoon. Kansiosta `app-files` löytyy seuraavat tiedostot, jotka nimetään uudelleen ennen niiden siirtämistä tuotantopalvelimelle. Uudelleen nimeäminen on välttämätöntä, koska sivustossa voi olla vain yksi `index.html`-sivu. Myös muut tiedostot kannattaa nimetä uudelleen, jos sivustoon tulee useampia virtuaalikierroksia. Tiedostojen nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Nimi | Muutettu nimi | Tarkoitus |
|---|---|---|
`index.html` | `ek3.html` | Virtuaalikierroksen sivu, joka lataa tarvittavan datan ja javaScript-koodin
`index.js` | `ek3.js` | Koodi, joka mahdollistaa tiloissa liikkumisen ja muun toiminnallisuuden
`data.js` | `ek3data.js` | Kuvien ja linkkien sijaintiin ja asentoihin liittyvät tiedot
`style.css` | | Virtuaalikierroksen tyylimääritykset
`tiles` | | Mosaiikit, joista 360-kuva muodostetaan selaimessa
`img` | | Panikkeiden ja muiden käyttöliittymäelementtien kuvakkeet
`vendor` | | Marzipanon renderöintiin liittyvä koodi

## Muutokset html-tiedostoon
Kun tiedostojen nimiä muutetaan, ne on kirjattava html-tiedostoon, jotta se löytää javaScript-tiedostot uusilla nimilla. Tiedostojen polut löytyvät html-tiedoston lopusta. Muutettuna se näyttää seuraavalta:

```html
<script src="vendor/screenfull.min.js" ></script>
<script src="vendor/bowser.min.js" ></script>
<script src="vendor/marzipano.js" ></script>

<script src="ek3data.js"></script>
<script src="ek3.js"></script>

</body>
</html>
```` 
Kun tiedostot on siirretty www-palvelimelle `/var/www/html`-hakemiston sisältö näyttää seuraavalta:

<img alt="image" src="https://github.com/user-attachments/assets/52df5e94-2914-43c4-aaa4-b4b1206134fc" />

_Palvelimen `assets`-kansiosta löytyvät Bootstrap Studion luomat javaScript- ja CSS-tiedostot sekä sivuilla käytetyt kuvat. Kansiot `img`, `tiles` ja `vendor` sisältävät Marzipanolla luotujen sivujen kuvat ja kuvakkeet sekä javascript-kirjastoja. `style.css` on Marzipanon luoma tyylitiedosto. Karttojen  tyylit on määritelty `mapstyles.css`-tiedostossa. Loput tiedostot ovat eri sivujen html-tiedostoja._