This feature shows a visual representation of the stages required when working through a packages delivery process. There were a total of two paths, Delivered Packages Path and Missing Packages Path.
## Record Types
In order to designate each specific path, various record types needed to be created for custom package__c object. 
* [Delivered](https://github.com/jhooper9/Well-Now-You-Done-Put-Me-on-the-Spot/blob/master/Project1/force-app/main/default/objects/Package__c/recordTypes/Delivered.recordType-meta.xml)

Which showed a path for packages that were going through a delivery process.
* [Missing](https://github.com/jhooper9/Well-Now-You-Done-Put-Me-on-the-Spot/blob/master/Project1/force-app/main/default/objects/Package__c/recordTypes/Missing.recordType-meta.xml)

Which showed a path for packages that were lost and would now trigger a approval process. 
## Package__c
* [Package__c](https://github.com/jhooper9/Well-Now-You-Done-Put-Me-on-the-Spot/wiki/Package__c)