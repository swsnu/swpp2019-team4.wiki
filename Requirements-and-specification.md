# ASSA (Auto Scheduling & Sharing App)

Requirement and Specification Document

05/10/2019, version 1.0

## Project Abstract

A system that recommends optimal timetables can help many university students who struggle with making a timetable. The students can save some time because they only need to consider the small number of good timetables recommended by the system instead of considering a large number of combinations. The system can also provide a suitable combination that the user may not have thought of.

 A system that shares timetables also has some advantages, too. In the early stage of organizing your timetable, we can use the timetable shared by other students to build a better timetable. After constructing the timetable, we can use the timetable information of close friends to search for friends to have lunch with or find friends to play with.

 Therefore, we want to create a useful service that can recommend suitable timetables to users and can help users to share the timetable with others. Our timetable recommendation part will contain a user interface that allows users to construct their own timetable and a recommendation tool that makes optimal timetables that satisfies the user specification. Our timetable sharing part will allow you to manage your friends list, and keeps track of your friends' timetables and current status.

## Document Revision History

Rev 1.0 2019-10-05 - initial version

## Customer

In general, any university student can be a potential customer of this system. More specifically, 
our main target customers will be university students who want to fill classes smartly in their timetables, or who want to check their friends' status right away so that they can meet together.

## Competitive Landscape

**SNUTT** is a timetable app that allows you to search for lectures at Seoul National University and add them to your timetable. The beauty of SNUTT is that you can search for the lessons you want and add them to the timetable and have a clear view of the finished timetable. In other words, the problem is that you have to create a timetable app but rely only on the lecture search function. The ASSA differentiated itself by recommending a timetable that suits them with information such as their preferred subject and time zone. In addition, SNUTT will make plans to use the completed timetable by sharing the timetable that does not exist with friends, checking the timetable of the shared friend, and summarizing whether the friend is currently taking a class in the friend window.

**Everytime** supports the university community and timetable services. Among the functions related to the timetable, there is a function of checking and registering lecture evaluation, creating and sharing a timetable. There is also a feature that allows you to combine timetables using the wizard function when creating a timetable. This function contains 1-10 subjects in each group and then selects one subject from each group to show the timetable of all possible cases. However, since the brute-force method is used, the number of groups and subjects that can be selected is limited, and it is difficult to find an optimal timetable according to the user's preference among numerous timetables. In contrast, ASSA can use ML to more efficiently find subjects and timetables that meet the user's preferences.


In **SNULife Class+**, you can see how many subjects people rated. People's grades give you an indirect recommendation of courses to determine which subjects will be included in the timetable. However, not all subjects are written, and they are very subjective because people have to write their own scores. Unlike Classroom +, ASSA is already scored for all subjects and provides timetables for each individual, with the best possible subjectivity.


## User Stories


* Case 1. Signing up ASSA
  * Feature: Sign-up ASSA website
  * Actors: SNU students
  * Precondition: The user has to be not registered yet.
  * Trigger: User clicks the sign-up button
  * Scenario
    * The page shows a form that gets ID, password, password confirmation and E-mail.
    * The user fills the form and submits.
    * The user gets a verification mail.
    * The user gets into the link to verify the account.
  * Exceptions
    * The user does not fill out all fields and submit them.
    * The user puts an ID that already exists.
    * The user puts a password confirmation that does not match with password.
  * Acceptance Test
    * Given the user has fill out all forms appropriately
    * When the user clicks on the submit button
    * Then the user should see verification mail from their E-mail

* Case 2. Log-in ASSA
  * Feature: Log-in ASSA website
  * Precondition: The user has to be registered.
  * Trigger: Enter ASSA log-in page
  * Scenario
    * The page shows a form that gets id, password
    * The user fills the form and submits
  * Exceptions
    * The user log-in with wrong email or password
  * Acceptance Test
    * Given the user who is not logged in on the login page
    * When the user fill out forms email and pw and clicks on login button
    * Then user go to main page


