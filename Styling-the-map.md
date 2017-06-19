# Styling the map

:arrow_forward: Open the main.js file with your text editor.

This is where the map is styled. Have a look at the script! Do you see all the layers, go ahead and change some of the colours! 

:arrow_forward: Refresh your browser, did you see the changes? 

Now is the time to start making your own map. The way you want it or like it. Have a look at Mapbox gallery for some inspiration. https://www.mapbox.com/gallery/

## Assignment: Make the map like you want it!

In this step we will give you some tips and explanation of what is all possible in styling the map. The vector tiles are given and contain a lot of useful data. The styling we use is based on the Mapbox GL styling specifications. You can find all the documentation on https://www.mapbox.com/vector-tiles/specification/

:arrow_forward: Read the fundamentals from Mapbox GL JS at https://www.mapbox.com/help/mapbox-gl-js-fundamentals/

:arrow_forward: Go to https://www.mapbox.com/vector-tiles/specification/ and have a look at the documentation about what is all possible.

Some tips from us:

## Layer order

The order of the layers, is the order how they are shown. First the background, then the water, then the terrain. If you change the order in the main.js also the order of drawing is changed!

## Layer properties

The layers contain some additional data. As you can see some layers are styled according to their properties. Do you want to know what kind of properties area available in the vector tile data then we have to request those in the browser. 

We can add a click event that will show all the properties of the object you clicked on. Or check in the console. 


	This is how to do this.. 


### Using filters and functions


## 3D extrusion on buildings!

The Mapbox style specification also has a style type called `fill-extrusion` ! This can extrude a layer on a given height, or even a height property in the data! Unfortunately our data does not contain any height properties, but we can style them on a given height! Let's do this:

```json
{
	"id": "building-extrusion",
 	"type": "fill-extrusion",
 	"source": "MAP",
 	"source-layer" : "buildings",
 	"maxzoom": 20,
 	"minzoom": 13,
 	"paint": {
 		"fill-extrusion-color": "#ff0000",
 		"fill-extrusion-height": 20px,
 		"fill-extrusion-opacity": 1
 	}
},
```


When you are ready and happy with your map, it is time to put in on-line for the world to see!

:arrow_right: Go to the last step [[Hosting on Github]].