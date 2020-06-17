This is a simple Visualforce page that allows users to submit tickets. It contains fields for Subject, Description, TrackingID__c. These values are used to create a case. The Tracking ID is optional.

# Component Bundle

* CreateTicket.page
* CreateTicketControllerExt.cls

# CreateTicketControllerExt.cls Functions

* saveTicket is a function that saves a record of the case type.

# Attributes

* thisCase (Case; set to value of Case in an instance of the Case standard controller in constructor)