# public/data

Datos **abiertos** versionados que el visor sirve tal cual. Se regeneran con `npm run data`
o con la GitHub Action *Actualizar datos OSM* (cada lunes). No edites estos ficheros a mano.

| Fichero | Contenido | Origen | Licencia |
|---|---|---|---|
| `limite-municipal.geojson` | Término municipal de Sant Boi | OSM (Overpass) | ODbL |
| `turismo-santboi.jsonld` | POIs en ontología SEGITTUR | OSM (Overpass) | ODbL |
| `poligonos-industriales.geojson` | Contornos de los polígonos industriales | OSM (Overpass) | ODbL |
| `usos-suelo.geojson`, `usos-suelo.json` | % y polígonos de usos del suelo del término (bosque, parques, empresas, ciudad, emblemáticos, agrícola, río, otros) | `scripts/usos-suelo.py` (OSM + ESA WorldCover 2021) | ODbL · CC BY 4.0 |
| `empresas-sabi.json` | Empresas activas de Sant Boi (export SABI) | `scripts/importar-sabi.py` | **Licencia SABI · no redistribuir** |

El catálogo completo de fuentes está en [`docs/datos.md`](../../docs/datos.md).
