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
<details>
<summary>
06/16/2025 - Introduction / Auth Endpoints
</summary>

- Introductions  
    - https://github.com/USACE/cwms-data-api/discussions/1116  
    - https://discourse.hecdev.net/t/cwms-data-api-end-user-documentation/4168  
- Purpose  
    - USACE collab on our future access to the database -> JDBC is going away  
- Versions of CDA  
    - Check your version if you have issues: install here: https://github.com/USACE/cwms-data-api/wiki/Installing-into-Tomcat#for-the-usace-t7-systems-follow-these-steps  
    - Neilson: The data entry date change was merged in, should be available from water.dev.cwbi.us/cwms-data  
			- it's not availalbe in cwbi-test or -prod yet or a release.  
    - Check URL you are using, national may not match your T7 version, if you want the latest run the above script  
    - You can see what version of YOUR CDA instance on your T7 is by going to the swagger page, should be a gray radial box with the version in it. If you do not have this, update to the latest using the link above!  
		
- Documentation Website.
    - https://cwms-data-api.readthedocs.io/latest/
    - How to contribute?  
			- In this meeting - we talk and make issues on Github  
			- You think of something, make an issue here: https://github.com/usace/cwms-data-api/issues  
			- Submit a pull request, if you would like to directly add to the docs - we can have a meeting to discuss how to do this.   
				- It would go through a Peer Review process (PR) and reviewed by all of the dev/team under GitHub.  
					- Possible to make a reviewer group that ONLY gets documentation PR and not code PR  
					- "Code owners concept"  
				- Also could do a group session one or more times and actually make the PR/doc changes ourselves  
    - Intent:
			- Help stakeholders not only with development, but understanding CWMS and what CDA actually provides  
			- Open hydrologic / hydrology discussions related to what CWMS has created since its inception  
				- Internally both non hydrology based and other fields of work can benefit from this - users not "in the know"  

- Plans moving forward  
    - Endpoints  
			- Drive discussion for that given day -> Walk through these and decide if they need more documentation/are otherwise "broken" (for our needs)  
    - Started walking through endpoints  
			- https://water.dev.cwbi.us/cwms-data/  
    - Went through Auth and / endpoints here:  
			Default, Auth Endpoints  

</details>

<details>
<summary>	
06/30/2025 - Location Categories/Groups
</summary>

- Questions or Concerns
  - No Concerns/comments
- Location Categories
  - Overview / Go through endpoints
  - NOTE: Categories have groups (groups endpoint later)
  - GET
    - getOne   ->  Provides the metadata (description) of a provided category id
    - getMany -> If you type an office you will not see the same results CWMSVue shows as CWMSVue is showing CWMS office-id as well (at least for the RMI connection)
  - POST
  - DELETE
- Location Groups
- Documentation
  - Update/Add any?
    - NWP: might want to list assumptions about what knowledge you are expecting the user to have as they look at this documentation. languages, etc
    - 101 Definitions for jargon throughout the pages. What is a "endpoint" - perhaps a FAQ/jargon page
      - Talk about the various HTTP ranges 200s OK, 300s Redirect, 400s bad user input, 500s is bad server
    - What IS a location category, and for all other endpoints a simple definition RIGHT at the top! CDA does not provide this, should it?  
  - Does public use these endpoints?
  - Do we have these on our public sites?

- Query /locations with only office set
  - CSV not supported/other types? Remove these from UI

</details>

<details>
<summary>
07/14/2025 - Locations
</summary>

- Examples ->  
- cwms-python  
- In the swagger docs themselves include base examples
  - NWK(?): So why not a line above the try it out that would be a completely working cut and paste that someone could try out and then change to what they wanted?
  - Possibly tied to:  
        - https://github.com/USACE/cwms-data-api/issues/930
        - https://github.com/USACE/cwms-data-api/issues/911
- What are location IDs? What are names?
  - https://github.com/HydrologicEngineeringCenter/cwms-python/issues/125
- Gold stars
- Wont let you create location without lat/lon/timezone
- Bug  
- Get a 500 if you don't specify something on /locations (no id) but it also says not required for all parameters
    cwms.cda.api.LocationController.getAll -1177377251864346337: failed to process request
            java.time.DateTimeException: Invalid ID for region-based ZoneId, invalid format: Unknown or Not Applicable
    Timezone not set for any given location that results in the query would cause this?
        - SPL (Paul/Jason) ran into this querying the locations endpoint  
- In the swagger UI it requires office, but the verbiage is the preferred  
- Locations-id patch in swagger defaults to xml request body
- Confirm all endpoints respond accordingly if nothing is provided when there are no required params
- PATCH endpoint does not respect units  
  - If you POST a location with 1 and set units to ft, it will result in a 1 when ft is request.  
            HOWEVER, if you PATCH with a 1 and set units to ft it will return 3.28~ when requesting ft
    - Location Elev Bug reported by Mitch: https://discourse.hecdev.net/t/cwms-vue-location-table-unit-issue/3444
    - Issue created for this: https://github.com/USACE/cwms-data-api/issues/1191
