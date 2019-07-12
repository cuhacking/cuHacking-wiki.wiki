For our maps, there will be two main visual components: the basemap, and our custom building layers. The basemap will be used to display the general area around the building including campus, and other immediate surroundings. Our custom building layers will show the floor plans of the River Building and include labels for each room, and colour coding for various rooms to indicate what their use is, or if they are off limits. 

For the purposes of our map, we will [restrict the viewable area](https://docs.mapbox.com/mapbox-gl-js/example/restrict-bounds/) to just the Carleton campus.

# [Mapbox](https://www.mapbox.com/)

Mapbox produces various tools and open source libraries for creating and displaying Map data. For the web, they publish the open source [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/overview/) ([Github repo](https://github.com/mapbox/mapbox-gl-js)) library for displaying maps. They also provide similar open source SDKs for [Android](https://docs.mapbox.com/android/maps/overview/) and [iOS](https://docs.mapbox.com/ios/maps/overview/).

The basemap will be streamed to clients in a “[vector tile](https://docs.mapbox.com/vector-tiles/reference/)” format. The map layer is split into multiple tiles at all different zoom levels and stored on a server and sent to the client as vector data which is then rendered by the client. Luckily, Mapbox’s libraries and SDK’s handle this for us! For all three clients (web, Android, iOS) we just need to load the correct layers using the respective libraries.

On the web, this can be handled by [adding a vector source as a layer](https://docs.mapbox.com/mapbox-gl-js/example/vector-source/) through Mapbox GL JS.

Our custom layers will be represented as [GeoJson](https://geojson.org/) objects. GeoJson is a standard format for representing geospatial data as Json. Each floor will be its own “FeatureCollection” which will contain the polygons for all the features on that given floor. The Mapbox client libraries have built-in support for rendering GeoJson so we don’t need to do any special work there.

Simple start guides:  
- Web: https://docs.mapbox.com/mapbox-gl-js/example/simple-map/
- Android: https://docs.mapbox.com/android/maps/examples/create-a-simple-map-view/
- iOS: https://docs.mapbox.com/ios/maps/examples/simple-map-view/

#### Selecting Floors

Loading our floor layers is easy however we’d like to be able to select which floor we want to see the layout of. Unfortunately, there is no built-in way to do this Mapbox’s libraries, but it’s trivial to implement. 
On each respective platform we just need to add some type of overlay on top of our map view. A stack of buttons that display each floor number, for example. We can then just [set up the buttons to show/hide layers](https://docs.mapbox.com/mapbox-gl-js/example/toggle-layers/) depending on which floor is selected.

## Styling

Our basemaps will use either a [light or dark theme](https://www.mapbox.com/maps/light-dark/) (depending on the theme being used by the client, i.e. dark will be used the match a dark theme in a mobile app). These themes are clean, minimalistic, and really good looking.

Our custom layers will be featured on top and can feature more colours. What types of colours we’ll use will determine on the identity package produced by the design team at a later time.
These styles can be applied uniformly across all platforms using built-in functions (themes are expressed as Json) so there won’t be any extra work needed to style our maps.

## Geometry

Each feature (or room) will be represented by a [`GeometryCollection`](http://wiki.geojson.org/GeoJSON_draft_version_6#GeometryCollection) object in GeoJSON. It will contain a single polygon representing the area of the room, and multiple lines to represent the walls with gaps located where doors or other entrances/openings are. When styled, the polygons will be given no outline as that will be displayed using the lines. This is required so that the location of doors are visible on the map.

Certain other features such as water fountains, power outlets(?), and other specific-point features will be represented using the [`Point`](http://wiki.geojson.org/GeoJSON_draft_version_6#Point) type of feature.

An additional Polygon feature will be included to display as the "outline" of the building (depending on which floor is being displayed).

All of these features will be combined into a [`FeatureCollection`](http://wiki.geojson.org/GeoJSON_draft_version_6#FeatureCollection) and each floor will be represented by one feature collection. Each feature collection will be stored in its own geojson file. 

# Development Notes

### Labeling Upcoming Events (and other labeling things)

As part of our GeoJson that defines our floor layout, we can include extra attributes that can be displayed as labels (such as room numbers), however this information is generally static. If we want to display dynamic label info, such as highlighting a room with an upcoming event, we can implement an API endpoint on the server (as part of the schedule/announcements API?) that simply returns a simple object describing the location of the room, its name, its floor, and the name/time of the event. This information can then be displayed as a [marker](https://docs.mapbox.com/help/tutorials/markers/). (Our marker might only contain text, not necessarily an image icon).

Mapbox handles all label drawing for us, so when we display our “featured” marker on top of our data layers we don’t have to worry about any text overlap. Mapbox will draw it in a way so that all labels are readable without overlap.

### Other Interactive Components

Other than being able to zoom and pan around the map, it would be nice to allow the user to tap/click on rooms on the map to view a popup showing more information, such as upcoming events in that room, or any other details.

[Maps can be set up to handle on click events](https://docs.mapbox.com/mapbox-gl-js/example/polygon-popup-on-click/).

### Floor Selection

In order to allow users to select which floor they'd like to view, we will provide a overlaid selection bar on the top right-hand side of the map view. The selection bar will just be a vertical stack of "buttons" that the user can tap to toggle which floor is currently visible. 

On the technical side, each floor will be stored as a Feature Collection (as outlined in the Geometry section) in its own `.geojson` file. These feature collections will be displayed through Mapbox as a layer. When the user selects another floor to view, the active layer will be removed (or hidden, depending on which one is more performant) and then the selected floor's layer will be added/made visible. 

Currently we will only need to handle displaying 4 different floors, but our code should be able to handle any arbitrary number of floors should we ever need to add/remove floors or display other floorplans (such as the tunnel layouts) which would have different floor selection considerations. 

At this point in time (mid-July) we won't worry about the quality of our selection bar's aesthetics, or the aesthetics of the floor plans. All we need is to be able to load floor plans and switch between several of them.

Another thing to take into consideration when determining how to load the `.geojson` files into the map is that these `.geojson` files will need to be able to be updated dynamically in the future, so they should be loaded from the filesystem, rather than strictly hardcoded into the app (that way the app could download new data and replace the data stored in the filesystem). The actual downloading/replacing does not need to be implemented yet, as we don't have the API endpoints to work with, but designing the app with this in mind will make work easier down the line. 