* Case 3. Updating personal information
  * Feature: Update personal information
  * Precondition: The user has to be logged in.
  * Trigger: The user clicks the setting button.
  * Scenario
    * The page shows a form that gets the user’s department, grade, new password, and current password.
    * The user fills the form and submits it.
  * Exceptions
    * The user fills invalid information.
    * The user fills the wrong current password.
  * Acceptance Test
    * Given the user who logged in on main page
    * When the user clicked setting tab
    * Then the user go to setting page

* Case 4. Checking specific timetable
  * Feature: Checking specific timetable
  * Precondition: The user has to be logged in.
  * Trigger: The user clicks the timetable management button.
  * Scenario
    * The page shows the large main timetable and list of timetables. 
    * The user selects a timetable that he/she wants from the list.
    * The page shows the selected timetable.
  * Acceptance Test
    * Given the user who logged in on the timetable page
    * When the user clicked specific timetable label
    * Then the specific timetable shown
* Case 5. Checking friends’ status
  * Feature: Checking friends’ status
  * Precondition: The user has to be logged in and positioned at the main Page and has at least one friend.
  * Trigger: The use clicks the main page button.
  * Scenario
    * The page shows friends’ list and status.
  * Acceptance Test
    * Given the user who logged in and has at least one friend 
    * When the user clicked the main page button
    * Then the page shows friends’ list and status

* Case 6 . Checking a friend requests
  * Feature: Checking a friend requests what user sent or received
  * Precondition: The user has to be logged in.
  * Trigger: The user clicks on the friend request button.
  * Scenario
    * The page shows a list of sent and received requests.
  * Exceptions
    * Another user has sent/cancelled the request when the user is watching the page.
  * Acceptance Test
    * Given the user has logged in
    * When the user clicks on the friend request button
    * Then the page shows a list of sent and received requests

* Case 7. Sending a friend request
  * Feature: Sending a friend request
  * Precondition: The user has to be logged in and positioned at the friend request page.
  * Trigger: User clicks the friend request button.
  * Scenario
    * The page shows a list of sent and received requests.
    * The user fills the form with ID
    * The user clicks the request send button.
  * Exceptions
    * The user submits an invalid ID.
    * The user sends a friend request to who already is a friend or already got a friend request.
  * Acceptance Test
    * Given the used has logged in and positioned at the friend request page
    * When the user fill the form with ID and clicks the request send button
    * Then a friend request is sended to corresponding ID

* Case 8. Accept a friend request
  * Feature: Accept a friend request
  * Precondition: The user has to be logged in and positioned at the friend request page.
  * Trigger: User clicks the friend accept button.
  * Scenario
    * The page shows a list of sent and received requests.
    * At the list, there is another user’s ID that requests the user as a friend.
    * The user clicks the accept button next to ID.
    * The ID is removed from the list and added to the friend list.
  * Exceptions
    * Another user has cancelled the request when the user is about to accept the request.
  * Acceptance Test
    * Given the user is at the friend request page
    * When the user clicks on the friend accept button
    * Then new user is added to the friend list

* Case 9. Checking friends’ timetable from main page
  * Feature: Checking friends’ timetable
  * Precondition: The user has to be logged in.
  * Trigger: The user clicks the main page button.
  * Scenario
    * The user finds a friend from the friends list.
    * The user clicks the friend’s name
  * Exceptions
    * The user is trying to view the timetable of a withdrawn user.
  * Acceptance Test
    * Given the user has logged in and the user is in the main page
    * When the user finds a friend from the friends list and click the friend’s name
    * Then the user can check friends’ timetable

* Case 10. Checking friends’ timetable from friends page
  * Feature: Checking friends’ timetable
  * Precondition: The user has to be logged in.
  * Trigger: The user clicks the ‘friends’ button.
  * Scenario
    * The user finds a friend from the friends list.
    * The user clicks the friend’s name
  * Exceptions
    * The user is trying to view the timetable of a withdrawn user.
  * Acceptance Test
    * Given the user has logged in and the user is in the friends page
    * When the user finds a friend from the friends list and click the friend’s name
    * Then the user can check friends’ timetable

