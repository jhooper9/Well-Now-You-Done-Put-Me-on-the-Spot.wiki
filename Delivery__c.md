Delivery__c is a custom object used to keep track of the delivery history of a package. This field is update by a workflow every time a status change is made on a package.

# Fields
* CreatedById (Lookup(User))
* Delivery_Details__c (Text)
* Name (Auto Number)
* LastModifiedById (Lookup(User))
* Package__c (Master-Detail(Package))