- Swagger UI expects a json response but a plaintext string is returned when the location is updated or created (should be JSON)
  - Happens for POST/PATCH/DELETE (check other endpoints)
- Bypass UI and attempt to query endpoint without office results in null office and not found location
    If this field is not specified, matching location level information from all offices shall be returned.
</details>

<details>
<summary>
07/28/2025 - Counties, States, Offices, Parameters
</summary>

Issues in the Field

- LRH -> CDA issue with CAVI - Script was targeting CDA-Test, but now CDA-Prod is working. CAVI required a specific version of CDA(?)

Side Convos

- Unit vs Units
- No agreement on this  

- Avoid tab and csv format - possibly going away(?)
- States:
  - These are referenced to the locations and their counties within the database
  - NOTE: we should update the swagger spec to mention this possibly?
    - Mention provinces/islands etc
  - Counties:
    - Also related to states
      - Counties/States:
      - Ideally enable dropdown use to select these for locations because you cannot make custom values(??)
      - Cached by browser by default using cache control header = 3600 seconds
    - Offices
      - Gold star, returns if the office doesn't exist
      - GET - getOne (Single endpoint works OK) - Returns single office
      - GET - getAll (Catalog of offices)  
      - Uses the extents for the has-data parameter (fast)
    - Parameters
      - Office id specified to allow or offices to make sub parameters
      - Sub Parameter vs base parameter
</details>

<details>
<summary>
08/11/2025 - Forecast + Rate + Questions [REVISIT FORECAST]
</summary>

- Opening
  - Question about whether there was a carry-over plan from last meeting.
  - John suggested an approach; agreed it might work.
  - Issue raised with not being able to open the OneNote document.
- Ratings Endpoint
  - Confirmed the ratings endpoint exists.
  - Not yet available in CWBI Test, but present in CWBI Dev (latest CDA version).
  - Should not fail completely on time series; ratings will be included.
  - Some attendees have tested it; more testing encouraged.
- Environment / Versioning
  - Local T7 CDA may need a refresh/update to use Rate (Schema Update)
  - Multiple versions can run; requires extra characters in the identifier.
  - Convention: start with OfficeID-Data, then append dash + custom suffix.
- General Updates
  - Problems with driving database updates mentioned.
  - Discussion of whether public-facing CDA is ready for partners to access.
  - Legacy scripts currently used for pulling data; desire to transition.
- Action Items / Next Steps
  - Refresh local T7 CDA environment.
  - Continue broader testing of ratings endpoint.
  - Evaluate readiness of public CDA for external partner access.
  - Track database update issues for resolution.
These notes were generated using AI + the Teams Transcript. They were reviewed by Charles Graham, SWT for errors
</details>

<details>
<summary>
08/25/2025 - Levels
</summary>


- Currently broken in Test/Dev - Issue Reported here: https://github.com/USACE/cwms-data-api/issues/1242
- National CDA Missing Data/Down - Reported to CWBI by Mike N. Track here: https://github.com/USACE/cwms-data-api/issues/1247

Notes from Meeting:
Cascade delete on level-id? Mitch thinks it could be for multiple dated versions, Charles agrees

- Versions vs Effective Date: A level effective date does NOT overlap but a version (timeseries) can! -NWP

Gold Stars
Won't let me specify multiple unit types!

```json
{"message": "Mutually exclusive fields used.",
  "incidentIdentifier": "user input error",
  "details": {
    "Use only one of": [
      "Only one of the following can be defined for location levels: constant-value, seasonal-values, seasonable-time-series-id"
    ]
  }
}
```

- Bugs
  - Trying to patch the level endpoint using the same level ID returns a 404? Possible user error?
  Caused by: Error : 20048, Position : 0, Sql = BEGIN "CWMS_20"."CWMS_LEVEL"."RENAME_LOCATION_LEVEL" (:1 , :2 , :3 ) ; END;, OriginalSql = { call "CWMS_20"."CWMS_LEVEL"."RENAME_LOCATION_LEVEL" (?, ?, ?) }, Error Msg = ORA-20048: NO_WRITE_PRIVILEGE: User doesnt have write privilege

  - Trying to delete a level in CDA Swagger returns error:
    - Caused by: Error : 20048, Position : 0, Sql = BEGIN "CWMS_20"."CWMS_LEVEL"."DELETE_LOCATION_LEVEL" (:1 , :2 ) ; END;, OriginalSql = { call "CWMS_20"."CWMS_LEVEL"."DELETE_LOCATION_LEVEL" (?, ?) }, Error Msg = ORA-20048:            NO_WRITE_PRIVILEGE: User doesnt have write privileges
    - Specified levels patch/delete returns a 204, no content, but when you create that is a 201
    - Probably normal response for a POST is 201?

