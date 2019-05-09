The Remote Database (using a script or through an upload of a CSV or similar file) submits the following information to the Reconciler:

* The Name of the Entity (required)
* The Birth Date of the Entity (if a person, optional)
* The Death Date of the Entity (if a person, optional)
* One or more Authority IDs for the Entity (optional, but preferred)
* The name of the remote database and the name’s identifier in that database (required)
* The ID of the Entity in the remote database (required)

The Reconciler returns the following information after reconciliation has taken place: 

* The full record of the matched name from the Reconciler’s database. This includes:
  * Preferred Name String
  * GUID of the Name
  * All associated metadata for the entry
* All associated remote databases for the entry
* A description of the action performed for this entry
  * Was a new record added?
  * Was an existing record found?
  * Did we reconcile two existing records?

In all cases, the Reconciler will return a GUID and metadata. There is no condition in which the Reconciler will return an error or fail to add the name to its database. If there is a flaw in the logic of the Reconciler, the two worst case scenarios are:

* it will create a "duplicate” record 
* it will return a “wrong” name based on incorrect Web Authority Identifiers

There are known situations where the Reconciler will have duplicates. 

* The first is a logical duplicate based on name. By design, the Reconciler allows a name and an authority identifier to exist simultaneously with the exact same name and no identifier. 
* The second is a temporary situation where the same identifier is added to two different records, but in this situation the reconciler will combine the two records together since the authority identifiers are a definitiver connection between the two records.
