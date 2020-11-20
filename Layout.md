## Layouts
Layout is an array of layout generator assignments

### Structure
* Object:
  * level: (Integer or Array)
    * Integer - 0-4
    * Array - of levels
  * type: String - Generator

Generators:
* CLASSIC - (default) the original level generator
* MST - A maze-like layout generated using a minimum spanning tree algorithm

## Num Rooms

* Array: (Integer) number of rooms to generate on each level

## Scatter

* Array: (Integer) minimum distance between rooms. Larger numbers result in longer hallways (set to a minimum of 12. Lower values are ignored.)