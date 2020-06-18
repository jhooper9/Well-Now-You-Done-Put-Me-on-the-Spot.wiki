* An in depth look into articles that could help customers with their questions. 
* A trigger that automatically assigns a record type to a new package instead of the user having to choose one. 
* Adding reports and dashboards to the package.xml file so that they can be properly transported to our repo. 
* A better implementation of the discussion and feed features inside of our community.  
* An external user account lookup page, that automatically displays your account information without having to search for it. 
* Increased fields to edit regarding the account page, possibly using the lightning record page. 
* Changing up the data model slightly, to rename “delivery” to “Delivery event” since that object stores an instance of a package status change. 
* Adding the ability to browse through the cases that a user is associated with rather than having to search by case number would have been nice.
* The formatting that we added to the visualforce pages got stripped in the community components, because it depended on the lightningStyleSheets attribute which apparently does not work on visualforce pages that are used as components.  Doing our own styling through css would have made things look much nicer.
* We would have done well to come together and see where the project stood in terms of all of the parts working together much earlier than we did.  Each of us primarily focused on our own section which led to us having differing ideas on what the final implementation should have looked like, which we only realized at the end of the project when it was too late to make substantial changes.
* For the historical tracking information, it would be good to include both a path that features stages along the way, but also include another history object that keeps track of more information. This extra tracking history object could store location such as a facility, time and date, and lifecycle information. Then when we are listing historical tracking information we can say “Arrival Scan Lenexa, KS 0800 6-10-2020.”
