[![](https://raw.githubusercontent.com/izudon/izudon.github.io/master/assets/images/maplibre-examples/600/zoomto-linestring.jpg)](https://maplibre.org/maplibre-gl-js/docs/examples/zoomto-linestring/)

* ``map.fitBounds()`` するためのバウンディングボックスをさてどうやって算出するか。

```javascript
const bounds = coordinates.reduce((bounds, coord) => {
    return bounds.extend(coord);
}, new maplibregl.LngLatBounds(coordinates[0], coordinates[0]));
```

うまいと思った（ほかに応用も効きそう）。

----
* [[MapLibre Examples]]  
  Add a comment on every [example](https://maplibre.org/maplibre-gl-js/docs/examples/) of [MapLibre GL JS](https://maplibre.org/) by [Masakazu IZUI](https://github.com/izudon)
