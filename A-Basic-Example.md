In my experience, it's easier to learn something by using it in a simple example, so let's find some data and create a simple use case:

[Open Data Nashville](https://data.nashville.gov) publishes a *ton* of open data about the Nashville area. Let's say we're interested in the location of tornado sirens in the local area. That data is actually available in `JSON` format [here](https://data.nashville.gov/resource/di5y-5nii.json). Let's grab that data with `Wee.data.request();`:

```javascript
Wee.data.request({
	url: 'https://data.nashville.gov/resource/di5y-5nii.json',
	method: 'get',
	json: true,
	success: function(response) {
		console.log(response);
	}
});
```

The response will include information on the siren location, like the address, ZIP code, and the Lat/Long coordinates of the siren. We'll loop through the data and add a Marker to each siren location on the map:

```javascript
$(response).each(function(el, i) {
	var latCoordinate = el.location.coordinates[1],
		longCoordinate = el.location.coordinates[0];

	Wee.Cartographer.addMarker({
		lat: latCoordinate,
		long: longCoordinate,
		id: i,
		popup: {
			content: el.address
		}
	});
});
```

But that just gives us the location of these markers; it'd be more useful to see the effective range of the sirens, as well. Adding a circle indicating the effective range of the sirens would help visualization.

According to the documentation on the types of sirens used in Nashville, the effective range of them is 675 meters, so let's use Cartographer to create a range around each marker of 675 meters:

```javascript
Wee.data.request({
    url: 'https://data.nashville.gov/resource/di5y-5nii.json',
    method: 'get',
    json: true,
    success: function(response) {
        $(response).each(function(el, i) {
            var latCoordinate = el.location.coordinates[1],
                longCoordinate = el.location.coordinates[0];

            Wee.Cartographer.addMarker({
                lat: latCoordinate,
                long: longCoordinate,
                id: i,
                popup: {
                    content: el.address
                }
            });

            Wee.Cartographer.addCircle({
                centerPoint: [latCoordinate, longCoordinate],
                radius: 675
            });
        });
    }
});
```

Here's what you get:

![Result](http://i.imgur.com/r0OqyQm.jpg)

## Conclusions

While this was a somewhat simple example, hopefully you can see the potential in using Cartographer. If you're building something and need a certain feature that Cartographer doesn't provide, let me know and let's talk about it.