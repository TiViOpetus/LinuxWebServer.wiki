# Leaflet-karttakirjasto

```html
<!DOCTYPE html>
<html lang="fi">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Kartta</title>

        {{!-- Common style definitions for pages, stored locally --}}
        <link rel="stylesheet" href="mapstyles.css">

        {{!-- Leaflet map style definitions from CDN --}}
        <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
        integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY="
        crossorigin=""/>

        {{!-- Javascript libarary from CDN to handle maps --}}
        <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"
        integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo="
        crossorigin=""></script>
    </head>

    <body>
        
        {{!-- Invisible part of the page to store data elements for popups --}}
        <div class="not-visible">
            <div id="bid">EK3A</div>
        </div> 
        <div class="container">
            <div id="map">
                <h1 class="modern-header">Leaflet-kartta Rasekon kampukselta</h1>

                {{!-- It is very important to define height for the map and give a id for it --}}
                <div class="map-frame" id="mapid"></div>

                <script>
                    // Initialize the map and set its view to the specified coordinates and zoom level
                    let rasekomap = L.map('mapid').setView([60.4786, 22.1636], 16);

                    // Add a tile layer to the map (OpenStreetMap tiles)
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: 'Map data © <a href="https://openstreetmap.org">OpenStreetMap</a> contributors',
                        maxZoom: 19,
                    }).addTo(rasekomap);

                    // Add a marker at the specified coordinates
                    let marker = L.marker([60.4786, 22.1636]).addTo(rasekomap);

                    // Popup for the marker
                    // If data is sent directly to popup, it will handel it as name of variable
                    // Building ID is read from invisible elements in the begining of the page using getElementById method
                    // It can also be translated into strin using `{{buildingId}}`-form
                    let info = document.getElementById('bid')
                    marker.bindPopup(info).openPopup();
                </script>
            </div>
        </div>  
    </body>
   
```