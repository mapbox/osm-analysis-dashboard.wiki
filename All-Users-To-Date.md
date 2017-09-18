This is a distinct count of all of the users ever active on the map in a given area.

## Calculation
This measure begins with the entire editing history of the map. We must look at every version of every map object and identify which users have touched the object. We maintain a unique list of users per tile throughout time and record this number for every quarter.  This is a cumulative sum that will always increase overtime.