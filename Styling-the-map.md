# Styling the map

:arrow_forward: Open the main.js file with your text editor.

This is where the map is styled. Have a look at the script! Do you see all the layers, go ahead and change some of the colours! 

:arrow_forward: Refresh your browser, did you see the changes? 

Now is the time to start making your own map. The way you want it or like it. Think of a theme or purpose of your map and start working. For inspiration have a look at Mapbox gallery: https://www.mapbox.com/gallery/. 

## Assignment: Make the map like you want it!

In this step we will give you some tips and explanation of what is all possible in styling the map. The vector tiles are given and contain a lot of useful data. The styling we use is based on the Mapbox GL styling specifications. You can find all the documentation on https://www.mapbox.com/vector-tiles/specification/

:arrow_forward: Read the fundamentals from Mapbox GL JS at https://www.mapbox.com/help/mapbox-gl-js-fundamentals/

:arrow_forward: Go to https://www.mapbox.com/vector-tiles/specification/ and have a look at the documentation about what is all possible.

Some tips from us:

## Layer order

The order of the layers, is the order how they are shown. First the background, then the water, then the terrain. If you change the order in the main.js also the order of drawing the layers is changed!

## Layer properties

```js
"layers": [
  {
    "id": "water",
    "source": "wm_vector",
    "source-layer": "water",
    "type": "fill",
    "paint": {
      "fill-color": "#00ffff"
    }
  }
]
```

:information_source: The `"id"` is a custom name you give to the layer. You can give it any name you like.

:information_source: The `"source"` is the name of the source provided in the beginning of the style object. We called it `"wm_vector"`.

:information_source: The `"source-layer"` is the name of the data layer in the vector tiles. This information is fixed. We provided all the names of the layers for you already. A bit further on we will explain how you can request the vector tile information. 

:information_source: `"type"` is the rendering type of the layer. It can be one of `fill`, `line`, `symbol`, `circle`, `fill-extrusion`, `raster` or `background`. 

:information_source: `"paint"` Default paint properties for this layer.

There are more options you can give to a layer. For example:

 - filter
 - minzoom
 - maxzoom

We will explain the filter later on.


### Requesting data in the vector tiles

The layers contain some additional data. As you can see some layers are styled according to their properties. Do you want to know what kind of properties area available in the vector tile data then we have to request those in the browser. We can only see the data of the rendered tiles in the browser.


> ###How to use the Web console. 
> 
>  :arrow_forward: In your browser when you opened your html 
>
> :arrow_forward: Click with your right mouse button, choose : `Inspect Element`
> :arrow_forward: Or Press F12
> 
> The web inspector shows you the content of your page and the current state of the DOM. DOM stands for Document Object Model and refers to the hierarchical structure of HTML. Web browsers parse the DOM in order to make sense of a page’s content.
> 
>  :arrow_forward: Do you see the same content as we just made in our text editor?
>
>  :arrow_forward: Just have a look around. Nothing can happen!

:arrow_forward: Go to the tab Web Console. 

:arrow_forward: Type the following in the command line and press enter.

```
map.queryRenderedFeatures()
```

Now you will see all the objects that are rendered in the browser. Explore them to see all the objects and their properties!

### Filters

The layers contain some additional data. As you can see some layers are styled according to their properties. We can use a filter to give different colours, strokes etc. to objects according to their attribute values. 

:information_source: A `filter` is an expression specifying conditions on source features. Only features that match the filter are displayed.

For example the terrain layer is filtered on their properties, to colour sand different from grass. 

```js
{ 
      "id": "terein0_erf",
      "type":"fill",
      "source": "wm_vector",
      "source-layer": "terrein0",
      "maxzoom": 21,
      "minzoom": 0,
      "filter":["in", "bgt_fysiekvoorkomen", "erf", "zand", "onverhard", "houtwal", "duin", "rietland", "oever", "slootkant"],
      "paint":{
        "fill-color": "#F9F9E7",
        "fill-outline-color":{
          "stops":[
            [0,"rgba(0,0,0,0)"],
            [17,"rgba(0,0,0,0)"],
            [18,"#C9C7C2"]
          ]
        }
      }
    },
``` 

A filter can look like the following: 

```
Existential Filters
["has", key] feature[key] exists
["!has", key] feature[key] does not exist

Comparison Filters
["==", key, value] equality: feature[key] = value
["!=", key, value] inequality: feature[key] ≠ value
[">", key, value] greater than: feature[key] > value
[">=", key, value] greater than or equal: feature[key] ≥ value
["<", key, value] less than: feature[key] < value
["<=", key, value] less than or equal: feature[key] ≤ value

Set Membership Filters
["in", key, v0, ..., vn] set inclusion: feature[key] ∈ {v0, ..., vn}
["!in", key, v0, ..., vn] set exclusion: feature[key] ∉ {v0, ..., vn} 
```

Read more about it here: https://www.mapbox.com/mapbox-gl-js/style-spec/#types-filter 


## 3D extrusion on buildings!

The Mapbox style specification also has a style type called `fill-extrusion` ! This can extrude a layer on a given height, or even a height property in the data! Unfortunately our data does not contain any height properties, but we can style them on a given height! Let's do this:

```json
{
	"id": "building-extrusion",
 	"type": "fill-extrusion",
 	"source": "wm_vector",
 	"source-layer" : "gebouwen0",
 	"maxzoom": 20,
 	"minzoom": 13,
 	"paint": {
 		"fill-extrusion-color": "#ff0000",
 		"fill-extrusion-height": 20,
 		"fill-extrusion-opacity": 1
 	}
},
```

`fill-extrusion-height` has its units in meters. 

## Mapbox Key and Geo locator

The coolest thing is, because we use our own tiles, we do not need to use a Mapbox key.

There are some features though, which do require a key. For example the Geo locater Control. 

If you add the following code below the code in the `main.js` file you will add a browser's geolocation API to the map. 

```js
// Add geolocator
map.addControl(new mapboxgl.GeolocateControl({
    positionOptions: {
        enableHighAccuracy: true
    }
}));
```
It also requires a key. Get one [here](https://www.mapbox.com/signup/?route-to=https://www.mapbox.com/studio/account/tokens/)

Then add the following to the `main.js` just before the code for the geo locator.

```js
mapboxgl.accessToken = myAccessToken;
```

----------------------------------------------------

When you are ready and happy with your map, it is time to put in on-line for the world to see!

:arrow_right: Go to the last step [[Hosting on Github]].