</details>

<details>
<summary>
09/08/2025 - TimeSeries - D1
</summary>

- TimeSeries Endpoints
- Uri "format=" and header are interfering with each other where format= is the legacy and header: will replace
</details>

<details>
<summary>
09/22/2025 - TimeSeries - D2
</summary>

- Moving these notes to a place accessible (this wiki!) outside the Corps network (Sharepoint is blocked)
- /timeseries/filtering
- /timeseries/
- /timeseries : POST
  - Does not specify default for replace rule or override protection (Swagger UI)
- /timeseries/identifier-descriptor
  - Delete entire timeseries ID / DELETE
</details>

<details>
<summary>
10/06/2025 - Standard Text / Text Timeseries
</summary>

- Std Text
  - GET requires AUTH? Worked for some without auth, others reported cwms-data / local T7 required auth before a GET request would work. Confirmed with other person that it does work without auth. May have been an issue with which CDA instance we targeted/login state.
  - POST Works No problem!
  - GET by mask - fails, the mask would seemingly take anything <todo: ticket>
  - DELETE - Returns a 500 if I try to delete an ID that does not exist
  - NOTE: What is the purpose of the various methods of DELETE, trying one over the other appears to have the same results:
    - Specifies the delete method used : `Available values : DELETE_ALL, DELETE_KEY, DELETE_DATA`

- Text TimeSeries
  - Do these show up in the catalog endpoint? NAB for `Cowanesque.Text.Inst.0.0.Gate Change Log` does not but has data on the text-ts endpoint
  - Note, text-timeseries uses CLOB currently. But in the future will not be using CLOB table. (S3 eventually?)
  - Missing date example for `/timeseries/text/{name}/value`
  - If a value is large, over 64 KB, it returns the URL of the value endpoint above. This works, but users end up needing to learn the clob-id and TS code to query the value endpoint. PLANNED to be fixed (ticket made?)
  - TODO: needs better documentation all around on why/how you use these endpoints (future text-binary convo)
  - Delete: Uncertain what a `text-mask` is, it is required. Do we keep this?
    - This endpoint appears to delete JUST the data, using TS Identifier will delete the actual ID.

</details>

<details>
<summary>
10/20/2025 - Binary TimeSeries (v2025.09.02-testa)
</summary>

- Binary TS
  - Document (for each endpoint) that it requires a base64 encoded string (cwms-python handles this)
  - Better error handling for date "date-time", missing timezone. Adding 'Z' at the end of the time fixed issue.
  - /timeseries/binary `get`, `post`, `delete` endpoints appear to work as expected.
  - Attempted updating quality flag in `patch` endpoint. Was not successful. (Cleared cache). The 'patch' response appeared successful but the quality flag did not appear updated on subsequent retrieval.
  - Discussion as to whether `patch` should require entire payload or just the fields to update. (Currently requires entire payload)
  - Issues will be tested with latest code to verify they persist before logging issues.

</details>

<details>
<summary>
11/17/2025 - /timeseries/identifier && /timeseries/category
</summary>

- Talked about Dev -> Test -> Prod | T7 is PROD way to write data until a district is FULLY migrated to cloud (no more T7). Gain access to Dev/Test - Email Eric N. 
- Time Series Categories
  - Dev might only shows CWMS as not all offices / categories are entered

- /timeseries/category - works as expected
  - No pagination?
  - /timeseries/category/{category-id} - this returns what you have to provide it, room for improvement? Not a useful endpoint if it returns what you provide? Regex did not work (ignoring swagger description)
  - Attempting to DELETE different office ID category ID yields a 500. Would expect a 403/forbidden. 
  - Did not check logs: `"incidentIdentifier": "0b263a6b-2305-46c2-bd88-6e08dd06a008",`
```bash
curl -X 'DELETE' \
  'https://water.dev.cwbi.us/cwms-data/timeseries/category/Default?office=CWMS&_cb=1763400651300' \
  -H 'accept: */*' \
  -H 'Cache-Control: no-cache, no-store, max-age=0' \
  -H 'Pragma: no-cache'
```

- /timeseries/identifier-descriptor
  - Not specifying an office returns blank list for identifier. PROD (2025.09.02) and DEV (2025.11.17-develop)
  - Total not included in response despite being in the swagger spec(?) || DEV (2025.11.17-develop)
  - Attempting to query 10,000 on the identifier does not respond.. may eventually?
  - PATCH -> name and office-id exist, should they? They are post listed in path in the UI
  - If you have snap options in PATCH, they should exist in the schema default for POST. Docs in TimeSeries on Read the Docs?
  - no questions with DELETE



</details>

