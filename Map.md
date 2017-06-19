We use [Google Maps API](https://developers.google.com/maps/documentation/javascript/) for displaying the data on the map. Methods for initializing and handling the map are located in the *"script.js"* file. 

***

### Map Initialization
When the document content is loaded, the `document.addEventListener('DOMContentLoaded', function () {...})` listener is called and the `<script>` element which loads the API is appended to the document content. The callback parameter of the API source executes the `initMap()` method after the API loads, which initializes the map.

***
### Markers
After the data and map are loaded, the `addMarkers(reports)` method is called. This method processes JSON data on traffic reports gained from the `TrafficReportsBuilder.getJSONReports()` method. On each report item it calls the `addMarker(item)` method which adds a marker on the report location to the map and initializes the content of the info window using the `createInfoWindowContent(item)` method. The side-panel content is dynamically created using the `openSidePanel(item)` method when the **"Show Details"** button in the info window is clicked.

***
### Search
The `doSearch()` javascript function is called when the search form is submitted by pressing Enter od clicking on the button. The function then uses Google Places API to search for the input string. If nothing is found we can see `Nothing found.` message. I at least one result is found, the map is centered with `function centerMap(location)`