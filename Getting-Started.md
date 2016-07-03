## Installation

Download the `master` branch of this repo and rename the extracted folder to
`cartographer`. Place that in your `/source/js/modules/` folder, then do a 
`wee run` to rebuild your code and include Cartographer in your JS.

Go to [Mapbox](https://www.mapbox.com/studio/) and grab your Access Token. Then,
using the 'Classic' projects, create a new 'Mapbox Editor' project, build the
style needed for your map, and grab the project ID. From there, you're all ready
to boot up Cartographer.

## Initializing Cartographer

To initialize a map, Cartographer needs a few things: your Mapbox connection
information, the `data-ref` of your div where it'll be creating the map, and the
coordinates of where you'd like the map to render on pageload. (Your
startPoint.)

Here's how you initialize Cartographer in your JS controller:

```javascript
Wee.Cartographer.init({
	startPoint: [35.92, -86.87],
	startZoom: 13,
	ref: 'map',
	accessToken: 'myAccessToken'
	projectId: 'myProjectId'
});
```

### Options

And here's a rundown of the options:

| Option        | Type           | Explanation  |
|:-------------:|:-------------:| -----|
| startPoint      | *object* | The coordinates of the starting center point of the map. |
| startZoom      | *int* | The default zoom level of the map. |
| ref      | *string* | The `data-ref` of the `div` where you'd like the map to appear. |
| accessToken      | *string* | Your Mapbox access token. |
| projectId      | *string* | The ID of your Mapbox project. |