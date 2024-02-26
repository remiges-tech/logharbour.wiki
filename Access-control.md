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

## How a LogHarbour instance is bootstrapped

At the most fundamental level, LogHarbour is all about writing logs from one or more servers into a central LogHarbour repository -- everything else are wrappers. All log entries belong to one app or other. Users and apps belong to realms -- these are N-to-1 relationships.

Therefore, when the LogHarbour API is first used by a new organisation:
* this organisation must have a realm already defined,
* one user belonging to this realm already defined in the identity and access management system (IAM) which LogHarbour is using, and
* one record in the `capgrant` table for this user, giving this user the `root` capability

This is the starting point. From this point, this one user can make web service calls to create apps under her realm, and give users access to these apps. Others can then start querying the data in the LogHarbour repository.

## The list of capabilities

This is the list of capabilities LogHarbour supports:
* **`root`**: Everything which the LogHarbour API allows any user to do will be permitted for a user with this capability. This applies to a realm.
* **`report`**:  allows the user to extract information, pull out reports, get lists of records, from the system. Realm-level capability.
* **`activitylogs`**: allows the user to extract log entries from the activity log of the system. This is an **app-level capability**, *i.e.* this capability will apply only for one or more apps.
* **`datachglogs`**: allows the user to extract log entries from the data-change log of the system. This is an app-level capability.
* **`debuglogs`**: allows the user to extract debug log entries.

None of the capabilities imply any other capability, they are all orthogonal to each other. Of course, in reality, any user with the `root` capability can grant himself or herself any other capability, therefore this capability indirectly imply the potential to own all the others. The most fundamental operation performed on a LogHarbour instance is writing log entries into its repository, and this operation does not need any capability or access rights. The capabilities are only applicable for the web service calls.

There are no capabilities which allow a user to create other user accounts, delete user accounts, *etc*. This is because user management is not part of the functional scope of LogHarbour. Users will need to be managed in an identity  management system and LogHarbour will use its services.

## Web service calls and capabilities

Capabilities are the gates which web service calls enforce when a client makes a request to LogHarbour.

Every web service call to LogHarbour is authenticated. This means that the caller must have a record in the IAM integrated with LogHarbour, and must first authenticate herself using that IAM, and get a token which must be passed on to LogHarbour for every call. 

When LogHarbour receives a request, it checks whether the calling user has the capability to perform the operation requested. Some calls require realm-level capabilities, others require app-level ones, still others may have even narrower constraints. Those WSC which require app-level capabilities will always accept an app as a parameter, and will match the calling user's capabilities against that app.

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

Thus, three lookups are required. One is an inter-service WSC, and the other two are database lookups. Therefore, one or two Go packages must be developed to ferry these lookups through a caching layer. It is a good idea to cache the results of these lookups inside the functions in private in-memory caches, so that lookups may be speeded up.
