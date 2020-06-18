The LookupTicket page serves to give an interface for a user to look up a service ticket, returning relevant details and allowing for commenting.  LookupTicketStart is just a splash page that leads to LookupTicket. LookupTicketController is an extension of the standard Case controller.

***

# Files
* LookupTicket.page
* LookupTicketStart.page
* LookupTicketController.cls

# LookupTicketController.cls Functions
* find() Makes a SOQL query for a specific case that matches the given case number. It returns a pageReference to page.LookupTicket to redirect to that page through the button.
* addComment() Inserts anything stored in the commentToAdd variable at the front of the case description. It includes a timestamp and username of the commenter.