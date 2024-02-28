# The authorisation model and access control

## LogHarbour is multi-tenant

LogHarbour is designed from Day 1 to run as a shared service and maintain water-tight separation between organisations or user-groups, each of whom will have full access to manage their own LogHarbour data.

The LogHarbour repository is stored in an ElasticSearch index. Each organisation or user-group gets their own index. Multiple indices may reside on a common set of servers.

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

## Master data for authorisation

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
* `setat`: mandatory, timestamp
* `master`: the master token for this realm, which is shared with the business application which intends to use this instance
* `payload`: mandatory, JSONB, carrying all sorts of information about the LogHarbour repository, the ElasticSearch index which will be used to hold the log entries for this realm, *etc*

### Application (A) records

* `id`: an automatically incremented mandatory unique integer
* `realm`: the value of the `realm.shortname` column to which this app belongs
* `shortname`: mandatory, a one-word string, all lower-case, following the syntactic rules of identifiers in modern PL
* `longname`: mandatory, a descriptive string
* `setat`: mandatory, timestamp

The name `logharbour` will not be used as the `shortname` for any app -- it is reserved for logs generated internally by LogHarbour operations.

### Client (C) records

* `realm`: mandatory, string, the realm ID
* `token`: the opaque string which represents this client
* `apps`: an array with the list of apps for which this client has access
* `caps`: an array of capabilities which this client holds
* `setat`: mandatory, timestamp, the time at which the `ClientNew()` or last `ClientUpdate()` was called

## The client library

LogHarbour comes with client libraries in Java and Go, so that business applications may build LogHarbour into their application code. The specs are given [in this page](Client-library). It is important to study that API to understand the authorisation model of LogHarbour clearly.

## Immutability of logs

LogHarbour does not export any interface to overwrite or modify any log entries. Short of breaking into the LogHarbour service or overcoming system security, no application has any means to change or delete any log entries, once written. There is no access capability or function in the API which provides such operations.