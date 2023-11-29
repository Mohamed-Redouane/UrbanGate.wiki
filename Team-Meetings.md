# Meeting 1 (in Person) 
> _(September 14, 2023)_ <br>
> _All members present_
* Formed the team
* Discussed/decided on the technologies to be used, MERN stack
* Exchanged contact information
* Made a GitHub repository and added all members and the TA
* Made a Discord server in order to communicate online

Total time: 45 minutes

# Meeting 2 (Online)
> _(September 19, 2023)_ <br>
> _All members present_
* Reviewed and discussed the requirements of the project
* Decided on the name of our group
* Familiarized with how to use GitHub Wiki
* Decided to meet every 2-3 days for sprint 2 and beyond
* Split the tasks for Sprint 1

Total time: 1h30 min

# Meeting 3 (in Person) 
> _(September 21, 2023)_ <br>
> _All members present_
* Asked questions and clarifications to the TA regarding the GitHub Page, task breakdown and user stories. 
* Discussed in group about the user stories written individually and how they could be improved. 
* Discussed and worked on the task breakdown together for 2 user stories. 
* Discussed about the design of features we want to implement. 
* Continued the README file.

Total time: 1h30 min

# Meeting 4 (in Person) 
> _(September 28, 2023)_ <br>
> _All members present_
* Demonstrated README and wiki to TA. 
* Improved the README file. 
* Discussed and divided the user stories into tasks and created issues for every one of them. 
* Discussed about the design of features we want to implement.
* Discussed about the UI.
* Setup the environment for sprint 2 

Total time: 1h15 min

# Meeting 5 (Online) 
> _(September 30, 2023)_ <br>
> _All members present_
* Discussed priorities and what needs to be done first
* Assigned specific roles and discussed frontend React features  

Total time: 25 min

# Meeting 6 (Online) 
> _(October 1, 2023)_ <br>
> _1 member missing (Matthew)_
* Looked at frontend progress 
* Prototype of houses being displayed as cards in a page
* Sign in/ Sign up buttons were created 
* Discussion of backend and how to use Express library

Total time: 25 min

# Meeting 7 (In-Person) 
> _(October 5, 2023)_ <br>
> _1 member missing (Tanzir)_
* Reviewed Github with the TA. Comments: We should be rewriting the issues more in details, one for each task. 
* Merged everyone's work into GitHub and validating if it worked. Came to a consensus that one should push as soon as they are done with one feature to not create too many merging conflicts.

Total time: 45 min

# Meeting 8 (Online) 
> _(October 8, 2023)_ <br>
> _All members present_
* Showed progress with the database and explained to the team how it works.
* Able to create an object in the database through the sign up form. Able to only sign up with the same email once, meaning there will be no creation of two objects with the same email. 
* Next meeting will be tomorrow, where progress on the database should be made. 
* Discussed about adding a pop-up message if the sign up email already exists. 

Total time: 20 min

# Meeting 9 (Online) 
> _(October 10, 2023)_ <br>
> _All members present_

Discussed about the next steps to take:
* Azmi and My-Linh are responsible for the mortgage calculator
* Anthony and Matt are responsible for the creation of properties in the database through a button
* Tanzir and Mohammed are responsible for storing userID in localstorage (sessions)

Total time: 20 min

# Meeting 10 (Online)
> _(October 11, 2023)_ <br>
> _All members present_
* Discussed and reviewed how to use github when there are pull requests. Reviewees need to be assigned before being able to merge branch. Need to close issues if a pull request complete the task described in the issue.

Discussed about the next step to take: 
* Azmi and My-Linh are responsible for the dropdown multi-select filter
* Anthony and Tanzir are responsible for the display of house templates from the database (from create property)
* Matt and Mohammed are responsible for visit requests. 

Total time: 30 min

# Meeting 11 (Online)
> _(October 12, 2023)_ <br>
> _All members present_
* Discussed and reviewed on how the pull request from yesterday's work were made. Everyone reviewed the same branch in order to be able to merge. While merging, a few conflict arose. But by looking carefully at the files and the previous work done, the conflicts were resolved and yesterday's work were able to all merge into main. 

Discussed about the next step to take today: 
* My-Linh and Anthony will work on the dropdown menu in the form of creation of property, fix the schema of the database for the options of property location, and filter the database according to the filter button choices. 
* Matt is responsible for the more detail page on each property.
* Azmi is responsible for the position of sign in/sign up button.
* Mohammed is still trying to fix the request visits with the database.
* Tanzir will work on the front-end validation.

Total time: 45 min

