## Overview
## Classes
### Class: Star
A single star.
#### Data
| Property | Type | Description |
| --- | --- | --- |
| id | String |
| name | String |
| color | String | ('#RRGGBB') |
| brightness | Number | (0-1) |
| size | ? |
| location | ? |
#### Visual Representation
DOM element with dimensions 1x1.
### Class: ConstellationLine
A line connecting two stars in a constellation.
#### Data
| Property | Type | Description |
| --- | --- | --- |
| stars | Set (Star) | Set of two stars |
#### Visual Representation
White line with width of 1.
### Class: Constellation
A set of constellation lines
#### Data
| Property | Type | Description |
| --- | --- | --- |
| name | String |
| constellationLines | Set (ConstellationLine) |
### Class: Sky
Representation of the sky, with the stars and constellations.
#### Data
| Property | Type | Description |
| --- | --- | --- |
| stars | Set (Star) |
| constellations | Set (Constellation) |
### Class: Viewer
Representation of a viewer.
#### Data
| Property | Type | Description |
| --- | --- | --- |
| location | ? |
| time | ? |
| altitude | ? |
| azimuth | ? |
| fov | ? |
| zoom | ? |
| constellationMode | String | "always", "never", or "onhover" |
### Class: SkyView
Displays stars and constellations. Interacts directly with mechanism for drawing stars and constellations.
Filters stars for visible stars in viewer's FOV.
Converts star and constellation coordinates to horizontal coordinates.
Alters star color / brightness based on environment (e.g. time of day, location).
#### Data
| Property | Type | Description |
| --- | --- | --- |
| sky | Sky |
| viewer | Viewer |

