Kilometers of Named Roadways per square kilometer of map area
-----

The `name` attribute is the difference between "turn left in 100m" and "turn left in 100m onto _ABC road_." The presence of the `name` attribute suggests some level of completeness/validation/local knowledge.

This is part of a more prominent conversation around map-completeness and quality. [Explore the full map of highways here](http://townsendjennings.com/osm-highway-tags)

### Calculation
Using quarterly snapshot `osm-qa-tiles`, this measure counts kilometers of ways with the `highway` attribute that also have a `name` attribute.