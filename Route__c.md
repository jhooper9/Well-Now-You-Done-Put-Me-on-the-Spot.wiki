Route__c is a custom object used to store information on routes used by drivers. Packages and drivers are assigned to routes. This describes what packages are delivered by who.

# Fields
* CreatedById (Lookup(User))
* Driver__c (Lookup(User))
* LastModifiedByIdLookup (User)
* OwnerId (Lookup(User,Group)
* Name (Text(80))