* Case 11. Deleting the timetable
  * Feature: Deleting the timetable
  * Precondition: At least two timetable exist && User is logged-in && User is in timetable management page
  * Trigger: User clicks ‘delete’ button of the timetable
  * Scenario
    * User selects a timetable to be deleted
    * User clicks ‘delete’ button of the timetable
    * The timetable is deleted from user’s timetable list 
  * Exceptions
    * Only one timetable exists and the user tries to delete it
  * Acceptance Test
    * Given the user logged in who has at least timetable and at timetable management page
    * When user clicks delete button of the timetable
    * Then the timetable is deleted from user’s timetable list

* Case 12. Creating an empty timetable
  * Feature: Creating an empty timetable
  * Precondition: No more than 99 timetable exist && User is logged-in && User is in timetable management page
  * Trigger: User clicks the ‘Add’ button
  * Scenario
    * User clicks the ‘add’ button
    * New empty timetable added to user’s timetable list
  * Exceptions
    * The user clicks the ‘Add’ button and has 100 timetables on the list.
  * Acceptance Test
    * Given the user has less than 100 timetables
    * When the user clicks the ‘Add’ button
    * Then empty timetable is created and added to timetable list

* Case 13. Adding specific subjects to the timetable
  * Feature:  Adding specific subject to the timetable
  * Precondition: The user has to be logged in.
  * Trigger: The user clicks on the timetable management button.
  * Scenario
    * The user searches subject what he/she wants to add.
    * The page shows the subjects that matches the criteria.
    * The user clicks on the subject block.
    * The subject is added to the timetable. 
  * Exceptions
    * The user tries to add overlapping subjects.
    * The user tries to add a subject that already exists.
    * The user tries to add over limited credit
  * Acceptance Test
    * Given the user who is logged in is on the timetable page 
    * When the user searches subject and clicks the add button
    * Then the course is added to the timetable

* Case 14. Get timetable recommendations
  * Feature: User gets recommended timetables
  * Precondition: User is making timetable and user is logged-in
  * Trigger: User clicks the ‘timetable recommendation’ button
  * Scenario
    * User redirects to timetable recommendation page
    * User inputs requirements on timetable recommendation page
    * User gets recommended timetable
  * Acceptance Test
    * Given the user who is logged in on timetable recommendation page
    * When the user clicked the timetable recommendation button and inputs specifications
    * Then the user can get recommended timetable

* Case 15. Save recommended timetables
  * Feature: Save recommended timetables
  * Precondition: Timetable recommendation is done. Also, user has to be logged-in and in recommendation page.
  * Trigger: Click the ‘Save’ button
  * Scenario
    * After timetable recommendation, user choose timetables to be saved
    * Timetables are added to user’s timetable list
  * Exception
    * When user tries to save more than 100 timetables including the timetables in the list
  * Acceptance Test
    * Given the timetable recommendation is done
    * When the user click the ‘save’ button of some recommended timetables
    * Then selected timetables are added to timetable list.

* Case 16. Set a timetable as main timetable
  * Feature: Choose one timetable and make it as main timetable
  * Precondition: User has made some timetables. Also, user has to be logged-in and user is in timetable management page
  * Trigger: Click the ‘Select as main’ button
  * Scenario
    * User’s timetables are listed and each timetable has ‘select as main’ button
    * User Click ‘select as main’ button of the timetable
    * The timetable set to main timetable and will be shown on the main page
  * Exceptions
    * Make the main timetable as the main timetable
  * Acceptance Test
    * Given the user has some timetables
    * When the user select a timetable to be a main timetable
    * Then that timetable becomes a main timetable and can see on the main page

* Case 17. Log-out ASSA
  * Feature: Log-out ASSA website
  * Precondition: The user has to be logged in.
  * Trigger: User clicks the logout button
  * Scenario
    * User clicks the logout button
    * User is logged out and return to login page
  * Acceptance Test
    * Given the user has logged in
    * When user click the log out button
    * Then the user gets logged out and redirect to login page

## User Interface Requirements

![](https://raw.githubusercontent.com/swsnu/swpp2019-team4/master/UIDesign.png)