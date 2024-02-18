This is the list of web service calls which LogHarbour will support.

***FURTHER DETAILS NEEDED: APP-LEVEL AUTHZ SUPPORT, WHAT AUTHORIZATION RULES WILL APPLY, EXACT FORMAT OF DATA RETURNED, ETC. AUTHORIZATION RULES WILL NEED TO DRILL DOWN TO REALM, APP, OBJECT CLASS, AT THE LEAST. IN SOME OF THE CALLS, AN OPTIONAL USER ID FILTERING PARAMETER WILL NEED TO BE ADDED.***

# `show_activitylog()`

This call will pull out all activities performed on a specific object instance or by a specific user, for a specific number of days time window in the past starting backwards from now.

**Request**

Will take
* app ID
* either username or a combo of (objclass, objinstanceID)
* the number of days to cast the net back in time

**Response**

Will return a result set of all matching records. This will search both activity logs and data-change logs, and merge them into a single timeline.

# `show_unusualIPlog()`

This call will pull out all logs which show activities with an unusual fromIP. The selection criterion of what is "unusual" is just statistical. The system may choose to select all IP addresses which each account for less than 1% of requests as "unusual".

***THE EXACT ALGO FOR THIS UNUSUAL SELECTION WILL NEED TO BE SPECIFIED***

**Request**

Will take
* app ID
* number of days to cast net backwards

**Response**

Will return a result set of all matching records which have their sources as unusual IP addresses. This will search both activity logs and data-change logs and merge into a single timeline.

# `show_highprilog()`

This call will pull out all log entries of priority higher than a certain low watermark.

**Request**

Will take
* app ID
* low watermark priority level
* number of days to cast net backwards

**Response**

Will return all log entries whose priorities are equal to or higher than the priority in the request.

# `show_datachange()`

This call will show the data change history of an object by pulling out all log entries, either for an entire object or for one field of the object.

**Request**

Will take
* app ID
* object class and instance ID
* optional: field name
* optional: number of days to cast net backwards

**Response**

The response will show all the matching records in a timeline.

# `show_debuglog()`

***AUTHZ FOR THIS WILL PROBABLY NEED TO BE SOURCE IP BASED, NOT CAPABILITY BASED. WILL WE SUPPORT UNAUTHENTICATED ACCESS TO THIS WSC FROM AN AUTHORIZED IP ADDRESS?***

**Request**

Will take
* app ID
* module ID
* log level
* optional: one trace ID

**Response**

Will return all matching log entries