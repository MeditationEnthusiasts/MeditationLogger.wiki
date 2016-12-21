# Feature: JSON Import/Export #

[[#6|https://github.com/MeditationEnthusiasts/MeditationLogger/issues/6]]

## Overview ##

Users should be able to import logs into their logbook via JSON or export logbooks to JSON as well.  They may have another application they want to import logs from, or export to JSON so they can render it on their website.

This is NOT a sync.  This is a, for lack of a better term, "take this JSON, and shove it in the logbook."

## Implementation Notes ##

[[Json.NET|http://www.newtonsoft.com/json]] will be the Json parser library.

### Importing ###

When importing JSON, only two things are needed for each session:  A Start time and an End Time.  Everything else is optional.  When importing JSON, it is assumed the sessions imported to the logbook did not come from the logbook in the first place.  This means GUID and EditTime are ignored.  Comments, technique, and location are optional in the logbook, so it makes sense to make those optional when importing JSON as well.

When importing a log, the GUID will be regenerated and EditTime will become DateTime.Now.

### Exporting ###

For exporting JSON, we will output all properties, including GUID and EditTime, even though if we were to import the same JSON, CreationTime and EditTime are ignored.

Anything that is "blank" from the logbook will be exported as an empty string.

## Example Format ##

```javascript
[
  {
    "Guid": "18f26600-fa6f-43d7-a1db-75c69791040b",
    "EditTime": "2015-11-07T22:19:19.3274879Z",
    "StartTime": "2015-11-07T22:19:10.4581189Z",
    "EndTime": "2015-11-07T22:19:12.7071070Z",
    "Technique": "",
    "Comments": "This is a comment",
    "Latitude": "",
    "Longitude": ""
  },
  {
    "Guid": "026ba428-6427-47ff-85da-20b075912ca3",
    "EditTime": "2015-11-07T22:18:50.6320250Z",
    "StartTime": "2015-11-07T22:18:40.0871169Z",
    "EndTime": "2015-11-07T22:18:47.0472698Z",
    "Technique": "",
    "Comments": "",
    "Latitude": "",
    "Longitude": ""
  },
  {
    "Guid": "0cd43d36-72bc-4b1f-9312-1932a69e1322",
    "EditTime": "2015-11-07T22:18:27.4728319Z",
    "StartTime": "2015-11-07T22:17:47.4371743Z",
    "EndTime": "2015-11-07T22:18:16.5335443Z",
    "Technique": "Music Test",
    "Comments": "Music Test",
    "Latitude": "40.0",
    "Longitude": "77.0"
  },
  {
    "Guid": "b021ca87-a704-40e8-9049-116c3839d76c",
    "EditTime": "2015-11-07T22:17:08.6084913Z",
    "StartTime": "2015-11-07T22:15:58.1987150Z",
    "EndTime": "2015-11-07T22:16:58.1937746Z",
    "Technique": "Timer Test",
    "Comments": "Timer Test",
    "Latitude": "",
    "Longitude": ""
  },
  {
    "Guid": "CF635600-341A-4B26-8A9A-BBDBAF6386CF",
    "EditTime": "2015-11-07T21:48:00.7393624Z",
    "StartTime": "2015-11-07T21:47:41.4527285Z",
    "EndTime": "2015-11-07T21:47:54.2846731Z",
    "Technique": "Guid Test",
    "Comments": "Guid Test",
    "Latitude": "42.00",
    "Longitude": "-76.00"
  }
]
```