# Meeting 12 (Online)
> _(October 13, 2023)_ <br>
> _All members present_
* We adjusted the dropdown filters to only one selected option possible in the home page to facilitate the filtering process. 
* We adjusted the form in the create property to display dropdown menu options to facilitate the filtering process. 
* Filtering from front-end and fetching the filtered properties in the database is done and works well. The only issue is with the price range filtering, since it is not the same type as the other filters. We still need to determine if we want to find a solution for slider filtering or change the price range filter into a dropdown box. 
* Broker validation from the front-end works. The buttons create/manage on the broker's page is only available/seen if the user has logged in in a broker's account. Or else, the user sees another user interface without the buttons. 
* More detail page is able to retrieve the property's attributes from the database through its id. Had problems with area, beds and baths, but has been resolved due to different type (string vs number). Since changes from the house.tsx files have been made, the more detail page might need to be reworked on. 
* Request visit still needs to be worked on. Need to be able to retrieve the information from the database. 
* One problem that has came up is the option to click both options of buyer/broker in the sign in/sign up page. 

Discussed about the next step to take today: 
* Matt and Mohammed will try to fix the request visits. 
* Anthony and Tanzir will work on the update/delete brokers. 
* My-Linh will work on the display About us Page.
* Azmi will work on the display of the Broker's page.

Total time: 1 hour

# Meeting 12 (Online)
> _(October 14, 2023)_ <br>
> _1 member missing (Mohammed)_
* Anthony and Tanzir finished working on broker update and delete operation. CRUD operations on brokers are done and are well working. 
* Matt worked on delete properties. Update/Edit properties still need to be done. 
* Request visits still needs to be worked on. Mohammed has been assigned to making it work. 

Discussed about the next step to take for the next meeting: 
* Include references in the code as comments.
* Fix/work on the github issues assignments. Everyone should go through the issues and assigned to themselves if have worked on it previously. This is because we didn't know how to properly use github and assign issues to each one of us, and match pull requests according to the issues worked on. 
* My-Linh will work on the front-end of the houses and the header. 
* Azmi will work on the front-end of the broker's page and sign in/sign up.
* Matt will work on the update properties. 
* Anthony will reorganize the issues to ensure there are no duplicates.
* Mohammed will continue to work on the request visits.
* Tanzir will work on the displaying of the user type next to the sign in/sign up button. 

Total time: 45 min

# Meeting 13 (Online)
> _(October 17, 2023)_ <br>
> _All members present_
* Request visits still has some issues. They are sent to the database, but there are some issues with the id retrieving. 
* Anthony has been refactoring the code to make the code more readable.
* About page and Houses/Property Detail front end has been finished. 

Total time: 15 min

# Meeting 14 (Online)
> _(October 22, 2023)_ <br>
> _All members present_
* Pull requests pending have been reviewed together and merged. The frontend of the website has been mainly been finished. 
* Request visits are still being worked on. There's still an issue with the relationship between properties/brokers id and the relationship between properties and the visit request. Mohammed will continue to debug and make it work. 
* There's an issue with the delete properties feature. The property is not being deleted from the database for the arrays of properties owned by a broker.
* The type of user "renter" is missing. The button morgarge calculator should not be displayed if the account is a renter user. Anthony and Tanzir are responsible to fix that. 
* The price range filter needs to be redone. An option discussed is to do a filter dropdown with different ranges of price. My-Linh will work on that. 
* Matt and Azmi will be planning the sprint 3 and write new user stories to work on for the oncoming sprint.

Total time: 30 min

 # Meeting 15 (Online)
> _(October 24, 2023)_ <br>
> _All members present_
* Pull requests pending have been reviewed together and merged.
* The filter price and the status price have been implemented and are working well.
* The verification of already existing email has been implemented during sign-up/creating/editing an account.  
* Request visits is working and can be displayed on the broker's account. However, the reschedule and cancel feature have not been implemented yet. Those features will have to be worked on during sprint 3. 
* One problem encountered that we will try to fix during sprint 3 is when deleting a broker, the associated properties are not deleted and are still being displayed.
* Things to do before end of sprint 2: set up Github Actoins, refactoring and add references, set up user stories/task breakdowns and issues for sprint 3.

Total time: 30 min

 # Meeting 16 (Online)
> _(October 26, 2023)_ <br>
> _All members present_
* Pull requests pending have been reviewed together and merged.
* Delete broker's properties in database when the broker has been deleted
* Front-end of request visits has been finished.
* Anthony worked on the user stories and task breakdown for sprint 3.
* Went over sprint 2 requirements and completed what was missing (team contribution, form evaluation to complete, user stories & task breakdown review, issues for the user stories/task breakdown has been created). 
* Last overview/testing of the implementation of the features for sprint 2 to see if there were any errors and writing acceptance test.

