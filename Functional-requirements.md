SpotScore is API built for web/mobile application developers who need in their apps data about geographical objects that surround a location of interest. 

SpotScore API is simplifying the usage of OpenStreetMap data - it takes care of the data updates, already integrates a geocoding and a routing service, makes spatial calculations needed to provide this information.

1.  General functionalities
    View base map (pre-configured).
    Choose a base map type (from the pre-configured base maps). Example: Satellite, Map, Other kind of "interesting" map style
    Other standard functionalities of OpenLayers (pan, zoom, etc). Example: Like google map and others.
2. Mark a location of interest (map, GPS, search)
    Search using address as input (geocode)
    Position with GPS/other location provider
    Mark a point on the map
3. Select or search for points of interest (POI-s) categories
    Search for categories
    Select categories from search results
    Select categories from pre-configured selection (tags)
4. Refine search parameters
   Mark a region on map (polygon) for the search
   Select a radius in kilometers
   Find only nearest objects
5. Display list of found objects
   Display in the list:  object's name, category, distance from location of interest (using routing service or straight line between points)
   Display POI objects on the map
   Select an POI object from the list
   Select an POI object on the map
   Display selected POI object on the map (emphasis)
   Display selected POI object's information (overlay)
6. Routing/planning
  Draw route to the POI object on map
  Draw straight line to the POI

Needed SpotScore API capabilities:

1. GET /objects/?location={X,Y}&?address={user input}&?categories={A, B, C, ...}&?bbox={x1,y1,x2,y2}&?radius={some amount of meters}

Limitations:

1. Number of objects to be returned

2. Number of meters of radius or diameter of bbox

Returns: JSON objects array (see later definition)



2. GET /categories/?query={user input}

Returns: JSON array of categories



3. GET /object/{object_id}

Returns:  JSON object of information



4. GET /nearest/?location={X,Y}&?address={user input}&?categories={A, B, C, ...}&?bbox={x1,y1,x2,y2}&?radius={some amount of meters} -> JSON object array