Inhabitant__c is a custom object used as a junction to resolve the many to many relationship necessary between contacts and addresses.

# Fields
* Address__c (Master-Detail(Address))		
* Contact__c (Master-Detail(Contact))	
* CreatedById (Lookup(User))
* Name (Text)
* Inhabitant_Id__c (Formula(Text))
* LastModifiedById (Lookup(User))