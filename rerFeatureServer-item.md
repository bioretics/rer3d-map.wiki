A CatalogItem representing a layer from a custom Regione Emilia-Romagna server, built upon an ESRI ArcGIS FeatureServer.

This item borns to allow a more customizable use of billboards.

It can be used in catalog definition.

This item has all properties of a [ArcGIS FeatureServer](https://docs.terria.io/guide/connecting-to-data/catalog-type-details/esri-featureserver/) and some others described below.

Property | Type | Default | Description
-------- | ---- | ------- | -----------
cacheFeatures | bool | true | If true, features are cached.
levelMax | number | 16 | Max features zoom level.
levelMin | number | 7 | Min features zoom level.
lowPitchAngle | number | 30 | Define upper bound of lowPitch range (lower bound is veryLowPitchAngle), in degrees.
veryLowPitchAngle | number | 15 | Define uppre bound of veryLowPitchAngle range (lower bound is 0), in degrees.
distanceFilter | object | undefined | Instance of **distanceFilder** (see below), defines feature distance filter.
labels | object | all labels use `{ show: true, font: “16px Titillium Web”, fillColor: “white”, backgroundColor: “transparent” }` | Instance of **labels** (see below), defines labels policy of displayed features.
icons | object | all icons use `{"marker-size": "large", "marker-symbol": "marker", "marker-color": "blue"}` | Instance of **icons** (see below), defines features icon.

### distanceFilter
Defines the visibility policy for the features of the layer.
Property | Type | Description
-------- | ---- | -----------
hideFeaturesOnVeryLowPitch | bool | If true, with veryLowPitch hide features.
nearestPerLevel | object | Defines features filter by distance order for each zoom level.
displayDistanceMaxPerLevel | object | Defines features filter by distance for each zoom level.

### labels
Defines classes of appearance properties for features label, related to zoom level.
Property | Type | Description
-------- | ---- | -----------
classPerLevel | number or array | In case of number it rapresents index of the only class used for all labels; in case of array it rapresents index of classes used for label of each zoom level (one array element ofr each zoom level between levelMin and levelMax).
classes | array | Array of label style classes. For each class you can set show, displayDistanceMax, font, fillColor, backgroundColor.

### icons
Defines classes of appearance properties for features icon, related to a feature field.
Property | Type | Description
-------- | ---- | -----------
field | string | Name of the layer field to use to assign a class to a feature (ie "_ID_DOMINIO_").
classes | object | Dictionary of icon style classes: key are _field_ values, for each class you can set icon dimension with `"marker-size"` (`"small"`, `"medium"` or `"large"`), symbol with `"marker-symbol"` (from [Maki set](https://labs.mapbox.com/maki-icons/)) and color with `"marker-color"` (textual or hex).

