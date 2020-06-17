TrackPackage is a Visualforce page that allows you to track a package by inputting a TrackingID. If the package is found, the details will be displayed. If not, an error message is displayed. 

# Components
* TrackPackage.page
* getPackage.cls

# getPackage Functions
* find() is a function to get the package information from the database from the tracking number. It must also get the Contact and Address information for that package using Inhabitant.

