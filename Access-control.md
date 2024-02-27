# The authorisation model and access control

## LogHarbour is multi-tenant

LogHarbour is designed from Day 1 to run as a shared service and maintain water-tight separation between organisations or user-groups, each of whom will have full access to manage their own LogHarbour data.

## Of realms, applications and capabilities

LogHarbour supports the idea of **user realms**. A user is a member of one and only one realm. In the real world, a realm may map onto an organisation or a user group. If LogHarbour is operated as a SaaS service, a realm may map onto a customer.

Within a realm, an authorised user with sufficient rights can perform all operations which LogHarbour supports. All data, configuration and resources used by LogHarbour are owned by a realm. No user has rights to perform any operation across more than one realm.

No user may define a new realm in LogHarbour. Realms are defined *via* channels other than the LogHarbour API. (This typically means a command-line program will be run on a server which has direct access to the LogHarbour data store, and will add and remove realms. Therefore, realm management will be done by the same team which installs new versions of LogHarbour software, takes data backups, *etc*.)

Within a realm, LogHarbour allows the creation of one or more "apps" or applications.

The right to do something on a LogHarbour system is called a "capability". LogHarbour supports a set of capabilities; each has a name. Some capabilities are realm-wide, others are per-app. If a user is assigned a capability, she can perform the corresponding operations. Querying the log repository is an app-level capability. Managing capabilities of users is a realm-level capability -- a user who has this capability can grant and revoke capabilities for any user in a realm.

Note that the most fundamental operation performed on a LogHarbour instance is writing log entries into its repository, and this operation does not need any capability or access rights.

## Human users and non-human "clients"

Two types of entities connect to LogHarbour and perform operations on it. One type are human users. The other type are software applications. A human user has a username and password, and logs in using the login screen of the user management system. Once a human user logs in, his or her JWT is used to authenticate subsequent accesses to the LogHarbour web service calls.

Human users directly use LogHarbour only for administration purposes, defining master data like apps and granting capabilities, activating or deactivating a user, *etc*. The more frequent accesses to LogHarbour are done by business applications, for writing logs and extracting log entries from the LogHarbour repository. If a business application has a thousand users, it is not necessary for all thousand user records to be mirrored in the LogHarbour user registry and assigned capabilities to operate on the log entries. In that case, LogHarbour allows a business application to create a token for a "client", which is a pseudo-user. Physically, a client token is an opaque string, which identifies an entity (*e.g.* a software application) which has the right to perform operations on a LogHarbour repository. A client has certain capabilities. If a software application shares the client token with another software application, then the second application too can access LogHarbour with the capabilities of the client. If a human user manages to steal a client token, he may be able to write software which will access LogHarbour with the same capabilities. Therefore, client tokens are not to be displayed or made accessible openly.

## How a LogHarbour instance is bootstrapped

At the most fundamental level, LogHarbour is all about writing logs from one or more servers into a central LogHarbour repository -- everything else are wrappers. All log entries belong to one app or other. Users and apps belong to realms -- these are N-to-1 relationships.

Therefore, when the LogHarbour API is first used by a new organisation:
* this organisation must have a realm already defined,
* one user belonging to this realm must be defined in the identity and access management system (IAM) which LogHarbour is using, and
* one record in the `capgrant` table for this user, giving this user the `root` capability

This is the starting point. From this point, this one user can make web service calls to create apps under her realm, and give users access to these apps. Others can then start querying the data in the LogHarbour repository.

The user with the `root` capability can also make a function call to LogHarbour using its client library, and create client tokens for additional access by software applications. A command-line utility is part of the LogHarbour product suite, which can make the function call and generate client tokens. These client tokens can then be embedded in the business applications which use LogHarbour, for writing log entries and querying old entries.

## The list of capabilities

This is the list of capabilities LogHarbour supports:
* **`root`**: Everything which the LogHarbour API allows any user to do will be permitted for a user with this capability. This applies to a realm.
* **`report`**:  allows the user to extract information, pull out reports, get lists of records, from the system.
* **`activitylogs`**: allows the user to extract log entries from the activity log of the system. App-level capability.
* **`datachglogs`**: allows the user to extract log entries from the data-change log of the system. App-level capability.
* **`debuglogs`**: allows the user to extract debug log entries.
* **`writelogs`**: allows the user to insert log entries into any of the logs

None of the capabilities imply any other capability, they are all orthogonal to each other. Of course, in reality, any user with the `root` capability can grant himself or herself any other capability, therefore this capability indirectly imply the potential to own all the others. The most fundamental operation performed on a LogHarbour instance is writing log entries into its repository, and this operation does not need any capability or access rights. The capabilities are only applicable for the web service calls.

There are no capabilities which allow a user to create other user accounts, delete user accounts, *etc*. This is because user management is not part of the functional scope of LogHarbour. Users will need to be managed in an identity  management system and LogHarbour will use its services.

The capabilities are associated with human users as well as clients. Each client token has a set of one or more capabilities associated with it, other than the `root` capability, which is only granted to human users.

## Web service calls and capabilities

Capabilities are the gates which web service calls enforce when a client makes a request to LogHarbour.

