This custom object is used to track Addresses including individual fields such as street and state and also an aggregated formula field that creates a full address from the components.

# Fields
* Name (Auto Number)
* City__c (Text)
* CreatedById (Lookup(User))
* LastModifiedByID (Lookup(User))
* Mailing_Address__c (Formula(Text))
* OwnerId (Lookup(User,Group))
* State__c(Picklist)
* Street__c (Text)
* Zip_Code__c (Text)