# Meeting 17 (In-Person)
> _(October 26, 2023)_ <br>
> _All members present_
* We have met with the TA and presented our work. Everything looks good but a few features are still missing. As we mentioned in a previous meeting, the reschedule/cancel visit request will be implemented in Sprint 3. Moreover, one feature we did not think about doing is to delete the visit request associated to a broker once the broker is deleted. We have implemented this for associated properties but not associated visit request. This will also be done for Sprint 3. 

Total time: 45 min

 # Meeting 18 (Online)
> _(October 28, 2023)_ <br>
> _All members present_
* Recapitulation of what is left to do for sprint 2: Refactoring/References and Sprint Planning for Sprint 3. 
* For Sprint 3, Mohammed and Matt will mainly focus on the submission of offers since it is similar to the visit requests feature. This feature needs to be implemented before doing the Offer Management.
* For Sprint 3, Anthony and Tanzir will mainly focus on the Search for Brokers features.
* For Sprint 3, My-Linh and Azmi will mainly focus on the Frontend of each user story.

Total time: 30 min

 # Meeting 19 (In-Person)
> _(November 2nd, 2023)_ <br>
> _All members present_
* This meeting was a short one with the TA. We showed our progress to the TA. We have incorporated the feature of Submitting an offer. The offer is successfully sent to the database & is also successfully fetched to be displayed in the Frontend. The frontend of this feature is still need to be worked on.
* Moreover, we clarified on the "Offer Management" user story if it needed to be implemented for Sprint 3 since it was not explicitly said in the instructions of Sprint 3. We have concluded that this feature will be implemented since it should be the same with the visit requests.

Total time: 40 min

 # Meeting 20 (Online)
> _(November 5th, 2023)_ <br>
> _All members present_
* All pull requests have been reviewed together and merged. After merging, we realized that some features did not appear (Submit Offer button). After looking through the reviewed files, we found out that a branch was forgotten to be pushed. 
* Frontend of the accounts page has been updated on. 
* Search for brokers feature has also been implemented. The search broker feature has the option to be filtered by entering a broker's name (clear or enter) or by displaying all the broker's name alphabetically. 
* Submit Offer feature works. However, the offers made to the properties are not displayed on the broker's page not the homebuyer/renter page. 
* For the next meeting, Anthony & Matt will work on the testing; Mohammed finish the visit request management/offer management(accept/request); My-Linh & * Azmi will work on the front end (brokers/fix header/offers/visit request but the last two can only be implemented once the management feature is done). 

Total time: 45 min

 # Meeting 21 (Online)
> _(November 7th, 2023)_ <br>
> _All members present_
* Password hashing has been implemented. 
* Fixes on the front end has been done. The modals has been improved: the visit request modal remains open after selecting a date. 
* The feature of accepting and rejecting the visit requests has been implemented. The front end still needs to be worked on. The visit requests are displayed only on the brokers profile and only them have access to accept/reject. If the request is accepted once, and the broker continues to click on accept, it displays a message that it cannot be accepted more than once. If the request is rejected once, and the broker continues to click on reject, it displays a message that it cannot be rejected more than once. If the request is accepted, the broker can still decide to reject after accepting. The status of the visit request is displayed on the visit request template. 
* The feature of accepting and rejecting the offers has been implemented. The front end still needs to be worked on. The feature of accepting/rejecting offers works the same as the visit requests. 
* For next meeting with the TA, Anthony will try to implement the testing and My-Linh will do the planning for Sprint 4.

Total time: 30 min

 # Meeting 22 (Online)
> _(November 21st, 2023)_ <br>
> _All members present_

* Anthony has implemented the Favorite Wishlist User Story properly. 
* Mohammed has implemented part of the testing. It is not complete yet. He has also worked on the deployment (Used Firebase for the Front end & Railway for the Backend). The pull request for the deployment will be the last thing to merge. 
* My-Linh has worked on the responsiveness of the About page, has fixed the modal calculator and the broker's template.
* The only thing left is to search and repair software bugs using an automatic tool. 

Total time: 30 min

# Meeting 23 (Online)
> _(November 26th, 2023)_ <br>
> _All members present_

* Pull requests have been reviewed all together and merged. In these request, deployment has been implemented by Mohammed and code refactoring has been done by Anthony.
* Acceptance tests for Sprint 4 has also been written by Azmi.
* Went over the guidelines of Sprint 4 and make sure everything was covered. Everything has been done but the team contribution and the evaluation forms. Those will be done separately before the deadline. 
* Went over the project report and project presentation. We have decided to create an online document in order to work on it together.

Total time: 30 min