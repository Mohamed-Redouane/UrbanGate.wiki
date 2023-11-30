# Sprint 1

- Anthony El-Khoury (40262893) : Organized meetings, setup the environment, wrote a user story (4 hrs)
- Azmi Abidi (40248132) : Setup organize and design the ReadMe file, team contribution (4 hrs)
- Matthew Thomas Pompeo (40263242) : Created user stories, added acceptance criteria, created issues, assigned roles. (2 hrs)
- Mohamed Nemroud (40153847) : Setup the environment and the repository and contributed to the ReadMe file. (3 hrs)
- Nguyen-My-Linh Tang (40229505) : Created user stories, management of the wiki, meeting minutes, task breakdown (3 hrs)
- Tanzir Hoque (40210275) : Overviewed User Stories, improved project description, assigned roles. (2 hrs)

# Sprint 2
<table>
<tr> <th> Person </th><th> Worked on </th></tr>
<tr> <th> Anthony El-Khoury (40262893)</th> 
<td> 
Account system: <ul> 
<li> Creation of an account in data base</li> 
<li> Verification of the information before creating a user </li>  
<li> Successful sign-in sends an ID that is stored in local storage of browser </li> 
<li> In any case, sends an alert with the appropriate message </li>   
<li>Logic for the updating of user information </li>
</ul> 
<br>
CRUD and filtering on properties: <ul>
<li> Creation of a property that gets stored in database</li>
<li> Sending back the correct response whether the creation succeeded or failed</li>
<li> Filtering of the properties based on check-boxes </li>
</ul>
Preparation for testing: <ul>
<li> Setup github actions </li>
</ul>

<tr> <th> Matthew Thomas Pompeo (40263242)</th> 
<td> 
CRUD for Properties: <ul> 
<li> Implementation of property detail page to display the elements of a chosen property from the houses page </li>
<li> Fetch property parameters by Id </li>
<li> Sending parameters through Urls to the frontend and backend </li>
<li> Edit Properties page to edit the property's elements and change them in the database </li> 
<li> Delete properties page to confirm the deletion of a property and remove the property from existing listings/database </li>    
</ul> 
<br>
Managing Accounts: <ul>
<li> Creation of Sign in/sign up forms </li>
<li> Handling form submissions to make post request </li>
</ul>



<tr> <th> Nguyen-My-Linh Tang (40229505)</th> 
<td> 
Search for Properties: <ul> 
<li> Creation house template & detail house template </li> 
<li> Creation of filter box with the all the different filtering dropdown</li>  
<li> Front-end of House pages & More Detail Page </li>
<li> Implementation of filtering of properties </li> 
<li> Implementation Calculator Mortgage </li> 
</ul> 
<br>
Others <ul>
<li> Frontend of About Page </li>
<li> Identification of user type on header </li>
<li> Documentation on Meeting Minutes </li>


<tr> <th> Azmi Abidi 
(40248132)</th> 
<td> 
Search for Properties: <ul> 
<li> Implementation of filters </li>  
<li> Implementation of the Calculator Mortgage </li> 
<li> Logic of the Calculator Mortgage </li> 
</ul> 
<br>
Request Visit Button: <ul>
<li> Implementation of the request visit button </li>
<li> Implementation of the choices for time as a dropdown list </li>
<li> Implementation of a calendar for dates </li>
<li> Frontend and design of the Request Visit Button </li>
</ul>
<br>
Other <ul>
<li> Frontend of Broker/Admin page </li>
<li> Frontend of Accounts page </li>
<li> Search bar for the Houses page </li>
<li> Sign In and Log In forms </li>

<tr> <th> Tanzir Hoque (40210275)</th> 
<td> 
CRUD for Brokers: <ul> 
<li> Implementation of the editing broker button </li>
<li> Implementation of the new page corresponding to the broker to be edited, displaying data </li>
<li> Implementation of the updating broker page, basic implementation of checking if broker already exists </li> 
<li> Deleting the broker and removing the broker from the database </li>    
<li> Deleting the properties associated with the broker to be deleted </li>  
<li> Display all properties associated with the corresponding broker in Manage Properties </li>
</ul> 
<br>
Managing Accounts: <ul>
<li> Detailed implementation of User sign-in and logic to check validity </li>
</ul>
<br>
User Permissions: <ul>
<li> Display "Send Visit Request" and "Mortgage Calculator" to homebuyers & renters, and the latter to homebuyers only. </li>
</ul>
<br>
Admin CRUD Operations: <ul>
<li> Added admin role, admin CRUD operations. </li>
</ul>
<tr> <th> Mohamed Nemroud (40153847)</th> 
<td> 
Server and Database Setup: <ul> 
<li> Created the Database. </li> 
<li> Create the Server.</li>  
<li> Successfully established the Connection between the Database and the Server. </li>
<li> Designed and Implemented the Database Schema.</li> 
</ul> 
<br>
Request Visit Feature Implementation <ul>
<li> Designed the Request Visits feature, allowing users to request property visits. </li>
<li> Developed the functionality to create a visit request and store it in the database. </li>
<li>Implemented a mechanism to provide the user with a clear and accurate response, indicating the status of their visit request (whether it was sent or not).</li>
<li>Created a method to efficiently retrieve visit requests from the database.</li>
<li>Displayed the retrieved visit requests on the broker page for convenient access and management.</li>