<details>
<summary>
12/01/2025 - Documentation Update
Tested with: `2025.12.01-develop`

</summary>


- Speed of these meetings, could be faster. Open to feedback if maybe weekly? 
- Read the docs page is live with TS changes: https://cwms-data-api.readthedocs.io/latest/
- Covered 500 errors for local CDA instances (T7) - Usually account locked or invalid password ON COOP box
- [GET] /timeseries/group
  - `office` parameter is for the individual timeseries `office-id` aka "assigned", the docs mention this. But we missed it at a glance
  - Documentation - An example highlighting the difference on when to filter office-id vs category-office-id
  - Docs => Talk about when to use `include-assigned` to know it might be good for initial TTL
- [GET] /timeseries/group/{group-id}
  - need to return assigned timeseries to the group, right now they are emptY
  - the swagger doc spec is camelCase should be kebab case (hyphen)
- [POST] /timeseries/group
  - If you create a group and the TSID does not exist, returns an error but still makes the group. **Should it fail to create group?** If so, document
  - Gold star, can't make TS groups with assigned TS that don't have a TS for the incorrect office
  - ISSUE: Delete - no option to cascade delete TSIDS from category, Option exists in category group endpoint to delete group. But not TSIDS, gets same error. If TS group has assigned category TSIDs, error returns as 500 but logs show: `Error Msg = ORA-20998: ERROR: Cannot delete time series group monthly/web-reports because it is not empty.`
    - Attempted to POST and PATCH empty TS array, and did not overwrite TS category TSIDS
  - Issue: Creates assigned timeseries where the group/category id are one office, but the assigned TS is another office. Errors saying loc-id does not exist, however, appears to still create the group. I did go and delete the group entirely and start fresh. 

Payload
```json
{
  "office-id": "SWT",
  "id": "web-reports",
  "time-series-category": {
    "office-id": "SWT",
    "id": "monthly",
    "description": "Reports for project timeseries for public data"
  },
  "description": "Reports on public and internal web",
  "assigned-time-series": [
    {
      "office-id": "LRL",
      "timeseries-id": "ACTI3.Flow.Inst.6Hours.0.OHRFC-0hrQPF",
      "attribute": 0
    }
  ]
}
```

- NOTES:
  - Docs for how to auth to swagger? Do those exist?

```bash
curl -X 'GET' \
  'https://water.dev.cwbi.us/cwms-data/timeseries/group/SHEF%20Data%20Acquisition?office=CWMS&category-office-id=CWMS&group-office-id=CWMS&category-id=Data%20Acquisition' \
  -H 'accept: application/json'

```

```bash
curl -X 'GET' \
  'https://water.dev.cwbi.us/cwms-data/timeseries/group?office=SWT' \
  -H 'accept: application/json'
```
</details>


<details>
<summary>
12/15/2025 - Ratings
Tested with: 2025.12.15-develop

</summary>

- /ratings/rate-values/{office}/{rating-id}
  - [Needs Info] On DEV (2025/12/15) we got a 400 testing with LRH 
  - [Needs Info] On TEST (2025.10.22-testa) we got a 500
  - Attempting Multiparam query unsure on format, need examples -> `KEYS.Opening-Spillway_Gates,Elev;Flow-Spillway_Gates.Standard.Production`
  - Get a generic "Invalid CWMS DTO Provided" error for various errors. For examle # values count does not match # of value-times
```json  
{
  "message": "Invalid CWMS DTO provided",
  "incidentIdentifier": "user input error",
  "details": {}
}
```

- /ratings/rate-ts/{office}/{rating-id}
  - Give one TSID(or more if multi param) and return back a list of rated values, slows down if you query MANY (rate limited?)
  - Need docs for trim/start(end)-inclusive/previous/next, prev/next are boolean flags. If you specify either it will grab nearest value before and after time windows respectively
- /ratings/reverse-rate-values/{office}/{rating-id}
  - Worked as expected, reverse input value/units to go the other direction using the same curve
- /ratings/reverse-rate-ts/{office}/{rating-id}
  - As expected, note to give the output param TS as the input
  
- User Notes about ratings:
  - Make notation if all input values are millis or seconds, if you enter seconds it will do the beginning of the records(?) 
    - Add to Ratings in read the docs / consider enforcing millis on all data inputs, add to CONTRIBUTING?
  - Comment about page sizes, no pagination on ratings

</details>

<details>
<summary>
12/29/2025 - Ratings  / Rating Templates
Tested with: 2025.12.29-develop 

</summary>

- Went over running multi param ratings from last time
- make sure you enter number of pages in the `page-size` field NOT page. Page is returned from a given response.
- GET 
  - by ID: Worked well
  - /ratings/template - Works, can be slow with MANY ratings. Make sure to set mask if looking for specifics. Consider page-size.
