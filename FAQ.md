# FAQ rer3d-map v8

## Dove trovo la documentazione sugli stili dei layers per il catalogo?
Ogni tipo di layer può seguire regole differenti per la definizione degli stili. Le chiavi di queste regole sono descritte nella documentazione di ogni tipo di layer:
https://docs.terria.io/guide/connecting-to-data/catalog-items/

### StyleTraits
* definisce regole valide per tutti gli elementi del layer
* le regole seguono [simplestyle-spec](https://github.com/mapbox/simplestyle-spec/tree/master/1.1.0)
* usa le primitive di disegno di Cesium
* supportato da GeoJSON, Gpx, WFS, Esri Feature Server

### PerPropertyGeoJsonStyleTraits
* permette di definire molteplici `StyleTraits` da applicare agli elementi a seconda che le loro proprietà matchino o meno certi valori
* può essere usato insieme a `StyleTraits`
* supportato da GeoJSON, Gpx, WFS, Esri Feature Server

### TableStyleTraits
* 


### GeoJSON
https://docs.terria.io/guide/connecting-to-data/catalog-type-details/geojson/

Supporta diverse modalità di stilizzazione:
* StyleTraits = 
* PerPropertyGeoJsonStyleTraits = 
* TableStyleTraits = 

### Gpx
https://docs.terria.io/guide/connecting-to-data/catalog-type-details/gpx/

Vedi GeoJSON.

### Csv
https://docs.terria.io/guide/connecting-to-data/catalog-type-details/csv/

### Shapefile
https://docs.terria.io/guide/connecting-to-data/catalog-type-details/shp/

Vedi GeoJSON.

### ESRI Feature Server
https://docs.terria.io/guide/connecting-to-data/catalog-type-details/esri-featureserver/

Vedi GeoJSON.

### WFS
https://docs.terria.io/guide/connecting-to-data/catalog-type-details/wfs/

Vedi GeoJSON.

### Kml/Kmz
https://docs.terria.io/guide/connecting-to-data/catalog-type-details/kml/

Lo stile non è modificabile via catalogo

## Come inserisco la apikey per le mappe OSM Thunderforest?
Al momento la v8 non permette l'uso delle apikey.

## Perchè la ricerca di un toponimo a seconda dei casi si posiziona a diversi livelli di zoom?
Se il toponimo selezionato corrisponde ad un oggetto puntuale la camera si avvicinerà maggiormente al suolo, se invece si tratta di un oggetto lineare rimarrà ad una maggiore distanza.

## Nel passaggio da v7 a v8 cosa succede ai link salvati e ai file .geo3?
## Che dimensione devono avere i loghi della Regione? E da dove vengono impostati nel portale?
## ESRI drawingInfo ?!
## Link elementi catalogo con campo id
## Il catalogo è inviato compresso? Quanto pesa?
## Come configurare attribution delle mappe base? E gli altri attribuzioni, scarico, ecc (link in basso nella mappa)??
## Perchè WMS Agenzia delle Entrate non va?
## Traduzioni interfaccia?
## Traduzioni help e guida?
## Documentazione Planetek per aprire portale in determinate occasioni?!
## Documentazione aggiornamento catalogo da v7 a v8??
## Requisiti edifici per estrusione 3D?
## Requisiti edifici blender per 3D?
## Script conversione edifici?
