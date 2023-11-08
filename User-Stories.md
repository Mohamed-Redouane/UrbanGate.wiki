# Managing accounts
As a buyer/renter/broker/admin, I want to setup an account so that I can include all my information and can be easily communicated with in order to conduct my business adequately. 

Acceptance Criteria:
* I want the ability to set my name so I can be identified.
* I want the ability to choose if I am a buyer, renter or broker.
* I want the ability to set a password for security.
* I want the ability to set my email so I can be contacted.
* The ability to modify name/password/email if necessary. 

Task Breakdown: 
* Sign up / Sign in button in Accounts page
* New page appears to sign in when Sign up / Sign in button is clicked.
* Form to fill in if account already exists (email, password).
* Create a button to sign up. 
* Form to fill in for sign up (email, password, full name, three buttons for type of user created).
* Hash password when logging in / requirements for password.
* Look if username/password matches a user in the database.
* Display message if username/password incorrect.
* When creating an account, it will also create an object in the database 

--------------------------------------------------------------------------

# Search for properties
As a buyer and/or a renter, I want to search for relevant properties based on specific criteria such as location, number of beds/baths, price range, living and lot area dimensions and building type so that I can filter the best-fitted properties for my needs. 

Acceptance Criteria:
* I want to be able to look at a complete collection of houses that are on sale/for rent.
* I want the ability to look and filter these properties according to the attributes I select  

Task Breakdown: 
* Create the little square templates for each property for the home page
* Find the filtered properties in the database
* Price filtering: Slider
* Location filtering: Check-boxes
* Dimensions: Drop down
* Number of beds/baths: Clicker
* Type of property: Check-boxes
* Display all the available properties
* When clicking on a property, another page with more detailed information pops up such as more images, price, mortgage calculator (including a request button).
* Create template/page for each property including images, price, mortgage calculator, visit request button.
 
--------------------------------------------------------------------------

# Requests for visits for properties
As a home buyer/renter, I want to be able to click on a particular building and request a visit at an available date that suits me

Acceptance criteria:
* I want to click on the request button and have a date system with available dates appear
* I want to be able to choose a date and submit my request to a broker 

Task Breakdown:
* On each property page, create a request visit button. 
* When the button is clicked, a calendar system appears and user should be able to click on a date and submit.
* Date is saved in the database. 
* Request sent to broker.
* Display visit request on the broker's page.

--------------------------------------------------------------------------

# CRUD operations on properties
As a real estate broker, I want to be able to list and manage properties on behalf of my clients, so that I can simplify the real-estate workflow and efficiently manage the selling process of the properties. 

Acceptance criteria:
* I want to be able to create property listings and add a description with relevant details to the property. 
* I want to be able to edit property listings so that I can update information regarding the property. 
* After listing my properties, I want to be able to view all my listings and read the descriptions. 
* I want to be able to delete the property listings that are no longer available.

Task Breakdown:
* Have a "create property" button on the account page
* Once clicked, the page will prompt for broker to enter information and pictures of property
* Property information saved in database.
* Have a "edit property" button, which will display information. 
* When clicking "edit property" button, changes can be made. 
* While on the editing property page, a "save"/"cancel" button need to be created. 
* Clicking on "cancel" button will not save the edits in the database.
* Clicking on "save" button will save new edited information in the database.
* Create a "delete" button. 
* Clicking on "delete" button will erase the property from the database.

--------------------------------------------------------------------------

# CRUD operations on brokers
As an admin, I want to be able to manage the broker accounts so that I can properly moderate the system's users to insure security and a pleasant user experience.

Acceptance Criteria:
* Read a list of existing broker accounts so that I can have an overview of all brokers. 
* I want to be able to update the information of broker accounts in the case that a change of status or details is needed. 
* I want to be able to delete broker accounts in the case that they conduct business insincerely.

Task Breakdown:
* Have an "edit brokers" button on account page that can manage/delete broker information 
* Clicking "edit brokers" leads to a new page with a listing of all brokers.
* Create "Create broker" button. 
* Clicking on "create broker" button will pop a new form to fill (email, name, password). 
* Data on new broker is saved in database.
* Create "Update broker" button. 
* Clicking "Update broker" button will allow to change information about the broker. 
* Create "save" button on update broker form will save new information in database.
* Create "Cancel" button on the update broker form will erase all new information edited in the form.
* Create "Delete broker" button.
* Clicking on "delete broker" will erase the broker's information in the database.

--------------------------------------------------------------------------

# Search for Brokers

As a home-buyer/renter, I want to have the ability to search for brokers so that I can find and connect with the right real estate professionals to assist me in my property-related needs.

