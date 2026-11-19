# Leaflet-karttakirjasto

Sähköisissä asiointipalveluissa käytetään usein erilaisia karttoja. Vaihtoehtoja on runsaasti. Jos ei haluta käyttää API-avainta vaativia kirjastoja, kuten Google Maps tai Apple Maps -kirjastoja, voi valita avoimeen lähdekoodiin perustuvan Leaflet-kirjaston ja Open Street Map (OSM) -kartat. Suraavassa esimerkissä luodaan kartta, joka näyttää Rasekon kampukselta Eeronkuja 3: rakennuksista kiinnostuken kohteena olevan A-rakennuksen.

## Karttojen lataaminen ja karttasivun tyylit

Seuraavassa koodissa tehdään staattinen sivu, joka lataa kartan ja näyttää rakennuksen tiedot. Karttasivun tyylit on määritelty tiedostossa `mapstyles.css` ja karttakirjastoon liittyvässä tyylitiedostossa `leaflet.css`. Itse karttakirjasto ladataan käyttäjän selaimelle CDN-palvelusta (Content  Delivery Network) osoitteesta `https://unpkg.com`. Kartan keskipiste ja EK3A-rakennuksen sijainti on annettu **GPS**-koordinaatteina 60.4786 astetta pohjoista leveyttä ja  22.1636 astetta itäistä pituutta.

```html
<!DOCTYPE html>
<html lang="fi">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Kartta</title>

        <!-- Common style definitions for pages, stored locally -->
        <link rel="stylesheet" href="mapstyles.css">

        <!-- Leaflet map style definitions from a CDN -->
        <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
        integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY="
        crossorigin=""/>

        <!-- Javascript libarary from the CDN to handle maps -->
        <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"
        integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo="
        crossorigin=""></script>
    </head>

    <body>
        
        <!-- Invisible part of the page to store data elements for popups -->
        <div class="not-visible">
            <div id="bid">EK3A</div>
	        <div id="bid2">EK4A</div>
        </div> 
        <div class="container">
            <div id="map">
                <h1 class="modern-header">Leaflet-kartta Rasekon kampukselta</h1>

                <!-- It is very important to define the height for the map and give an id for it -->
                <div class="map-frame" id="mapid"></div>

                <script>
                    // Initialize the map and set its view to specified coordinates and zoom level
                    let rasekomap = L.map('mapid').setView([60.4786, 22.1636], 16);

                    // Add a tile layer to the map (OpenStreetMap tiles)
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: 'Map data © <a href="https://openstreetmap.org">OpenStreetMap</a> contributors',
                        maxZoom: 19,
                    }).addTo(rasekomap);

                    // Add markers at the specified coordinates
                    let marker = L.marker([60.4786, 22.1636]).addTo(rasekomap);
		    let marker2 = L.marker([60.4787, 22.1619]).addTo(rasekomap);

                    // Popups for map markers
                    // If data is sent directly to popup, it will handle it as name of variable so
                    // building ID is read from invisible elements in the begining of the page using getElementById method
                    let info = document.getElementById('bid');
                    let info2 = document.getElementById('bid2');
                    marker.bindPopup(info).openPopup();
		    marker2.bindPopup(info2).openPopup();
                </script>
            </div>
        </div>  
    </body>
    

```


Sivun otsaketiedoissa (head) on linkit JavaScript-koodiin ja runko-osassa (body) skripti, joka lataa kartan ja tallentaa sen muuttujaan `rasekomap`. Karttaan lisätään paikkamerkki käyttämällä muuttujaa `marker`. Lisäksi karttaan lisätään tekijänoikeustiedot. Kun merkkiä klikataan, se näyttää rakennuksen tiedot, jotka löytyvät sivulta div-elementistä, jonka id on `bid`. Elementti on piilotettu sijoittamalla se toisen div-elementin sisälle, jolle on määritelty luokka `not-visible`. Tämän luokans CSS-tyyli piilottaa sen sisällön sivulta.

Kartan tyylittelyt perustuvat valmiiseen CSS-tiedostoon. Kartan yhteydessä esiintyvät tekstit on haluttu käyttämään samoja värjejä kuin kartassa. Tiedosto näyttää seuraavalta:

