**rer3d-map** provides some particular functions that can be used with specific data.


CSV
CSV (Comma Separated Values) file can be loaded by **rer3d-map**.
If CSV contains columns `lat` and `lon` it's loaded as a layer of points (a point for each row), otherwise it's loaded as a tabular layer without geographic entities.

Timeseries

Polling
Agli elementi del catalogo è possibile aggiungere il polling in modo che ogni tot secondi il dato si aggiorni aggiungendo:

  "polling": {
"seconds": 20,
"url": "...",
"replace": true
  }



Custom style
Nel catalogo, è possibile definire lo stile dei dati caricati da CSV con "tableStyle"


Chart
If first column of a CSV is a number or timestamp, its data can be represented as a chart, without any configuration.


