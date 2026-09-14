# CDA BiWeekly Meetings

These page serves as notes and do-outs from the CWMS-Data-API biweekly meetings

Structure:

- DO OUTS
- INFO
- Reported Bugs
- Meetings

## Do Outs

### Documentation
- List assumptions about what knowledge you are expecting the user to have as they look at this documentation. languages, etc
- 101 Definitions for jargon throughout the pages. What is a "endpoint" 
  - Perhaps a FAQ/jargon page
  - Talk about the various HTTP ranges 200s OK, 300s Redirect, 400s bad user input, 500s is bad server What IS a location category, and for all other endpoints a simple definition RIGHT at the top! CDA does not provide this, should it?


## Bug Reports

<details>
<summary>
View bug reports table
</summary>

| Original Discussion | Priority | Status            | Issue | Other Times Brought Up | Details |
|---------------------|----------|-------------------|-------|------------------------|---------|
| 07/14/2025          | ~        | In Progress       | [1192](https://github.com/usace/cwms-data-api/issues/1192)  |                        |         |
| 07/14/2025          | ~        | In Progress       | [1191](https://github.com/USACE/cwms-data-api/issues/1191)  |                        |         |
| 07/14/2025          | ~        | Issue Not Created |       |                        | • Locations Group - Requires office but the UI does not state this<br><pre>curl -X 'GET' \  'https://cwms-data.usace.army.mil/cwms-data/location/group?category-office-id=MVP&location-office-id=MVP' \  -H 'accept: application/json'</pre>From <https://cwms-data.usace.army.mil/cwms-data/swagger-ui.html> |
| 07/14/2025          | ~        | Issue Not Created |       |                        | • Swagger spec for groups shows the description again in the category block within the group POST<br>○ Holdover from the swagger spec passing through the schema from a predefined block? |
| 07/14/2025          | ~        | Issue Not Created |       |                        | Attempting to delete a location group that contains locations still results in a 500 generic error, return something more descriptive i.e. "delete locations first?" |
| 07/28/2025          | ~        | Issue Not Created |       |                        | Offices, States, Countries, Units do not have a description of what the endpoint is or why it is(???) |
| 07/28/2025          | ~        | Issue Not Created |       |                        | Parameter endpoint when specifying office verbiage:<br>"If this field is not specified, the session user's default office will be used."<br>From <https://cwms-data.usace.army.mil/cwms-data/swagger-ui.html> |
| 07/28/2025          | ~        | Issue Not Created |       |                        | TimeZone endpoint for JSON returns a list of key/value pairs. Without additional response key/values it might be OK to just return the timezone.<br>Theresa noticed If you explicitly provide `json` in the format query parameter it will return the result but with an invalid JSON format.<br><pre>curl -X 'GET' \  'https://cwms-data.usace.army.mil/cwms-data/timezones?format=json' \  -H 'accept: application/json;version=2'</pre>From <https://cwms-data.usace.army.mil/cwms-data/swagger-ui.html> |
| 09/09/2025          |          | Issue Not Created |       |                        | Attempting recent with group/category returns empty list. User error? |
| 09/09/2025          |          | ???               |       |                        | No Data in the Profile responses for any office! |
| 09/09/2025          |          | Reported Already  | [1101](https://github.com/USACE/cwms-data-api/issues/1101)  |                        | Custom datum missing from timeseries endpoint? |
| 09/09/2025          |          | ???               |       |                        | Querying with trim disabled will not return the value that returns if you enable trim?<br><pre>curl -X 'GET' \  'T7:8243/swt-data/timeseries?name=KEYS.Elev.Inst.1Hour.0.Ccp-Rev&office=SWT&begin=2013-07-01T01%3A00%3A00Z&end=2014-07-01T01%3A00%3A00Z&trim=false' \  -H 'accept: application/json;version=2'</pre>From <https://T7:8243/swt-data/swagger-ui.html><br>Possibly related to the page-size? What effect does that have on trim false vs true |
| 09/09/2025          |          |                   | [1257](https://github.com/usace/cwms-data-api/issues/1257)  |                        | CSV on TS endpoint returning:<br>"One or more provided values exceeds the maximum length for the parameter."<br>From <https://T7:8243/swt-data/swagger-ui.html> |
| 09/22/2025          |          | Issue Not Created |       |                        | Attempting to POST invalid JSON payload with TimeSeries endpoint (or any other JSON payloads) gives a full error output. Reduce error output to just column number/line number and suggest to user it's invalid JSON? |
| 09/22/2025          |          | Issue Not Created |       |                        | TimeSeries Identifier endpoint has both name and timeseries-id, possibly just timeseries-id? |
| 09/22/2025          |          | Issue Not Created |       |                        | Attempting to storemultiple gives a 500, server does recognize that it is multiple values input in error log. Creates the ID but stores no value, is this expected behavior? |
| 10/20/2025          |          | Issue Not Created |       |                        | Caused by: com.fasterxml.jackson.databind.exc.InvalidFormatException: Cannot deserialize value of type `java.time.Instant` from String "2025-10-20T00:00:00": Failed to deserialize java.time.Instant: (java.time.format.DateTimeParseException) Text '2025-10-20T00:00:00' could not be parsed at index 19 : "date-time": "2025-10-20T00:00:00",' |
| 10/20/2025          |          | Issue Not Created |       |                        | Both text-timeseries and binary-timeseries include `blob-id` but should not required it (depreciated) |
| 12/01/2025          |          | [#1184](https://github.com/USACE/cwms-data-api/issues/1184) |       |                        | Cannot delete TS Cat/Group if it has TSIDs assigned |     
</details>

## Meetings
Meetings notes have moved to confluence:
https://www.hec.usace.army.mil/confluence/x/iRYkFg