</table>

# Sprint 3
<table>
<tr> <th> Person </th><th> Worked on </th></tr>

<tr> <th> Anthony El-Khoury (40262893)</th> 
<td>
<ul> 
<li> The search brokers feature (helped Tanzir) </li>
<li> Implemented the sorting of brokers by name (frontend) </li>
<li> Implemented the offers page for homebuyers: offers sent by the homebuyer can now be viewed by themselves (backend + frontend) </li>
<li> Adjusted the CSS to update and enhance visuals</li>
</ul>
</td> 
</tr>

<tr> <th> Matthew Thomas Pompeo (40263242) </th> 
<td>
<ul> 
<li> Created an offer button on the more property detail page </li>
<li> Created a form which will open from the offer button and be displayed overlayed over the more property detail page</li>
<li> Created routes to handle the submission of the form </li>
<li> Created an endpoint to store the offer into the database </li>
</ul>  

<tr> <th> Nguyen-My-Linh Tang (40229505)</th> 
<td> 
<ul> 
<li> Meeting Minutes </li>
<li> Sprint Planning 4 </li>
<li> User Stories </li>
</ul> 


<tr> <th> Azmi Abidi (40248132) </th> 
<td>
<ul> 
<li> Request visit and make offer (Frontend) </li>
<li> Acceptance Test </li>
<li> User Stories </li>
<li> Create a Property page and Accounts page </li>
</ul> 

<tr> <th> Tanzir Hoque (40210275)</th> 
<td> 
Search for Brokers: <ul> 
<li> Implementation of the ability to search for broker if homebuyer/renter </li>
<li> Implementation of the search bar, button, and clear </li>
<li> Implementation of the database lookup for all brokers matching search query </li> 
<li> Display all brokers that match with the search query </li>    
</ul> 


<tr> <th> Mohamed Nemroud (40153847)</th> 
<td> 
Managing Accounts: <ul> 
<li> Implemented password hashing during user creation to enhance security. </li> 
<li> Developed password validation by comparing the entered password with the hashed version.</li>  

</ul> 
<br>
Request Visits: <ul>
<li> Enabled the broker acceptance or rejection of visit requests from homebuyers/renters, with corresponding updates to the request status and storing the corresponding date in the database.</li>
<li> Implemented informative messages for users, indicating if the visit request has already been accepted or rejected. </li>
</ul>
<br>

Submit an Offer to Buy a Property: <ul>
<li> Created the "send offers" model in the database for organized offer management.</li>
<li> Enabled brokers to view a list of offers. </li>
<li> Implemented functionality to accept or reject offers submitted by homebuyers/renters, updating the request status accordingly. </li>
<li> Provided clear and informative messages for users in case the offer is already accepted or rejected. </li>



</table>

# Sprint 4
<table>
<tr> <th> Person </th><th> Worked on </th></tr>

<tr> <th> Anthony El-Khoury (40262893)</th> 
<td> New feature:
<ul> 
<li> Worked on the 'save to favorites' feature </li>
<li> Homebuyers see a star at the bottom of the property which allows them to save a house to their favorites </li>
<li> Clicking the star again will remove that property from favorites </li>
</ul>


<tr> <th> Matthew Thomas Pompeo (40263242) </th> 
<td>
<ul> 
<li>  Added previously missing acceptance tests which evaluate functionality </li>
<li> Linked the acceptance tests to the proper tag under the issues tab </li>
</ul>  

<tr> <th> Nguyen-My-Linh Tang (40229505)</th> 
<td> 
<ul> 
<li> Fixed the responsiveness of About page </li>
<li> Meeting Minutes </li>
<li> Fixed the mortgage calculator </li>
</ul> 


<tr> <th> Azmi Abidi (40248132) </th> 
<td> 
<ul> 
<li> Worked on the acceptance tests</li>
</ul> 

<tr> <th> Tanzir Hoque (40210275)</th> 
<td> 
<ul> 
<li> Set up of ESLint for Static analysis of code </li>
<li> Read the report generated by ESLint and assessed the issues </li>
</ul> 


<tr> <th> Mohamed Nemroud (40153847)</th> 
<td> 
<br>
Deployment: <ul>
<li> Established a new backend repository for seamless deployment using Railway.</li>
<li> Configured and set up Railway for the deployment processes. </li>
<li> deployed the frontend utilizing Firebase infrastructure.</li>
</ul>
<br>

Testing: <ul>
<li> Conducted comprehensive testing for key endpoints including create user, check user, read property, read visit request, and search broker.</li>
<li> Utilized `Jest` and `Supertest` to automated testing procedures. </li>
<li> Configured Jest to support TypeScript, using `Babelrc` for efficient integration. </li>

</table>