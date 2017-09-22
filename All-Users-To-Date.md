A distinct count of all of the users ever active on the map in a given area
-----
The number of editors in a given area may provide the indicators: 

1. The size of the local OSM community.
1. The relative interest in the map (perhaps not from local editors). 
1. Anomalies for areas of much attention: Disaster Mapping will hugely increase these numbers for specific parts of the map that have experienced a disaster.


### Calculation
This measure begins with the entire editing history of the map. We must look at every version of every map object and identify which users have touched the object. We maintain a unique list of users per tile throughout time and record this number for every quarter.  

This is a cumulative sum that will always increase overtime.