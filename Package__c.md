Package__c is a custom object used to track information for each package shipped through Delivery Force. Destination__c and Return__c are lookup relationships to inhabitant objects that contain both a contact and address. 

# Fields
* Account__c (Lookup(Account))		
* Approval_Status__c (Picklist)
* CreatedById (Lookup(User))
* Destination__c (Lookup(Inhabitant))	
* Insurance__c (Checkbox)	
* LastModifiedById (Lookup(User))	
* OwnerId	(Lookup(User,Group))
* Package_value__c (Currency)	
* Return__c (Lookup(Inhabitant))	
* Route__c (Lookup(Route))
* Status__c (Picklist)		
* Name (Auto Number)