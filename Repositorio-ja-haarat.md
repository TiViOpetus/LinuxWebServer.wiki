# Yksi projekti, useampi tekijä
Kun useampi henkilö tekee samaa projektia, versiohallinan avulla on mahdollista tehdä töitä samanaikaisesti. Github-repositoriossa on aina olemassa ns. päähaara `main`. Ohjelman valmis tuotantoversio tallennetaan siihen. Sen alle luodaan tavallisesti haara, jolle annetaan nimeksi `development`. Tämän alle sitten luodaan omat haarat kullekin sivulle tai sivun tekijälle. Seuraavassa kuvassa haarat on nimetty sivun mukaan. `index.html`-sivu tehdään suoraan `development`-haaraan. Myös valikoille tms. toistuville elementeille voidaan tehdä omat haarat. Eritysesti valikot kannattaa tehdä sitten, kun sivusto on valmis.

<img width="521" height="311" alt="Haarat" src="https://github.com/user-attachments/assets/b68892b6-760a-469f-b8ce-069108edf399" />

Työskentely kannattaa tehdä seuraavasti:

1. Luodaan `development`-haara tyhjästä `main`-haarasta. 
2. Kloonataan repositorio ryhmän kaikkiin tietokoneisiin.
3. Sovitaan käytettävät fontit ja värisävyt
4. Ryhmän vetäjä luo Bootstrap Studio -projektin jotain sopivaa mallia käyttäen ja tekee fontti- ja värimääritykset. Jos kuvat ovat valmiina ladataan myös ne projektiin. Samalla voi luoda kotisivun `index.html`
5. Tallennetaan projekti `development`-haaraan.
6. Viedään sivut ja siihen liittyvät kansiot `Export`-toiminnolla paikalliseen repositorioon
7. Vahvistetaan (commit) muutokset Github Desktopin avulla ja päivitetään `development`-haara Githubissa (push origin).
8. Luodaan `development`-haarasta uudet haarat kutakin sivua varten
9. Luodaan sivut ja tehdään Export
10. Vahvistetaan (commit) muutokset Github Desktopin avulla. Jätetään päivittämättä Bootstrap Studio -projektin tiedosto poistamalla siitä rasti.
11. Päivitetään sivun haara Githubissa (push origin).
12. Kun sivu toimii, projektin vetäjä voi päivittää sivun haaran `development`-haaraan. 
13. Kun kaikki sivut ovat valmiina päivitetään `main`-haara `development`-haaran mukaisesti. Jätetään Bootstrap Studion projektitiedosto pois.

> ⚠️ Yksisivuiset mallit tekevät sivustosta yhden pitkän www-sivun, joka on yleensä jaettu osiin (section), jotta navigointi sivun sisällä onnistuisi. Tästä rakenteesta johtuen niiden muokkaaminen saattaa olla todella työlästä. Helpommalla pääsee, kun valitsee malliksi jonkin monisivuisen vaihtoehdon.