Every web service call to LogHarbour is authenticated. This means that the caller must have a record in the IAM integrated with LogHarbour, and must first authenticate herself using that IAM, and get a token which must be passed on to LogHarbour for every call. 

When LogHarbour receives a request, it checks whether the calling user has the capability to perform the operation requested. Some calls require realm-level capabilities, others require app-level ones, still others may have even narrower constraints. Those WSC which require app-level capabilities will always accept an app as a parameter, and will match the calling user's capabilities against that app.

## The client library

LogHarbour provides client libraries, in Java and Go, to allow business applications to access the repository directly, perform some administrative functions, *etc*

Some of the functions require a `master` handle, which is an opaque string. A `master` handle is tied to a realm, and is generated by a command-line utility running physically on the same server as LogHarbour.

### `clientNew()`

``` golang
func LogHarbour.clientNew(master, realm string, apps []string, caps []string) (token string, err error)
```
This function will take `master`, `realm`, `apps` and `cap` as parameters and create a new client record in LogHarbour.
* `master`: an opaque string which authenticates the caller to LogHarbour as having the right to perform all user-management operations
* `realm`: the realm for which the new client record is to be created
* `apps`: an array of zero or more apps for which this client will be allowed access. Zero means that all access will extend across all apps in the realm.
* `caps`: an array of one or more capabilities this client will possess. If these are app-specific capabilities, then they will apply for all the apps listed in `apps`

The function will connect to the live LogHarbour service, update its data store, generate the client token and return it.

The `realm` passed as parameter must match the realm tagged against the `master` token supplied.

### `clientDelete()`

``` golang
func LogHarbour.clientDelete(token string) (err error)
```
This function will take a client token and invalidate it. All subsequent attempts to make function calls with this client token will fail. There is no mechanism to revalidate or reactivate a deleted token.

### `clientUpdate()`

``` golang
func LogHarbour.clientUpdate(master, token string, apps []string, caps []string) (err error)
```
This function will update the apps and capabilities associated with an existing client token. This update will not be incremental, it will be analogous to an assignment statement, where the old associations will be completely replaced.

* `master` is the opaque string which is provided by internal tools to provide function-level access to a realm's data
* `token` is an opaque string, a client token returned by a previous `clientNew()` call
* `apps`, `caps` have the same meanings and same rules as for `clientNew()`

### `writeActivityLog()`

``` golang
func LogHarbour.writeActivityLog(token, app string, data any) (err error)
```
This function will be used by the business application code to write a log entry in the activity log. The client ID must have `writelogs` capability for the `app` for which the entry is being inserted.

### `writeDataChgLog()`

``` golang
func LogHarbour.writeDataChgLog(token, app string, data any) (err error)
```
This function will be used by the business application code to write a log entry in the data-change log.  The client ID must have `writelogs` capability for the `app` for which the entry is being inserted.

### `writeDebugLog()`

``` golang
func LogHarbour.writeDebugLog(token, app string, data any) (err error)
```
This function will be used by the business application code to write a log entry in the debug log. The client ID must have `writelogs` capability for the `app` for which the entry is being inserted.

### `appNew()`

``` golang
func LogHarbour.appNew(token, appshortname, applongname string) (err error)
```
This function will be used by a business application to add a new `app` to its realm. The client ID must have `root` capability. The shortname of the app must be unique in the realm.

### `appUpdate()`
``` golang
func LogHarbour.appUpdate(token, applongname string) (err error)
```
This function will be used by a business application to update the long name of `app`. The client ID must have `root` capability.

### `appDelete()`
``` golang
func LogHarbour.appDelete(token, app string) (err error)
```
This function will be used by a business application to delete `app` by specifying its shortname. The client ID must have `root` capability.

### `appList()`
``` golang
func LogHarbour.appList(token) (apps []string, err error)
```
This function will be used by a business application to retrieve the list apps under a realm. The client ID must have `root` capability.

### Managing capability assignments

* `capGrant()`
* `capRevoke()`
* `capList()`
* `capGet()`

### Activating and deactivating various things

* `userActivate()`
* `userDeactivate()`
* `Activate()`
* `Deactivate()`


## Identity management

LogHarbour integrates with any identity management system which can offer a set of services which fit into it. LogHarbour defines an interface which the identity management system must implement. The IAM system must support the idea of mutually exclusive sets of user identities as separate realms. A realm defined in LogHarbour must map onto a realm in the IAMS.

The following operations must be supported by the IAMS to integrate with LogHarbour:
* verify an authentication token submitted by a caller to LogHarbour
* fetch the list of users belonging to a realm
* verify that a given user belongs to a given realm
* fetch a user's account details including the realm the user belongs to

The first version of LogHarbour will be released with an integration with IDshield. A future version will offer an optional simple IAMS which will be based on a relational database and a set of basic features.

LogHarbour does not create users, delete users, or provide a login screen to allow a user to log in; it expects the IAMS to provide these functions and handle these operations.  If the IAMS stores personally identifiable information about users, LogHarbour does not require access to those attributes. The IAMS must maintain the mapping of user to realm.

## Caching the results of authorization checks

