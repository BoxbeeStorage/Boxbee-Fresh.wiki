##Search
* As a user, I want to enter my city in the main search bar on the home page, and see a list of on demand companies that serve my area. Something must be entered for the search button to be clickable. 
* If no city matches my search, return a "sorry no on demand storage is available yet" message. 

##Listings
* As a visitor, I should be able to create a listing for a company, but I must sign up to become a user before the process is complete. 
     * While creating a listing, I should be able to upload a logo. 
* As a user, I can create a listing for a company.  
* As a user, I can edit a listing for a company. 
* As a user, I can claim a listing, either from the #index or #show view. This sends a request via email to an admin to approve the claim. Once approved, I will receive an email notifying me.
* A listing should not display unless associated with a user or claimed by a user. (Must have a "claimed" field on Company).

##Authentication
* As a user, I should be able to log in. When I log in, I'm redirected to my dashboard.
* As a user, my dashboard contains an #index view of my companies (which link to each Company profile), and a summary of my contact/profile information.
* As a user, I should be able to log out. When I log out, I'm redirected to the Home page. 

##Beta
* As a visitor I should be able to indicate my interest in Boxbee's beta software platform program by filling out a form. This form should update the data to the database and let admins know via email that I filled this out. 

#Assumptions
* Each user has one company. Each company has many users. 

#Tasks
* Switch to https





