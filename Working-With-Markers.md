Markers are at the core of web maps. They're the simplest `feature` you can
get&mdash;an `lat,long` value for a point&mdash;but they're used everyday
in maps across the web, and have immense usefulness in visualizing data and
locations.

Here's the bare minimum you need to create a marker with Cartographer:

```javascript
Wee.Cartographer.addMarker({
    lat: 35.92,
    long: -86.87
});
```

If you're looking for a little more advanced usage with markers, here's a marker with various options and a popup:

```javascript
var point = {
	lat: 35.92,
	long: -86.87,
	options: {
		title: 'Marker Title',
		opacity: 0.7,
		draggable: false,
		clickable: true
	},
	popup: {
		content: Wee.view.render('cartographer.popup'),
		options: {
			offset: [1, -34],
			autoPanPaddingTopLeft: [50, 50],
			closeButton: false
		}
	}
};

Wee.Cartographer.addMarker(point, 'uniqueMarkerName');
```

And here are the options:

| Option        | Type           | Required | Explanation  |
|:-------------:|:-------------:|:---:| -----|
| lat      | *int* | yes | The *lat* coordinate of the marker. |
| long      | *int* | yes | The *long* coordinate of the marker. |
| options      | *object* | no | Any options available [here](http://leafletjs.com/reference.html#marker-options). |
| popup      | *object* | no | Create a popup for this marker. Takes any options available [here](http://leafletjs.com/reference.html#popup-options). |

When you create a marker, Cartographer generates it, adds it to your map, and
saves it the `Wee.Cartographer.markers` object using your unique identifier.
When you remove a marker, this identifier is what Cartographer uses to find the
marker and remove it from the map.

Here's how you remove a marker:

```javascript
Wee.Cartographer.removeMarker('uniqueMarkerName');
```