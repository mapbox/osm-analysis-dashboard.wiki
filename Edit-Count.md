Number of objects edited per quarter
------
The number of edits in a given quarter shows relative mapping activity in a region. This is not equivalent to the number of map objects or the density of the map.

Some things to look out for: 
1. Automated edits in a region will heavily skew this count.
1. Not always correlated with number of contributors (this is where it's most interesting!) 

### Calculation
This number is calculated per quarter from the `osm-qa-tiles`. It is calculated by looking at the snapshot of the map at the ned of the quarter and counting the number of objects with edit timestamps in previous 3 months.

### Known Complications
Since this is not calculated from full editing history, if an object is edited twice in any given quarter, it is only counted once.