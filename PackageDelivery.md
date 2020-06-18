PackageDelivery is a page that shows all of the packages with a specific status: Shipping, Processing, Delivered, or Missing.

***

# Files
* PackageDelivery.page
* PackageControllerExtension.cls

# Methods
* getPackages() Uses a SOQL query to search for all packages that have the selected status.
* showShipping() Sets the status to search for to shipping.
* showDelivered() Sets the status to search for to delivered.
* showMissing() Sets the status to search for to missing.
* showProcessing() Sets the status to search for to processing.