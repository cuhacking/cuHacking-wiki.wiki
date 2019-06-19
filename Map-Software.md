***Work in progress***

For our maps, there will be two main visual components: the basemap, and our custom building layers. The basemap will be used to display the general area around the building including campus, and other immediate surroundings. Our custom building layers will show the floor plans of our building (River Building?) and include labels for each room, and colour coding for various rooms to indicate what their use is, or if they are off limits. 

For the purposes of our map, we will [restrict the viewable area](https://docs.mapbox.com/mapbox-gl-js/example/restrict-bounds/) to just the Carleton campus.

# Mapbox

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
On each respective platform we just need to add some type of overlay on top of our map view. A stack of buttons that display each floor number, for example. We can then just [set up the buttons to show/hide layers](https://docs.mapbox.com/mapbox-gl-js/example/toggle-layers/) depending on which floor is selected. (As it turns out, this example shows exactly how the floor selection buttons can be implemented!)

## [WIP] Labeling Upcoming Events (and other labeling things)

As part of our GeoJson that defines our floor layout, we can include extra attributes that can be displayed as labels (such as room numbers), however this information is generally static. If we want to display dynamic label info, such as highlighting a room with an upcoming event, we can implement an API endpoint on the server (as part of the schedule/announcements API?) that simply returns a simple object describing the location of the room, its name, its floor, and the name/time of the event. This information can then be displayed as a [marker](https://docs.mapbox.com/help/tutorials/markers/). (Our marker might only contain text, not necessarily an image icon).

Mapbox handles all label drawing for us, so when we display our “featured” marker on top of our data layers we don’t have to worry about any text overlap. Mapbox will draw it in a way so that all labels are readable without overlap.

## [WIP] Other Interactive Components

Other than being able to zoom and pan around the map, it would be nice to allow the user to tap/click on rooms on the map to view a popup showing more information, such as upcoming events in that room, or any other details.

[Maps can be set up to handle on click events](https://docs.mapbox.com/mapbox-gl-js/example/polygon-popup-on-click/).

## Styling

Our basemaps will use either a [light or dark theme](https://www.mapbox.com/maps/light-dark/) (depending on the theme being used by the client, i.e. dark will be used the match a dark theme in a mobile app). These themes are clean, minimalistic, and really good looking.

Our custom layers will be featured on top and can feature more colours. What types of colours we’ll use will determine on the identity package produced by the design team at a later time.
These styles can be applied uniformly across all platforms using built-in functions (themes are expressed as Json) so there won’t be any extra work needed to style our maps.