- POST /ratings/template - Got error : https://github.com/USACE/cwms-data-api/issues/1521
- POST /ratings/spec - got same error, updated 1521 to mention
- GET /ratings/metadata - 
  - Query with no params set gives error: https://github.com/USACE/cwms-data-api/issues/1522
  - What does /metadata offer that /spec does not? Intended to return spec and template in one endpoint?
  - Answer in docs what are templates, specs, metadata for both devs and endusers. Why would someone want a spec? Template?
- GET /ratings/{rating-id}/latest
  - Retrieves the latest rating by ID
</details>


<details>
<summary>
01/12/2026 - Catalog, Basin, Measurements
Tested with: ?

</summary>

- Announcements
  - Solid Logix is planning to present on usage, and then details, of the new Authorization system at the next CDA endpoints call. You should've seen the announcement from @krowvin.
- location catalog -> elevation not rendered, units vary between ft and m when unit system set to SI
- Theresa Flood -> entered some Basin data, used combination of CMA then swagger.
  - Reaches exist for SWT, difficult to understand physical (lat/long) placement of each reach. tied to location but maybe not be that physical spot.
- Quick poll on people wanting to use "basin connectivity"
 - Definitely 1
 - Looks interesting - most
- Measurements
  - Mitch pointed out there is a get measurement script to pull this data from the USGS (if they are the provider)
  - search for specific office data kept returning 404 with incident identifier if into the future.

- General questions
  - Is the read the docs generated automatically from the API: no.
  

</details>



<details>
<summary>
02/09/2026 - Streams & Blobs


</summary>

Versions: 
`2025.09.02-testa` - Mainly
`2026.02.09-develop`

- Streams, StreamLocations, StreamReaches : All require ability to update KIND
  - getAll `mask` does not say that it is a regex
  - flows-into-stream-id-mask - appears to return everything regardless of what is entered? Possibly `diverts` as well? I.e.
```bash
curl -X 'GET' \
  'https://T7/swt-data/streams?office-mask=SWT&flows-into-stream-id-mask=bob' \
  -H 'accept: application/json;version=1'
```
  - Failed to create STREAM, had to make a location. Could not set KIND. When you create a base location and attempt to set the KIND to STREAM it will revert to SITE. Patch also does not change to STREAM from SITE. Previously only able to change this in CMA.
  - Issue created about KIND here: https://github.com/USACE/cwms-data-api/issues/1573  
- Blob
  - CWBI Dev has very low size for BLOB. ~15KB Larger for T7 (4GB?)
    - Batch jobs maybe larger as well, if you have trouble size limit could be a factor



</details>


<details>
<summary>
02/23/2026 - Clobs + Pools + Projects

</summary>

- Clobs - recommended just use Blob for anything new  

- Pools - read only, based on location levels, most likely used in A2W at present time.  

- Projects - Started

Forecast
- spec not returning list unless office is set
- instance just not returning anything but empty list.


Projects

```
curl -X 'GET' \
  'https://cwms-data-test.cwbi.us/cwms-data/projects/locations?office=SWT&_cb=1771868168619' \
  -H 'accept: application/json' \
  -H 'Cache-Control: no-cache, no-store, max-age=0' \
  -H 'Pragma: no-cache'
```


returned 
```
{
  "message": "One or more provided values exceeds the maximum length for the parameter.",
  "incidentIdentifier": "4b64c3e9-ea03-4a5d-8d6b-41f57374d9c3",
  "source": "User Input",
  "details": {}
}
```

Embankments
```
curl -X 'GET' \
  'https://cwms-data-test.cwbi.us/cwms-data/projects/embankments?project-id=.%2A&_cb=1771868808084' \
  -H 'accept: application/json;version=1' \
  -H 'Cache-Control: no-cache, no-store, max-age=0' \
  -H 'Pragma: no-cache'
```

