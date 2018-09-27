Participants can retrieve their history of warning submissions by sending a GET request to the /warning/history endpoint, authenticating with their Topcoder API Key.  Additional arguments allow participants to filter by event type and location.  

Please note that the results returned are encoded in ASCII, not UTF-8.  Some cities and states with Unicode characters in their names will be difficult to query on.  Country and Event Type queries will not have this limitation.

## Required Headers
x-api-key : Your API key

Content-Type : "application/json"

##Endpoint

https://87g554i96c.execute-api.us-east-1.amazonaws.com/Production/warning/history

## Required Elements
- `participant_id`
- `start_date`
- `end_date`
- `page`

## Optional Elements
- `event_type`: must be one of "Military Activity", "Civil Unrest", "Disease"
- `country`
- `state`:  For `event_type=CU` this must be one of "Amman", "Irbid", "Madaba".
- `city`: For `event_type=CU` this must be "Tahrir"

## Examples

- MA:  `URL/warning/history?participant_id=(participant ID)&start_date=(start_date)&end_date=(end_date)&event_type=Military%20Activity&country=(country)&page=0`

- CU:  `URL/warning/history?participant_id=(participant ID)&start_date=(start_date)&end_date=(end_date)&event_type=Civil%20Unrest&country=(country)&page=0`

- Disease: `URL/warning/history?participant_id=(participant ID)&start_date=(start_date)&end_date=(end_date)&event_type=Disease&country="Saudi Arabia"&page=0`

## Sample output
["Page: 0 of 0",{"City":"Al Maḩmūdīyah","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"BaserateConflict1","latest":true,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-07-31T18:23:06.253844","sequence":1,"participant_id":"the_participant","State":"Aleppo","Actor":"Syrian Arab Military"},{"City":"Al Maḩmūdīyah","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning1","latest":true,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-08-08T16:24:51.788294","sequence":1,"participant_id":"the_participant","State":"Aleppo","Actor":"Syrian Arab Military"},{"City":"Al Maḩmūdīyah","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning123","latest":false,"Event_Subtype":"Conflict","Country":"Syria","Actor":"Syrian Arab Military","Event_Date":"2016-02-18","timestamp":"2018-08-29T13:03:53.658438","sequence":1,"participant_id":"the_participant","State":"Aleppo","Event_Type":"Military Activity"},{"City":"Al Maḩmūdīyah","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning123","latest":false,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-09-17T15:00:06.314031","sequence":5,"participant_id":"the_participant","State":"Aleppo","Actor":"Syrian Arab Military"},{"City":"Al Maḩmūdīyah","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning123","latest":false,"Event_Subtype":"Conflict","Country":"Syria","Actor":"Syrian Arab Military","Event_Date":"2016-02-18","timestamp":"2018-09-11T16:06:10.972948","sequence":3,"participant_id":"the_participant","State":"Aleppo","Event_Type":"Military Activity"},{"City":"Al Maḩmūdīyah","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning123","latest":false,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-09-07T12:59:42.616209","sequence":2,"participant_id":"the_participant","State":"Aleppo","Actor":"Syrian Arab Military"},{"City":"Al Maḩmūdīyah","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning123","latest":false,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-09-14T13:01:14.698985","sequence":4,"participant_id":"the_participant","State":"Aleppo","Actor":"Syrian Arab Military"},{"City":"somewhere","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning1234","latest":true,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-09-20T12:08:20.379855","sequence":1,"participant_id":"the_participant","State":"somewhere","Actor":"Syrian Arab Military"},{"City":"Al Maḩmūdīyah","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning123","latest":false,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-09-18T12:39:41.527160","sequence":6,"participant_id":"the_participant","State":"Aleppo","Actor":"Syrian Arab Military"},{"City":"somewhere","Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning123","latest":true,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-09-20T12:07:46.142967","sequence":7,"participant_id":"the_participant","State":"Aleppo","Actor":"Syrian Arab Military"},{"Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning12345","latest":false,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-09-20T12:09:59.340630","sequence":1,"participant_id":"the_participant","Actor":"Syrian Arab Military"},{"Longitude":38.0711,"Latitude":35.9143,"Warning_ID":"testhandle_Warning12345","latest":true,"Event_Subtype":"Conflict","Country":"Syria","Event_Type":"Military Activity","Event_Date":"2016-02-18","timestamp":"2018-09-25T12:03:03.539823","sequence":2,"participant_id":"the_participant","Actor":"Syrian Arab Military"}]