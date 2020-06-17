Incident__c is a custom object used to act as a junction between case and package. This is to resolve the many to many relationship necessary between these two objects.

# Fields
* Case__c (Master-Detail(Case))
* CreatedById (Lookup(user))
* Name (Text)
* LastModifiedById (Lookup(User))
* Package__c (Master-Detail(Package))