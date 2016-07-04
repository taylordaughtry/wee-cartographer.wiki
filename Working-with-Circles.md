Circles in Cartographer are created with a given `centerPoint` and `radius`. They're useful for defining distances to refine a selection of markers, and are perfect for 'acceptable' ranges for various needs.

Here's how you create a circle in Cartographer:

```javascript
Wee.Cartographer.addCircle({
    centerPoint: [35.92, -86.87],
    radius: 1609,
    id: 'acceptableCommuteRange'
});
```

This creates a circle at `(35.92, -86.87)` with a radius of 1,609 meters, or one mile. The circle can be identified with the id `acceptableCommuteRange` in other Cartographer methods.

## Options

| Option        | Type           | Required | Explanation  |
|:-------------:|:-------------:|:---:| -----|
| centerPoint | *array* | yes | An array containing the `lat` and `long` value for your centerPoint |
| radius | *int* | yes | The radius of the circle in meters |
| id | *string* | no | An identifier to select this circle in other methods |

## Checking Bounds of A Circle

One of the most useful abilities for circles (and polygons) is checking whether markers fall inside their boundaries. Cartographer makes this as simple as passing two parameters: the container's `id` and the marker's `id`, like so:

```javascript
Wee.Cartographer.contains('circleIdentifier', 'markerIdentifier');
```

`.contains();` will return `true` if the given marker is within the bounds of the given circle.