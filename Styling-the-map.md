# Styling the map

:arrow_forward: Open the main.js file with your text editor.

This is where the map is styled. Have a look at the script! Do you see all the layers, go ahead and change the colors! 

:arrow_forward: Refresh your browser, did you see the changes? 

Now contiue: 

:arrow_forward: Make the map like you want it!

Some tips:

The order of the layers, is the order how they are shown. First the background, then the water, then the terrain. If you change the order in the main.js also the order of drawing is changed!

The layers contain some additional data. As you can see some layers are styled according to their properties. Do you want to know what kind of properties area available in the vector tile data then we have to request those in the browser. 
We can add a click event that will show all the properties of the object you cliked on. Or check in the console. 


	This is how to do this.. 


The Mapbox style specification also has a style type called `fill-extrusion` ! This can extrude a layer on a given height, or even a height property in the data! Unfortunatly our data does not contain any height properties, but we can style them on a given height! Let's do this:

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
