In **rer3d-map** we have added some custom properties to the original `config.json`.

* `leafletMaxZoom`: (the old `maximumLeafletZoomLevel`) the maximum zoom level for Leaflet (2D map engine), zoom level can't grow more that value (default 18).

* `cesiumGlobeColor`: the CSS color of the globe rendered by Cesium under data layers (default blue).

* `isPickInfoEnabledDefaultValue`: if true start with Info feature enabled (default false).

* `whereAmIParams`: parameters to _whereAmI_ service
    * `urlFast`: url to fast _whereAmI_ API
    * `urlSlowButAccurate`: url to accurate _whereAmI_ API
    * `fieldId`: feature ID field
    * `fieldResult`: result field
    * `fieldResultDetailed`: result detailed field.

* `searchInCatalogItemInfo`: if true search also in info of catalog layers.

* `coordsConverterUrl`: url to coordinates converter service.

* `useElevationMeanSeaLevel`: if true elevation is intended MSL, otherwise WGS84 (default false).

* `wgs84vsMeanSeaLevelRoughDiff`: if useElevationMeanSeaLevel is true, set an approximate elevation difference the models in your area. It is used when it is not possible to use a more precise (point) calculation.

* `mapViewers`: list of the enabled MapViewers: 3d, 3dsmooth, 2d, cesium2d (default ["3d", "3dsmooth", "2d"]).

* `pickSize`: side size for the drill pick in Cesium

* `polylineWidth`: polyline width for KML and GeoJson (and derived)

* `playPathCameraPitchThreshold`: maximum camera pitch (in degrees) for the play path tool (default 30°).