```css
:root {
  --color-map-light-green: #CBFACC;
  --color-map-dark-green: #ADD19E;
  --color-map-light-olive: #C8D7AB;
  --color-map-dark-olive: #B0BE93;
  --color-map-light-yellow: #FFFFE5;
  --color-map-light-grey: #EEEEEE;
  --color-map-dark-grey: #D9D0C9;
  --color-map-headings: #759269;
  --color-map-heading-bright: #6D955D;


}
/* Set size to follow parent's size */
* {
    box-sizing: border-box;
}

/* Common settings for Containers*/
.container {
    width: 80%;
    height: fit-content;
    margin: auto;
    overflow: auto;
    padding: 20px;
    background: var(--color-map-light-gray);
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
    /* Adjust width for smaller screens */
    @media (max-width: 800px) {
        width: 100%;
    }
}

/* Scale imge according to its parent element */
.scaled-image {
  width: inherit;
}
/* A style for headings above maps */
.modern-header {
    font-size: 3rem;
    text-align: center;
    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
    color: var(--color-map-heading-bright);

}

.big-list {
  font-family:'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
  font-size: x-large;
}

.olive-heading {
  color: var(--color-map-headings);
  font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
  font-size: xx-large;
  text-decoration: underline;
}
/* Setting to render map correctly */
.map-frame {
  height: 80vh; /* It's essential to define map height */
  z-index: 0; /* Prevent maps to be drawn on top of menubar */
}
/* A style for hiding elements containing data for popups */
.not-visible {
    display: none;
}

.menu-bar {
    flex-grow: 1;
    background-color: var(--color-map-heading-bright);
    color: whitesmoke;
    font-size:34px;
    padding-left: 20px
}
.menu-bar-item {
    cursor: pointer !important;
}
/* The Overlay (background) */
.overlay {
  /* Height & width depends on how you want to reveal the overlay (see JS below) */   
  height: 100%;
  width: 0;
  position: fixed; /* Stay in place */
  z-index: 1; /* Sit on top */
  left: 0;
  top: 0;
  background-color: var(--color-map-headings); 
  overflow-x: hidden; /* Disable horizontal scroll */
  transition: 0.5s; /* 0.5 second transition effect to slide in or slide down the overlay (height or width, depending on reveal) */
}

/* Position the content inside the overlay */
.overlay-content {
  position: relative;
  top: 25%; /* 25% from the top */
  width: 100%; /* 100% width */
  text-align: center; /* Centered text/links */
  margin-top: 30px; /* 30px top margin to avoid conflict with the close button on smaller screens */
}

/* The navigation links inside the overlay */
.overlay a {
  padding: 8px;
  text-decoration: none;
  font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
  font-size: 36px;
  color: whitesmoke;
  display: block; /* Display block instead of inline */
  transition: 0.3s; /* Transition effects on hover (color) */
}

/* When you mouse over the navigation links, change their color */
.overlay a:hover, .overlay a:focus {
  color: var(--color-map-light-yellow);
}

/* Position the close button (top right corner) */
.overlay .closebtn {
  position: absolute;
  top: 20px;
  right: 45px;
  font-size: 60px;
}

/* When the height of the screen is less than 450 pixels, change the font-size of the links and position the close button again, so they don't overlap */
@media screen and (max-height: 450px) {
  .overlay a {font-size: 20px}
  .overlay .closebtn {
    font-size: 40px;
    top: 15px;
    right: 35px;
  }
}
```
Jos kartta sijoitetaan `iframe`-elementin sisälle kartan kokoon liittyvät asetukset voi poistaa. CSS-tiedostossa on myös muita asetuksia, jotka liittyvät karttojen käyttämiseen itsenäisinä sivuina. Kaikki käyttämättömät CSS-määritykset voi tarvittaessa poistaa.

## Kartan sijoittaminen sivun sisälle
Jos kartta halutaan upottaa sivulle, voi hakea iframe-elementin Bootstrap Studioon ja sijoitta kartan sen sisälle. Kartan otsikon voi tällöin poistaa.

<img alt="image" src="https://github.com/user-attachments/assets/28da74a2-64ac-4d15-8a55-a5691299c9a3" />

Seuraava koodi sijoittaa kartan sivulle. Se on lisätty konttiin, jossa on otsikot ja painike kartan avaamiseksi erilliselle sivulle.
```html
<iframe src="kartta.html" width="100%" height="800" style="border:none;overflow:hidden" scrolling="no" frameborder="0" allowTransparency="true"></iframe>
```

Silloin, kun kartta upotetaan sivulle `iframe`-elementin avulla, voi tehdä kartan myös ilman erillistä css-tiedostoa. Seuraavassa esimerkisssä sama kartta, jossa muotoilut on sijoitettu suoraan html-tiedostoon:

```html
<!DOCTYPE html>
<html lang="fi">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Kartta</title>

        <!-- Leaflet map style definitions from a CDN -->
        <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
        integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY="
        crossorigin=""/>

        <!-- Javascript libarary from the CDN to handle maps -->
        <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"
        integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo="
        crossorigin=""></script>

        <style>
            * {
                box-sizing: border-box;
            }
            .map-container {
                width: 80%;
                height: fit-content;
                margin: auto;
                overflow: auto;
                padding: 20px;
                background: whitesmoke;
                box-shadow: 0 0 10px rgba(0,0,0,0.1);
                /* Adjust width for smaller screens */
                @media (max-width: 800px) {
                    width: 100%;
                }
            }

            .map-frame {
                height: 80vh;
                z-index: 0;
            }
        </style>
    </head>

    <body>
        
        <!-- Invisible part of the page to store data elements for popups -->
        <div style="visibility: hidden;">
            <div id="bid">Eeronkuja 3A</div>
	        <div id="bid2">Eeronkuja 4A</div>
        </div> 
        <div class="map-container">
            <div id="map">
                
                <!-- It is very important to define height for the map and give a id for it -->
                <div class="map-frame" id="mapid"></div>

                <script>
                    // Initialize the map and set its view to the specified coordinates and zoom level
                    let rasekomap = L.map('mapid').setView([60.4786, 22.1636], 15);

                    // Add a tile layer to the map (OpenStreetMap tiles)
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: 'Map data © <a href="https://openstreetmap.org">OpenStreetMap</a> contributors',
                        maxZoom: 19,
                    }).addTo(rasekomap);

                    // Add a marker at the specified coordinates
                    let marker = L.marker([60.4786, 22.1636]).addTo(rasekomap);
		            let marker2 = L.marker([60.4787, 22.1619]).addTo(rasekomap);

                    // Popups for map markers
                    // If data is sent directly to popup, it will handle it as name of variable so
                    // building ID is read from invisible elements in the begining of the page using getElementById method
                    let info = document.getElementById('bid');
                    let info2 = document.getElementById('bid2');
                    marker.bindPopup(info).openPopup();
		            marker2.bindPopup(info2).openPopup();
                </script>
            </div>
        </div>  
    </body>
    

```