# Design: Project
## Overview
## SkyView
Takes an HTML div, an optional Sky object, and an optional Viewer object. Displays stars and constellations in the perspective of the viewer.

Optional viewer controls and data displays that can be enabled: mouse controls (pan, tilt, and zoom), location picker, date picker, time slider, compass, altitude, azimuth, etc.
## StarCatalog
Used by SkyView to generate the default Sky object if one isn't provided. Connects to a star catalog database.