Welcome to the spotscore.github.io wiki!

Our homepage: https://spotscore.github.io/.

The purpose of Spotscore is to build an API which will show data about geographical objects that surround location of interest. Location of interest is various type of information that client looks for. For example, client wants to
find all pharmacy shops (Location of Interest) within radius 500 meters. The app will show the maps where radius is shown as big dot with all pharmacy located within radius. 

It simplifies the usage of OpenStreetMap data - it takes care of the data updates, already integrates a geocoding and a routing service, makes spatial calculations needed to provide this information. The project is aimed to developer who will integrate an API with their apps. 

1. GET /objects
   This request sends data about radius. It sets radius for POI. Also, this request sends data about categories that will be included

2. GET /objects/id
   This request will return data about one concrete object.

3. GET /categories
   This request sends all categories that were included by user. 

4. GET /statistics 
   Response includes information about data extent, number of datapoints and other.