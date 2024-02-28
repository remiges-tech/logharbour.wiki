# The authorisation model and access control

## LogHarbour is multi-tenant

LogHarbour is designed from Day 1 to run as a shared service and maintain water-tight separation between organisations or user-groups, each of whom will have full access to manage their own LogHarbour data.

## Of realms, users, applications and capabilities

LogHarbour supports the idea of **realms**. A user is a member of one and only one realm. In the real world, a realm may map onto an organisation or a user group. If LogHarbour is operated as a SaaS service, a realm may map onto a customer.

A realm has a log repository with the three types of logs supported by LogHarbour: activity log, data-change log and debug log. There is one-to-one mapping between a log repository and a realm.

Within a realm, an authorised user with sufficient rights can perform all operations which LogHarbour supports. All data, configuration and resources used by LogHarbour are owned by a realm. No user has rights to perform any operation across more than one realm.

Realms are defined *via* channels other than the LogHarbour API. (A command-line program will be run on a server which has direct access to the LogHarbour data store, and will add and remove realms. Therefore, realm management will be done by the same system operations team which installs new versions of LogHarbour software, takes data backups, *etc*. The teams which manage the business applications which will write logs into LogHarbour cannot manage realms.)

Within a realm, LogHarbour allows the creation of one or more "apps" or applications. Each log entry belongs to some "app" or other.

The right to do something on a LogHarbour system is called a "capability". LogHarbour supports a set of capabilities; each has a name. Some capabilities are app-level, others are realm-level. If a user is assigned a capability, she can perform the corresponding operations. Querying the log repository is an app-level capability. Managing capabilities of users is a realm-level capability -- a user who has this capability can grant and revoke capabilities for any user in a realm.

LogHarbour does not have its own native UI where human users log in and perform operations. LogHarbour offers a client library, which developers may use to integrate their application with it. If a UI is felt necessary, each business application may build its own UI and integrate their server-side code with the LogHarbour client library. The library is currently in Go, and a Java version is slated for release before 4Q2024.

The equivalent of a "user" in LogHarbour is a client. There may be any number of clients within a realm; a client never extends across multiple realms. A client does not have a human-readable name or number; it is represented by an opaque bag of bytes, a token. Any code which has a valid client token may use the LogHarbour client library and write logs, query logs, *etc*. A client is a logical entity which holds capabilities. A business application (or a group of business applications) which intends to use LogHarbour will always start with one repository, one realm, and one master token. This master token will be shared with the application when the realm is created and the new repository is initialised for it. Using this master token, the application will then create a few client tokens, and associate capabilities with each token. These client tokens may then be used by various portions of the application to write log entries, query the repository, *etc*. All client tokens will be associated with the same realm as the master token.

If an intruder manages to steal a client token, he may be able to write software which will access LogHarbour with the capabilities the client carries. Therefore, client tokens are not to be displayed or disclosed openly.

## How a LogHarbour instance is bootstrapped

At the most fundamental level, LogHarbour is all about writing logs from one or more servers into a central LogHarbour repository -- everything else are wrappers. All log entries belong to one app or other. Clients and apps belong to realms -- these are N-to-1 relationships.

Therefore, when the LogHarbour API is first used by a new organisation:
* a new realm is defined for the organisation
* a new repository is initialised in the LogHarbour data store
* a master token is created for this realm, and handed over to the team which manages the business applications

This is the starting point. From this point, the business application takes over, and uses the LogHarbour client library to create clients, attach capabilities with clients, and use the client tokens to read and write into LogHarbour.

A command-line utility is part of the LogHarbour product suite, which can accept the master token and generate client tokens. These client tokens can then be embedded in the business applications which use LogHarbour, for writing log entries and querying old entries. The client library may be used directly instead too.

## The list of capabilities

This is the list of capabilities LogHarbour supports:
* **`report`**:  allows the user to extract information, pull out reports, get lists of records, from the system.
* **`activitylogs`**: allows the user to extract log entries from the activity log of the system. App-level capability.
* **`datachglogs`**: allows the user to extract log entries from the data-change log of the system. App-level capability.
* **`debuglogs`**: allows the user to extract debug log entries.
* **`writelogs`**: allows the user to insert log entries into any of the logs

The master token does not have any capabilities and can only be used to manage clients, assign capabilities to clients, *etc*. It is useless for actually writing or querying logs.

None of the capabilities imply any other capability, they are all orthogonal to each other.

## The client library

LogHarbour provides client libraries, in Java and Go, to allow business applications to perform all operations on a LogHarbour instance.

Some of the functions require a master token. A master token is tied to a realm, and is generated by mechanisms outside the client library.

### `ClientNew()`

``` golang
func LogHarbour.ClientNew(master string, apps []string, caps []string) (client string, err error)
```
This function will take `master`, `apps` and `caps` as parameters and create a new client record in LogHarbour.
* `master`: the token which authenticates the caller to LogHarbour as having the right to perform all user-management operations for a specific realm. The master token carries information to allow LogHarbour to map it to a specific realm.
* `apps`: an array of zero or more apps for which this client will be allowed access. Zero means that all access will extend across all apps in the realm.
* `caps`: an array of one or more capabilities this client will possess. If these are app-specific capabilities, then they will apply for all the apps listed in `apps`

The function will connect to the live LogHarbour service, update its data store, generate the client token and return it.

### `ClientDelete()`

``` golang
func LogHarbour.ClientDelete(client string) (err error)
```
This function will take a client token and invalidate it. All subsequent attempts to make function calls with this client token will fail. There is no mechanism to revalidate or reactivate a deleted token.

### `ClientUpdate()`

``` golang
func LogHarbour.ClientUpdate(master, client string, apps []string, caps []string) (err error)
```
This function will update the apps and capabilities associated with an existing client. This update will not be incremental, it will be analogous to an assignment statement, where the old associations will be completely replaced.

* `master` is the master token for a realm
* `client` is the client token returned by a previous `ClientNew()` call
* `apps`, `caps` have the same meanings and same rules as for `ClientNew()`

### `WriteActivityLog()`

``` golang
func LogHarbour.WriteActivityLog(client, app string, data any) (err error)
```
This function will be used by the business application code to write a log entry in the activity log. The client must have `writelogs` capability for the `app` for which the entry is being inserted.

### `WriteDataChgLog()`

``` golang
func LogHarbour.WriteDataChgLog(client, app string, data any) (err error)
```
This function will be used by the business application code to write a log entry in the data-change log.  The client must have `writelogs` capability for the `app` for which the entry is being inserted.

### `WriteDebugLog()`

``` golang
func LogHarbour.WriteDebugLog(client, app string, data any) (err error)
```
This function will be used by the business application code to write a log entry in the debug log. The client must have `writelogs` capability for the `app` for which the entry is being inserted.

### `AppNew()`

``` golang
func LogHarbour.AppNew(master, appshortname, applongname string) (err error)
```
This function will be used by a business application to add a new `app` to its realm. The shortname of the app must be unique in the realm.

### `AppUpdate()`
``` golang
func LogHarbour.AppUpdate(master, applongname string) (err error)
```
This function will be used by a business application to update the long name of `app`.

### `AppDelete()`
``` golang
func LogHarbour.AppDelete(master, app string) (err error)
```
This function will be used by a business application to delete `app` by specifying its shortname.

### `AppList()`
``` golang
func LogHarbour.AppList(client) (apps []string, err error)
```
This function will be used by a business application to retrieve the list of apps under a realm. The `client` parameter may carry the master token for a realm, or any client token which has the `report` capability.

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