Acceptance Criteria:
* On the broker page of the real estate website, there should be an easily accessible search bar and I should see all the available brokers.
* The search bar should allow me to input the broker's name.
* When I perform a search, the website should display a list of brokers that match my search criteria.
* Each broker's profile should show their name, photo, contact information, and a brief description of their services.
* The search results page should have filters that allow me to refine my search, including options to sort by location, specialties, and customer ratings.

Task Breakdown:
* Implement a search bar on the broker of the website.
* Make the search bar only visible to home-buyers and renters.
* Display initially all the brokers on the page
* Create a search function that can process user input (name of broker) and return matching broker profiles from the database.
* Build individual broker profile pages that can be accessed by clicking on a broker in the search results.
* Implement filtering options to enhance the user's search experience.

--------------------------------------------------------------------------

# Submit an Offer to Buy a Property

As a home-buyer, I want to have the ability to send offers to the broker to buy properties so I can easily and promptly purchase properties.

Acceptance Criteria:
* When I visit the page of the property I want a button to send an offer available to me.
* I want a notification to be sent to the broker upon me sending my offer so that they are aware of it.
* I want to know if the broker accepts or declines my offer.

Task Breakdown:
* Create a make offer button in the detailed houses page which is only available to home-buyers which displays a form
* When the button is interacted with, the home-buyer shall be prompted to fill a form with a price. 
* When the offer is sent, the right message is alerted.
* The broker should be able to see that an offer was made to a property
* The home-buyer should be able to see a list of all the offers they have done through a new page and the status of their offer

# Offers Management (View, Accept, Reject)

As a registered user (Broker or buyer), I want to be able to manage offers related to properties so that I can efficiently review, accept, or reject offers that have been made on the properties.

Acceptance Criteria:
* When I log in to my user account, I should have access to a section to manage offers.
* In the offers management section, I want to see a list of all the offers I've received on my listed properties.
* Each offer in the list should display essential details, including the property's name or address, the offer amount, the date the offer was made.
* I should be able to click on an offer to view more detailed information about it, such as the buyer's contact information, any attached messages, and any terms and conditions associated with the offer.
* In the detailed view of an offer, I want the ability to accept the offer, which signifies my intention to proceed with the sale, or reject the offer if it does not meet my requirements.
* If I choose to accept an offer, I should be prompted to confirm the acceptance.
* If I choose to reject an offer, I should be prompted to confirm the rejection and optionally provide a reason for the rejection.
* I should be able to easily navigate back to the list of offers from the detailed view.
* Once I've accepted or rejected an offer, the offer's status should be updated accordingly in the list of offers.

Task Breakdown:
* Create an offers management page (with a respective nav-bar) accessible from the user's dashboard.
* This new offers page will display the submitted offers for the home-buyer
* This new offers page will display the received offers for the broker
* Design a detailed view for each offer, accessible by clicking on an offer in the list.
* Implement functionality to accept or reject offers and provide confirmation prompts.
* Allow users to provide additional details or reasons when a broker accepts or rejects offers.
* Update the status of offers in real-time based on the user's actions.
* Don't display the a property if an offer has been accepted 

# Mortgage Calculator 
As a home-buyer, I want to have access to a mortgage calculator to determine my monthly mortgage payment according to the price, the interest rate and the term of the payment.

Acceptance Criteria:
* When I am a homebuyer, the mortgage calculator button should appear on the detail house page.
* When I am any other user other than the homebuyer, the mortgage calculator button should not appear on the detail house page.
* When I click on the Open Calculator button, a form should pop up with inputs to fill in (mortgage payment, interest rate, term).
* When I click on the calculate button, a message with the correct monthly payment should be displayed. 

Task Breakdown:
* Create a form with mortgage payment, interest rate & term to fill in. 
* Create the logic behind the calculations to get the monthly payment.
* Display a message with the monthly payment.

# Visit Request and Offers Display
As a buyer/renter, I want to be able to see a list of my visit requests and offers made so that I can efficiently review them and know if they are pending, accepted, or rejected. 

Acceptance Criteria:
* When I am a buyer/renter, a list of my visit requests and offers made should be displayed.
* In each visit request and offer made, the status of the request and offer should be displayed (pending, accepted, rejected).
* If a broker did not accept not reject an offer/visit request, the status should be pending. 
* If a broker updates the status of an offer/visit request, the status should also be updated in the buyer/renter profile. 
* When I am a guest user, a message should be displayed to prompt the user to log in in order to display any visit requests or offers made. 

Task Breakdown: 
* Create a page for guest user to prompt them into logging in to look at their offers/visit requests made (if any).
* Display a message if there are no offers/visit requests made by the buyer/renter.
* Create a template of offer to be displayed for the buyer/renter.
* Display all the offers made by the buyer/renter. 
* Create a template of visit request to be displayed for the buyer/renter.
* Display all the visit requests made by the buyer/renter.