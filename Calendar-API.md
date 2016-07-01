# This is a brief rundown of all the requests available


|Path   | Method |Parameters  |Description|
|:-------|:---|:------------|:----------|
|/cal/events/get | GET | none | Returns events from today and onwards |
|/cal/events/get/today| GET | none | Returns only events from today |
|/cal/events/get/range?min=&min= | GET | `min`,`max` - Date in `YYYY-MM-DD` format | Returns events between date x and date y |
|/cal/events/add| POST | `task` - Text of current event;<br> `date` - Date of the event in `YYYY-MM-DD` format;<br> `time` (optional) - Event time in `HH:MM:SS.MSS` format | Adds event to calendar |
|/cal/events/update/|POST|`id` - id of event;<br> `task` - Text of current event;<br> `date` - Date of the event in `YYYY-MM-DD` format;<br> `time` (optional) - Event time in `HH:MM:SS.MSS` format | Updates event based on `id`