A typical WSC will go through the following checks to decide authorization for a request
1. Call the IAMS, verify that the authentication token is valid, get back from the IAMS the user ID and realm.
1. Use the user ID and realm thus received and check the `deactivated` list to check whether first, the realm and then, the user has been deactivated.
1. Then use the user ID and realm, plus the app name passed in the request (if present) to check the `capgrant` list to see if the calling user has the capability to perform the operation.

Then get into the actual performance of the operation.

Thus, three lookups are required. One is an inter-service WSC, and the other two are database lookups.

It is expected that web service calls to LogHarbour will be infrequent, therefore the authorisation checks may not need a caching layer. However, if lookups on activity logs and data-change logs are done as part of business applications, then their frequency may increase, in which case a caching layer to cache these lookups will be beneficial.

## Master "tables" for authorisation

LogHarbour will store various datasets in its ElasticSearch database, in an index separate from the index used for logs. (An "index" in ElasticSearch is the RDB equivalent of a "table".)

This index will contain records of various structures, therefore it will use a uniform outer structure with the following fields:
* `id`: the document ID or record ID for the record
* `type`: a value which will be one of `R` (for realm), `A` (for app), `C` (for capgrant) and `D` (for deactivated)
* `data`: a JSON block containing the actual data

The various record types will have their different data structures, as given below.

### Realm (R) records

* `id`: an automatically incremented mandatory unique integer
* `shortname`: mandatory, unique, a one-word string, always in lower-case, following the syntactic rules of identifiers in modern PL
* `longname`: mandatory, a descriptive string
* `setby`: mandatory, string
* `setat`: mandatory, timestamp
* `payload`: mandatory, JSONB, carrying all sorts of information about the history and geography of this realm. Crux does not use this information, other than to engage with the IMS, which is the master module for realms.

### Application (A) records

* `id`: an automatically incremented mandatory unique integer
* `realm`: the value of the `realm.shortname` column to which this app belongs
* `shortname`: mandatory, a one-word string, all lower-case, following the syntactic rules of identifiers in modern PL
* `longname`: mandatory, a descriptive string
* `setby`: mandatory, string
* `setat`: mandatory, timestamp

The name `logharbour` will not be present in any record -- it is reserved for logs generated internally by LogHarbour operations.

### Capgrant (C) records

* `id`: mandatory, internally generated auto-incrementing integer, unique key
* `realm`: mandatory, string, the realm ID
* `user`: mandatory, the user ID who owns the capability. Always lower-case.
* `app`: the app name, in case this capability is an app-level one. Will be NULL for realm-level capabilities. Will be lower-case.
* `class`: optional. If present, it will be a lower-case one-word string naming a class of objects for whose records this capability is being granted. If this field is absent, then it will mean that the capability applies to all classes of objects. Both activity logs (often) and data-change logs (always) have class of object as an attribute.
* `cap`: mandatory, string, the capability name. Always lower-case.
* `from`: timestamp, may be NULL. If present, it indicates a start time after which this record will be active.
* `to`: timestamp, may be NULL. If present, it indicates an expiry timestamp for this record.
* `setat`: mandatory, timestamp, the time at which the `capGrant()` was called
* `setby`: mandatory, user ID of the user who did the `capGrant()` call. Always lower-case.

Any revocations of cap-grants must be reported in full to the data-change log, with application ID as `logharbour`, reproducing the entire record which is being deleted, with all its fields.

### Deactivated (D) records

* `id`: mandatory, unique, auto-incremented integer
* `realm`: mandatory, string, the realm ID
* `user`: optional, string, the user ID of a deactivated user, may be NULL for realm-level deactivation
* `deactby`: mandatory, string, the user ID which called the `deactivate()` or `userDeactivate()` call
* `deactat`: mandatory, timestamp, the time at which the deactivation happened

Both `deactivate()` and `userDeactivate()` will create records in this table; `activate()` and `userActivate()` will remove them.

## The management interface

Every LogHarbour installation will have a management interface (a set of screens) which will allow a human operator to manage the master data which controls authorisation. These screens will use web service calls to manage the data store. In addition, business applications which integrate log displays and change history in their business operations will make web service calls to pull out data from the repository, and these calls will also be authorised before they can access the database.

If change-log history is integrated into the reports and screens of a business application which uses LogHarbour, and if there is a large user base of such applications, then there could be potentially hundreds of `A` records and thousands of `C` records in the master tables of LogHarbour.

## API for authorisation data management

The web service calls will form a set very similar to those used by Remiges Crux: https://github.com/remiges-tech/crux/wiki/API-For-Overall-Management and therefore only their names are listed below.

The extra parameter here is the `class` attribute of a `C` record. There is no equivalent for Crux.

### Realm management

There will be no API for realm management. Records of `R` type will be inserted into the master table programmatically by direct access to the data store without any REST API. This is identical to the approach followed by Crux.

### App management

* `appNew()`
* `appUpdate()`
* `appDelete()`
* `appList()`

### Managing capability assignments

* `capGrant()`
* `capRevoke()`
* `capList()`
* `capGet()`

### Activating and deactivating various things

* `userActivate()`
* `userDeactivate()`
* `Activate()`
* `Deactivate()`