```
{
  "message": "One or more provided values exceeds the maximum length for the parameter.",
  "incidentIdentifier": "50623915-f09a-4e04-8796-0264e0a35508",
  "source": "User Input",
  "details": {}
}
```
Logs:  
```
info 
23-Feb-2026 17:46:48.460 INFO [http-nio-7000-exec-57] cwms.cda.ApiServlet.lambda$init$3 50623915-f09a-4e04-8796-0264e0a35508: One or more provided values exceeds the maximum length for the parameter.. Originates from User Input 
 
		at java.base/java.lang.reflect.Method.invoke(Method.java:566) 
 
		at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) 
 
		at jdk.internal.reflect.GeneratedMethodAccessor33.invoke(Unknown Source) 
 
		at com.sun.proxy.$Proxy17.execute(Unknown Source) 
 
		at org.apache.tomcat.jdbc.pool.interceptor.AbstractQueryReport$StatementProxy.invoke(AbstractQueryReport.java:214) 
 
		at java.base/java.lang.reflect.Method.invoke(Method.java:566) 
 
		at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) 
 
		at jdk.internal.reflect.GeneratedMethodAccessor33.invoke(Unknown Source) 
 
		at oracle.jdbc.driver.OraclePreparedStatementWrapper.execute(OraclePreparedStatementWrapper.java:1081) 
 
		at oracle.jdbc.driver.OracleCallableStatement.execute(OracleCallableStatement.java:4251) 
 
		at oracle.jdbc.driver.OraclePreparedStatement.execute(OraclePreparedStatement.java:3778) 
 
		at oracle.jdbc.driver.T4CCallableStatement.executeInternal(T4CCallableStatement.java:1358) 
 
		at oracle.jdbc.driver.OraclePreparedStatement.executeInternal(OraclePreparedStatement.java:3666) 
 
		at oracle.jdbc.driver.OracleStatement.doExecuteWithTimeout(OracleStatement.java:1205) 
 
		at oracle.jdbc.driver.T4CCallableStatement.executeForRows(T4CCallableStatement.java:965) 
 
		at oracle.jdbc.driver.T4CCallableStatement.doOall8(T4CCallableStatement.java:86) 
 
		at oracle.jdbc.driver.T4CCallableStatement.doOall8(T4CCallableStatement.java:265) 
 
		at oracle.jdbc.driver.T4C8Oall.doOALL(T4C8Oall.java:655) 
 
		at oracle.jdbc.driver.T4CTTIfun.doRPC(T4CTTIfun.java:268) 
 
		at oracle.jdbc.driver.T4CTTIfun.receive(T4CTTIfun.java:550) 
 
		at oracle.jdbc.driver.T4C8Oall.processError(T4C8Oall.java:1104) 
 
		at oracle.jdbc.driver.T4CTTIoer11.processError(T4CTTIoer11.java:461) 
 
		at oracle.jdbc.driver.T4CTTIoer11.processError(T4CTTIoer11.java:509) 
 
ORA-06512: at line 1 
 
ORA-06512: at "CWMS_20.CWMS_EMBANK", line 280 
 
ORA-06512: at "CWMS_20.CWMS_EMBANK", line 280 
 
ORA-06512: at line 1 
 
ORA-06512: at "CWMS_20.LOCATION_REF_T", line 72 
 
ORA-06512: at "CWMS_20.CWMS_LOC", line 274 
 
ORA-06512: at "CWMS_20.CWMS_LOC", line 182 
 
ORA-06512: at "CWMS_20.CWMS_LOC", line 213 
 
ORA-06512: at "CWMS_20.CWMS_UTIL", line 324 
 
ORA-06512: at "CWMS_20.CWMS_ERR", line 80 
 
ORA-06512: at "CWMS_20.CWMS_LOC", line 256 
 
	Caused by: java.sql.SQLException: ORA-20041: INVALID_FULL_ID: ".*" is an invalid id. 

```

Turbine Changes
```
curl -X 'GET' \
  'https://cwms-data-test.cwbi.us/cwms-data/projects/SWT/{name}/turbine-changes?begin=1900-01-01T00%3A00%3A00.000Z&end=2026-02-23T22%3A00%3A00.000Z&start-time-inclusive=true&end-time-inclusive=true&unit-system=EN&_cb=1771869297090' \
  -H 'accept: application/json;version=1' \
    -H 'Cache-Control: no-cache, no-store, max-age=0' \
  -H 'Pragma: no-cache'
```
responds with
```
{
  "message": "ORA-20025: LOCATION_ID_NOT_FOUND: The Location: \"{name}\" does not exist.",
  "incidentIdentifier": "42b5b26f-74a6-415a-bfef-1988db4fb477",
  "source": "Database",
  "details": {}
}
```  





</details>


<details>
<summary>
03/09/2026 - Pools + Project

</summary>

Versions: 
- 2026.03.09-develop (primarily)


- Pools - 2026.03.09-develop [Testing Pools]  
- Projects


## POOLS
- Peter: Implicit is where system auto created pool based on top of normal/bottom of, can also create your own pools. Implicit false. Assign any level to. 
- 'pool-name' in the pools getALL endpoint is the equivalent of 'pool-id'
- Not sure what the wildcards offer in the getOne endpoint of /pools/{pool-id} vs the getAll you can do more filtering
  -  Attempted to do a GET in the browser without the project-id and got a 500
- Cannot create pool with API, would need methods exposed

## PROJECTS
- /projects/ - Query getALL /projects with no fields yields a 500 ("Database Error") - `0b48b9b9-3c47-407e-bf24-664e1398ee85`
  - Ensure documentation in swagger and in RTD mentions how it determines what a "Project" is. There exists a "AT_PROJECT_TABLE"
    - Must use the /projects endpoint to set a project (kind) instead of setting KIND in the locations endpoint: TODO: Add response if a user tries to set kind in locations
    - https://github.com/USACE/cwms-data-api/issues/1573
  - `id` vs `name` on the mask, id looks at the name
