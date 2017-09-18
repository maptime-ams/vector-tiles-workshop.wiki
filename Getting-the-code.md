# Getting the code

:arrow_forward: Download the repository [https://github.com/maptime-ams/vector-tiles-workshop](https://github.com/maptime-ams/vector-tiles-workshop)

In the folder `Workshop_Materials` there are 2 folders. One based on the Amsterdam vector tiles provided by Datalab and one with free world map vector tiles from OpenMap tiles. The URL for the Amsterdam tiles will be made available for the workshop on the 21st of June 2017 at the Waag Society. The code examples will be based on this tutorial. If you want to follow this workshop from home or see the whole world instead of only Amsterdam, you can use the free tiles from OpenMap tiles.

So open the Amsterdam folder, we will need the following files:

- index.html
- main.css
- main.js

:arrow_forward: Open the index.html file in your browser.

There is your map! You are ready to style it! But let's first explained what happened. If you have NO knowledge of HTML, CSS or JavaScript. Please read this page [Making a Web page](https://github.com/NieneB/Webmapping_for_beginners/wiki/Making-a-web-page) first.


```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset='utf-8' />
		<title>Vector-Tile Viewer</title>
		<script src='https://api.mapbo:arrow_forward: Download the repository [https://github.com/maptime-ams/vector-tiles-workshop)[https://github.com/maptime-ams/vector-tiles-workshop]x.com/mapbox-gl-js/v0.40.0/mapbox-gl.js'></script>
		<link rel="stylesheet" href="main.css">
		<link href='https://api.mapbox.com/mapbox-gl-js/v0.40.0/mapbox-gl.css' rel='stylesheet' />
	</head>
		<body>
		<div id="map"></div>
		<script src="main.js"></script>
	</body>
</html>
```

:information_source: In the HTML we create our page and add the mapbox-gl-js library to the `<head>`. In the `<body>` we create a `<div>` where our map will come and call our main.js script. 


```css
html, body {
	font-family: sans-serif;
	width: 100%;
}
#map {
	height: 750px;
	width: 100%;
}
```

:information_source: In the CSS we style our map object and make it fill our whole browser screen. 

That is it! **The most interesting stuff happens in the JavaScript file!**

:arrow_forward: Open the main.js file in your text editor.

:arrow_forward: Scroll all the way down to the bottom! That is where we will start.

```js
//Initialize Map
var map = new mapboxgl.Map({
	// container id
	container: "map",
	hash: true,
	// style location
	style: style_object,
	// starting position
	zoom: 11,
	pitch: 60,
	bearing: 62.4,
	center: [ 4.8, 52.4]
});

// Add zoom and rotation controls to the map.
map.addControl(new mapboxgl.NavigationControl(), "top-left");
```
:information_source: `new mapboxgl.Map({...});` creates a mapbox GL map! 

:information_source: `container: "map"` places the map in our `<div id="map">` object from the HTML file. 

:information_source: `hash: true` puts the #location in the URL of our map. With `/zoom/lat/long/angle`.

:information_source: `zoom`,`pitch` , `bearing` and `center` set the starting position of our map when opening it the first time. Now pointing to Amsterdam. 

:information_source: `style: style_object` is where the magic happens! Here the style location containing the source, and layers are added to the map. The style location can also be an Url to a style. 

We have the style immediately in our script. Scroll back to the top to see the variable `style_object` So :arrow_forward: scroll back to the top! 

The standard properties of a Mapbox style specification contain the tile sources, map layers and other resources. We do not use the sprite and glyphs in this workshop. 

The Mapbox Root properties of a style specification:
```js
{
	"version": 8,
	"name": "Mapbox Streets",
	"sprite": "mapbox://sprites/mapbox/streets-v8",
	"glyphs": "mapbox://fonts/mapbox/{fontstack}/{range}.pbf",
	"sources": {...},
	"layers": [...]
}
```

The 2 most important for now are the `sources` and the `layers`. The sources now contain 1 source, namely our vector tiles that are hosted by Datalab Amsterdam. It is an array of URLs, to speed up the retrieving of our tiles and rendered parallel. 

```js
"sources": {
	"wm_vector":{
		"type": "vector",
		"tiles": [
			"https://t1.data.amsterdam.nl/wm/{z}/{x}/{y}.pbf",
			"https://t2.data.amsterdam.nl/wm/{z}/{x}/{y}.pbf",
			"https://t3.data.amsterdam.nl/wm/{z}/{x}/{y}.pbf",
			"https://t4.data.amsterdam.nl/wm/{z}/{x}/{y}.pbf"]
		}
	},
```


Next we can create layers, accordingly on what layers are available in the vector data. The first layer is a background layer with the background fill color white. 

```
"layers":[ 
	{ 
		"id":  "background",
		"type": "background",
		"paint": {
			"background-color":"#FFFFFF"
			}
	},
	{ ... },
	{ ... }
]
```

We can specify these layers the way we want! So let start adjusting our own map. 

-----------------------------------------------------------------------------------

## Setting up World Map tiles

We also provide a little example for the world map tiles which are json tiles. If you want to use different tiles, for example the whole world you could use tiles from openmaptile.com or create your own tiles and use these. 

Now open the World folder in the WorkshopMaterials, there you again see the following files:

- index.html
- main.css
- main.js

:arrow_forward: Open the index.html file in the world folder in your browser.

You wont see anything yet, because you need a licence key to use the tiles. 

:arrow_forward: Open the main.js file with your text editor.

:arrow_forward: Replace the `"sources":{}` property with the following code:

```js
"sources": {
		"openmaptiles": {
			"type": "vector",
			"url": "https://free.tilehosting.com/data/v3.json?key={yourkey}"
		} 
	},
```

:arrow_forward: Go to https://openmaptiles.com/hosting/ and generate your own free key. 

:arrow_forward: Replace `yourkey` with the generated key.


There is your map! You are ready to style it! 

---------------------------------------------

Choose one of the maps for styling! 

:arrow_right: Continue to [[Styling the map]]