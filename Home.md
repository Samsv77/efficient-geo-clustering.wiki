# Efficient server side Geo Points clustering

Plotting points on a map can be very useful in data visualization. The issue comes when too many points have to be displayed.
This page will provides a server side solution to handle millions of points in an efficient way.


### The problem

Let's take a scenario where we have to display density of data on different area on the map. Each point has a latitude, a longitude, and a value associated. The value can be a number of people at the location, or the number of hamburgers sold, etc.
The following picture explains the problem we are facing:
![](https://github.com/Samsv77/efficient-geo-clustering/blob/master/docs/image1.PNG)

Different algorithms are available to provide geo-map clustering. The first and simplest one is GeoHash.
GeoHash is a geocode system calculated from the latitude and longitude of a point. The map is represented as a grid, where each square can be subdivided into sub squares, and so on. Each character of the hash identify which square the point belongs to. A sample geocode looks like **u4praydeqvj**. The hash can be truncated at every level to reduce the precision and improve clustering. The longer is the hash, the more precision it carries.

The following picture displays our data using GeoHash clustering with level 2:
![](https://github.com/Samsv77/efficient-geo-clustering/blob/master/docs/image2.PNG)

As we can see we are losing a lot in precision, and some points seems to be out of land because the final location is identified by the center point of the region.
We can increase precision by using GeoHash level 3 as follow:
![](https://github.com/Samsv77/efficient-geo-clustering/blob/master/docs/image3.PNG)

This looks much better, but we still carry this awful grid organization of the points, and it can quickly get too cluttered as well.
Also as we can see, there is no mid-level precision.

Another clustering algorithm is the Density-Based Spatial Clustering with Noise (DBSCAN), more convenient and commonly used.
It is very efficient in terms of results, but can be expensive in CPU and processing time with millions of points.


### Fast and efficient clustering

The efficient-geo-clustering library for Java provides a geohash based clustering to reduce the number of geo points hence increase performance, followed by a DBSCAN processing to increase accuracy and efficiency.

DBSCAN algorithm requires to specify the maximum distance between a point and its nearby centroid. As we zoom out in the map, the distance has to be greater, and as we zoom in, we reduce the distance to increase accuracy and precision.

Then we can calculate an approximate Geohash length based on the distance requested. Distances are expressed in **kilometers**. The following method will simply do the trick:
```
	protected int distanceToGeoHashLevel(int distance) {
		if (distance >= 280)		// 280 kilometers
			return 3;
		else if (distance >= 80)
			return 4;
		else if (distance >= 20)
			return 5;
		else
			return -1;		// No geohash clustering to keep precision with small distances
	}
```

The values can be changed to fit any need.
Keep in mind that the distance must be much greater than the distance of adjacent cells of the geohash:

Geohash level | Distance of Adjacent Cell in Meters
--- | ---
1 | 5003530
2 | 625441
3 | 123264
4 | 19545
5 | 3803
6 | 610
7 | 118
8 | 19
9 | 3.71
10 | 0.6

After grouping the data by similar Geohash, we convert the coordinates back to latitude and longitude, and we apply the DBSCAN algorithm.

The result is as follow:

![](https://github.com/Samsv77/efficient-geo-clustering/blob/master/docs/image4.PNG)


### Usage

Specify the list of points and the maximum distance between the points and the centroids
```
int distance = 300;		// Kilometers

List<GeoPoint> points = new ArrayList<GeoPoint>();
GeoPoint point1 = new GeoPoint();
point1.setLatitude(37.265625);
point1.setLongitude(-79.453125);
point1.setValue(1.);
points.add(point1);

// ...
// Add more points

GeoClusterManager manager = new GeoClusterManager();
List<GeoPoint> centroids = manager.clusterize(points, distance, true);   // useGeoHash = true
```


### Applying to Solr

Solr geo search returns coordinates in Geohash. It is very easy to group the points with similar geohash (cut to the specified level), and then apply DBSCAN clustering algorithm.

We can create a map of each geohash and the point value
```
Map<String, MutableDouble> geoPoints = new HashMap<String, MutableDouble>();
int level = 3;			// Define Geohash level 3
for (Count item : values) {
	String hash = (level > 0)? item.getName().substring(0, geoHashLevel) : item.getName();
	MutableDouble val = geoPoints.get(hash);
	if (val == null) {
		geoPoints.put(hash, new MutableDouble(item.getCount()));
	} else {
		val.add(item.getCount());
	}
}

```

Geohash must be converted back to latitude and longitude before processing DBSCAN algorithm.
