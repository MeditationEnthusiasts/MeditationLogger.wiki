# Feature: Map of Meditation Locations #

Issue Link: [[#7|https://github.com/MeditationEnthusiasts/MeditationLogger/issues/7]]

## Overview ##

If the user elects to share their location information with the application, the locations of where they've meditated should show up on a map.

An internet connection is required to get the map overlay.

## Implementation Details ##

The view in the Windows Form application will be a web page view.  The map will be rendered using [[leaflet.js|http://leafletjs.com/]], as that makes adding markers with text boxes easy.  The map to render on will be [[OpenStreetMap|http://www.openstreetmap.org/about]].  The HTML and JavaScript will be written programmatically on the C# side of things, and sent to the web view to be rendered.
