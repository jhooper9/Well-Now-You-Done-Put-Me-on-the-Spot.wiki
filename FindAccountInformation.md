This visual force page allows a user to search accounts and returns a list of accounts that fit the search criteria and that are owned by the logged in user. It references the AccountLookupController Apex class, and calls the searchAccounts() and UpdateAccounts() methods for database operations. This page renders Specified information in two separate tables, one editable and one not.  

**Controller** AccountLookupController

This apex class serves as a visual force controller providing database search and update functionality.

**Methods**

Constructor: AccountLookupController() This method saves the id of the logged in user, and initiates the acc account list.

**searchAccounts()**

This method performs a SOSL query that returns only accounts that have the name entered in the name field on the VF page, and makes sure that they are owned by the logged in user.

**UpdateAccounts()**

This method takes any changes made to the account details on the VF pages, and commits those changes to the database via an update DML statement.