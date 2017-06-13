# Getting the code

:arrow_forward: Download the repository [https://github.com/maptime-ams/vector-tiles-workshop](https://github.com/maptime-ams/vector-tiles-workshop)

We will need the following files:

- index.html
- main.css
- main.js

:arrow_forward: Open the index.html file in your browser.

Now you will see a map! You are ready to style it! But let's first explained what happened. If you have NO knowledge of HTML, CSS or JavaScript. Please read this page [Making a Web page](https://github.com/NieneB/Webmapping_for_beginners/wiki/Making-a-web-page) first.

:information_source: In the HTML we create our page and add the mapbox-gl-js library to the `head`. In the `body` we create a `<div>` where our map will come and call our main.js script. 

:information_source: In the CSS we style our map object and make it fill our whole browser screen. 

That is it! The most interesting things happen in the JavaScript file! 

```html
<!DOCTYPE html>
<html>
	<head>
	    <meta charset='utf-8' />
		<title>Vector-Tile Viewer</title>
		<script src='https://api.mapbo:arrow_forward: Download the repository [https://github.com/maptime-ams/vector-tiles-workshop)[https://github.com/maptime-ams/vector-tiles-workshop]x.com/mapbox-gl-js/v0.37.0/mapbox-gl.js'></script>
		<link rel="stylesheet" href="main.css">
		<link href='https://api.mapbox.com/mapbox-gl-js/v0.37.0/mapbox-gl.css' rel='stylesheet' />
	</head>
		<body>
		<div id="map"></div>
		<script src="main.js"></script>
	</body>
</html>
```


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

:arrow_forward: Open the main.js file in your text editor.

:arrow_forward: Scroll all the way down to the bottom! That is where we will start.

```js
//Initialize Map

var map = new mapboxgl.Map({
    container: "map",
    hash: true,
    style: style_object,
    zoom: 11,
    pitch: 60,
    bearing: 62.4,
    center: [ 4.8, 52.4]
});

// Add zoom and rotation controls to the map.
map.addControl(new mapboxgl.NavigationControl(), "top-left");
```

:information_source: `new mapboxgl.Map({...});` creates a mapbox gl map! 

:information_source: `container: "map"` places the map in our `<div id="map">` object from the HTML file. 

:information_source: `hash: true` puts the #location in the url of our map

:information_source: `zoom`,`pitch` , `bearing` and `center` set the starting position of our map when 	opening it the first time. Now pointing to Amsterdam. 

:information_source: `style: style_object` is where the magic happens! Here a style with a source is added to the map.

The `style_object` is made in the beginning of the script. So :arrow_forward: scroll back to the top! 

