# Project Design
## Overview
## Classes
### star
A single star.
#### Properties
* id: String
* name: String
* color: String (#RRGGBB)
* brightness: Number (0-1)
* size: ?
* location: ?
#### Visual Representation
DOM element with dimensions 1x1.
### constellationLine
A line connecting two stars in a constellation.
#### Properties
* stars: Set (star.id)
#### Visual Representation
White line with width of 1.
### constellation
A set of constellation lines
#### Properties
* name
* constellationLines: Set (constellationLine)
### sky
Representation of the sky, with the stars and constellations.
#### Properties
* stars: Set (star)
* constellations: Set (constellation)
### viewer
Representation of a viewer.
#### Properties
* location: ?
* time: ?
* altitude: ?
* azimuth: ?
* fov: ?
### view
Displays stars and constellations. Interacts directly with mechanism for drawing stars and constellations.
Filters stars for visible stars in viewer's FOV.
Converts star and constellation coordinates to horizontal coordinates.
Alters star color / brightness based on environment (e.g. time of day, location).