- /projects/{name} - Query getOne /projects - works as expected
- /projects/locations - Works as expected, make sure you are on `2026.03.09-develop` or later
- DELETE - /projects/{name} - Consider adding a comment on swagger about why you want one method over another. Be sure to mention the LOCATION will still exist, deleting from projects downgrades the kind. **<INSERT CAUTIONARY TALE ABOUT DELETE ALL CASCADING down to locations/turbines/outlets/etc>** : The base SITE TSIDs and location would remain. 
   - DELETE_ALL does NOT cascade up, only down!


</details>

<details>
<summary>
04/06/2026 - Updating CDA +  Gate Settings/Changes + Water Contracts (discussion)

</summary>

Versions: 
- 2026.04.03-develop 

Topics:
- Updating CDA On District T7 (Use Mitch's new script, it takes release as an argument)
- Location Kind Sub tables correction -> ADR being formed. Kinds possibly set but the record not placed in (projects) table?
- Scott -> No Data in Dev, possibly not reading env file on build OR bad field in file
- Newest CDA requires Java11, ticket with IT to update your tomcat
- Outlets / Gate-changes endpoints in CDA. "Is there anything out there that explains the benefit of using these vs sublocations and timeseries? We are all setup without using these and I'd like to know what the advantage there would be in switching at this point if any."
  [Peter M]
  - Background comps for regi-headless to translate from TS based gate settings and the gate change/settings schema tables (CWMS) 
    - gate change/settings have more developed metadata, why you do the gate change, when GC is created all settings are recorded at the time of that change (flow/notes/etc)
    - With timeseries, no enforcement of setting recorded for all the gates at that particular time. You rely on data acq / app behavior to ensure all settings are captured at that time
    - Carrying Forward -> Changes/settings/turbine settings/water supply (pumpages) all changes are BoP (Beginning of Period) set gate to setting, flow continues until you make next change in future. (Current effort, make container of regi comps)
  - MVP -> If you use /projects/office/project-id/gate-changes does **not** make a TS. OpenDCS thoughts [Backfill Irregular Timeseries Comp 1280](https://github.com/opendcs/opendcs/issues/1280) [FillForward Algorithm 349](https://github.com/opendcs/opendcs/issues/349)
  - Peter -> Identical schema for turbine settings/changes and water supply (Getters/Setters)
- Water Contracts (Discussion) : [Peter M] -> Contracts are related to "Pump-Accounting". Water Contracts are pertinent data.
  - Water user can have 0 to Many contracts, must start with water

Issues:
 - water-user endpoint for swagger does not have {project-id} linked to input

</details>

<details>
<summary>
04/20/2026 - Performance +

</summary>

- Talk about performance issues and if we have a suggested path for #1685

</details>

<details>
<summary>
05/04/2026 - Blob Discussion/ S3 + Docs Updates + Field Issues

</summary>

- Blob / S3 -> Peter to discuss this as a prio and have a workshop/session where community talks about path forward
  - 
- Doc updates: Ratings in the works but LOW priority. If a need for elevation, bring that up
- next steps: Walk through and organize the endpoints PRIO of what needs docs
- Issues in the Field:
  - https://github.com/USACE/cwms-data-api/issues/1694 - Bumped to "needs followup"
- Documentation 
  - ENDPOINTS of interest
    - Peter: what is the best user experience. A conflict in behavior. CWMS Db historically has a catalog endpoint (Views as well)
  - Catalog -> How to improve (src)? https://github.com/USACE/cwms-data-api/issues/1717
    - Docs on this?  How do we use this vs `getAll` for example. Takes some time to learn for devs.
  - Locations
  - Levels
- Blobs not working in Dev. issue with WAF

</details>

<details>
<summary>
05/18/2026 - Catalog Endpoint Planning, BEST Endpoint(?), Field Issues

</summary>

- Catalog (#/issues/1717)
  - Ensure proper doc coverage
  - CONCERN: Changes to client source to ensure it matches new catalog. Do we break existing endpoints? Covering data types that do not have catalog but be sure to plan backwards compat for TS and Locations
    - /catalog/locations and /catalog/timeseries can stay as-is or could be updated as well. 
- /authoritative vs /catalog/authoritative : Part of Composite TS work?
  - BEST is in the Standard Naming convention from 2017
  - [Upward Reporting] : A2W portion of the schema defines an elevation for the project (CMA is the website, It is what A2W uses as a point of reference). Be sure to define/ack
  - POSSIBLE: Endpoint exists in CDA now that lets you get the CMA defined timeseries for a location (Work being done in CWMSVue for this now to replace CMA website)
- ENDPOINT COULD EXIST!
  - https://github.com/USACE/cwms-data-api/pull/1030
  - Feedback welcome, how should this return? Existing response can be seen in "files changed"
    - What shape should data be returned as/data structure
  - Work for CWMSVue
- Brought attention to https://github.com/USACE/cwms-data-api/issues/1731



</details>



<details>
<summary>
06/01/2026 - Ratings / AI Usage / User Lists / Field Issues

</summary>
- AI Usage - See docs [here](https://github.com/USACE/cwms-data-api/blob/develop/AI_USAGE.md)
- Ratings 
  - POST a rating to Dev worked, issues with T7 for MVS posting. Will investigate.
  - POST you must make sure to use rating-id getOne and then paste into POST. Do not use the "/ratings" (getall) - possible issue with office vs office-id key. Issue will be submitted
  - SAJ/NAB had issues with rating posting, had to remove vertical datum in order to POST (XML Format)
- If you update to latest CDA on T7, you will need to update your keys. 
- User Lists - Mentioned work being done here
- Location Kind ADR -> https://github.com/USACE/cwms-data-api/pull/1755
- Questions
  - > is there a document that explains location kinds and why you should use one over another? most of MVP's stuff is just SITE
    - HEC Confluence has documentation on kinds, initially there was a freeform "Location Type". But once tables were added and were specific to the kind ("Project/etc") we needed a more constrained list (not user defined/ enforced by DB)


</details>
<details>
<summary>
06/15/2026 - Ratings ...

</summary>
- Ongoing Issues:
  - Levels : https://github.com/USACE/cwms-data-api/issues/1663
  - TimeSeries : Pseduo Irregular issues - https://github.com/USACE/cwms-data-api/issues/1745
- [Followup] Peter: **Rating Vertical Datum Handling**: Retrieval returns rating data in the stored database datum; should CDA/database services use the incoming vertical datum information to perform conversions before storage?
  - Issue : https://github.com/USACE/cwms-data-api/issues/1758
  - **Vertical Datum Payloads** - Should we treat vertical datum as describing what you are storing? 
    - How should datum be handled on storing it? User specified? DB Decides based on(?) 
    - Theresa: Depending on location how would a DB decide that? 
    - Peter: Peter says there exists an algo that can handle the conversion from 29 to 88. If the conversion info exists (was calculated). 
    - Russ: 
      - You don't define the offsets from 29 to 88. It uses BERTCON and is automatically populated based upon LON in the database.
    - Will have a follow-up meeting to ensure agreement and documentation is in place
    - Continue conversation here: https://github.com/USACE/cwms-data-api/issues/1782
- Swagger UI 
  - PR for using groundwork water to add a login button to the existing swagger UI page : https://github.com/USACE/cwms-data-api/pull/1779
- Reach out to Mike N if you would like to attend CDA dev calls
</details>
<details>
<summary>
06/29/2026 - Dev Updates

</summary>

- Regular Meeting updates
  - taking a break? 3 Months? Starting in end of October
  - Taking a 3 month break at the end of October. 
  - Meetings will start again in February making sure that contractors will have access to chat and other features. 
- Field Concerns:
  - Test/Dev were down in CWBI, it was resolved
  - Dev have improvements to TS endpoint to allow larger page-size
  - **Pseudo Irregular vs LRTS**:
    - Peter: Pseudo-regular existed before LRTS. 
    - https://github.com/USACE/cwms-data-api/issues/1809
  - 
- Progress on Placeholder/javelin updates
  - Possibly update T7s to support newer java and allow us to update CDA with latest javalin/java version (17)
- Ability to search locations by aliases
- 404 / Not found CDA UI
  - goal to put the web UI at the root of CDA, and redirect ONLY 'cwms-data/' to the root. 
  - everything after /cwms-data (like /timeseries) would be for only the API
- Data Query Updates

</details>

<details>
<summary>
07/27/2026 - LRTS, Stream Locations

</summary>

- How to ensure your TS is setup if it is LRTS so you will not have to rename it
  - PRTS to LRTS transition 
    - is there a timeline for this implementation? are offices going to be required to switch? Pending HEC timeline/decision
    - Local means the timeseries LRTS will follow a given location's timezone. Will want to make sure you have location TZ set in CWMSVue. 
  - Should JSON tell if it's seconds or minutes? 
  - Future potential to have a district show how they use LRTS (SWF)
- Notes about PRTS / LRTS with the recent 1Mil PR
- Converting SITE to STREAM LOCATION
  - POST to /stream-location would ideally (or should) convert a base site over for you to that kind
  - /stream-location is a different table, to go back to SITE you would delete the STREAM LOCATION entry (with options to be specific on delete) 
  - Not 100% if work was added/done yet for the ability to create `location-kind` (i.e. not SITE) in the creation of a location (POST) but not the entry in the table (yet) : Term is "marker", marked as being this kind
- Bump issues #1818 and #1802

</details>