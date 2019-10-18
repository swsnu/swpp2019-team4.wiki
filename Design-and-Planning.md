## Document Revision History
Design and Planning Document
18/10/2019, version 1.0
## System Architecture
![](https://github.com/swsnu/swpp2019-team4/blob/master/image/System%20Architecture.png)
## Design Details
### Model
![](https://github.com/swsnu/swpp2019-team4/blob/master/image/Model.png)
This image shows a ERD(Entity Relation Diagram) of the model. For each entity, primary and foreign keys are on the left, fields are on the middle and types are on the right.
### View
#### UI / UX
![](https://github.com/swsnu/swpp2019-team4/blob/master/image/UIDesign.png)
1. Login Page
    - User will log-in on this page.
    - There are two input fields(id-input, password-input) and two buttons(login-button, signup-button).
    - When the user clicks the login-button after writing valid id and password, user will navigate to Main Page. If not, user will stay on this page.
    - When the user clicks the signup-button, user will navigate to Signup Page.
    - User who is not logged in will be redirected to this page.
2. Signup Page
    - User can sign up on this page.
    - There are four input fields(id-input, password-input, confirm-password-input, email-input) and one button(signup-button).
    - When the user clicks the signup-button after writing id, password, confirm-password, and email, user will navigate to Verification Page and a verification email will be sent to the written email.
3. Verification Page
    - There is only one button(return-button).
    - When the user clicks the return-button, user returns to the Login Page.
4. Main Page
    - User can see time table and friends list and can redirect to timetable management page and friends page and settings page.
    - There are two table(schedule, friends), three buttons(timetable-management-button, friend-button, personal-information-button).
    - In schedule table, it shows representative schedule. In friend table, it shows friends of user and each friend column has friend’s name and friend’s current status.
    - When the user clicks the timetable-management-button, user will navigate to timetable-management-page.
    - When the user clicks the friend-button, user will navigate to friend-page.
    - When the user clicks the personal-information-button, user will navigate to Personal Information Page.
5. Friend Page
    - User can see the list of friends and their timetable.
    - There are four buttons(timetable-management-button, friend-button, personal-information-button, friend-request-button).
    - timetable-management-button, friend-button, personal-information-button work as same as the Main Page.
    - If the user clicks friend-request-button, user will navigate to Friend Request Page.
6. Friend Request Page
    - User can search other users by id and send a friend request, and can see the list of friend list that user sent.
    - User can accept received friend request.
    - There is one button(back-button)
    - When user enters other’s id and clicks it, friend request is sent to that user.
    - When user click accept button, they both add each other as a friend.
    - When user click deny button, friend request that user received will be deleted.
    - When user click cancel button, friend request that user sent will be deleted.
7. Personal Information Page
    - User can change his/her personal information and password
    - There are five input fields(department-input, grade-input, current-password-input, password-input, confirm-password-input) and one button(change-button).
    - If the user inputs changed personal information and clicks change-button, user’s personal information is changed to a new one.
8. Timetable Management Page
    - User can create timetable, edit timetable, delete timetable, search courses, see my timetables.
    - There are one table(time-table), three list(time table selector, course selector, current courses), one input(course-search-input), one selector(semester selector), and six button(timetable-recommend-button, course-search-button, search-result-button, current-courses-button, delete-current-timetable-button, create-empty-timetable-button)
    - if the user inputs course information to course-search-input and clicks course-search-button, searched courses appear at course-selector list and when user clicks valid course, then the course inserted to current timetable.
    - if the user clicks timetable at time-table-selector, then time-table table change to clicked timetable.
    - if the user clicks current-courses-button, then user can see courses which are in timetables.
    - if the user clicks create-empty-timetable-button, then empty timetable created and shown on time-table table.
    - if the user clicks delete-current-timetable-button and timetable is more than two, then current timetable is deleted and shows next timetable. if representative timetable has deleted then next timetable becomes representative timetable.
    - if the user clicks course-search-button, then user can see searched courses.
    - if the user clicks timetable-recommend-button, then user navigate to Timetable Recommendation Page.
9. Timetable Recommendation Page
    - User can receive timetable recommendation by setting some information.
    - There are two pages which get information from users, and there is a page which make timetable for user
    - This page will get ‘time that user doesn’t want to have classes’, ‘minimum, maximum credits that user want to take’, ‘courses that user wants to take’, ‘course that user doesn’t want to take’.
    - After the user inputs required information, recommended timetables made by machine learning will be shown in this page.
    - User can save recommended timetables to his/her own timetable list.

#### Component
![](https://github.com/swsnu/swpp2019-team4/blob/master/image/Components%26Container.png)

### Action

### Reducer
* SessionReducer
    * manage l
* UserReducer
    * manages user’s account information
    * provides user logged-in information
    * provides logged-in user’s information
    * provides users’ list
* TimeTableReducer
    * manages user’s timetable information
    * provides logged-in user’s timetable list 
    * provides timetable’s information
    * provides course’s information
* FriendReducer
    * manages user’s friend information
    * provides logged-in user’s friend list
    * provides logged-in user’s request list
    * provides friends’ information


STATE, ACTION.TYPE + ACTION.SOMETHING => NEXT_STATE

### Backend API
|Model|API|GET|POST|PUT|DELETE|PATCH
|-----|---|---|----|---|------|-----|
|user|/signup|X|Create new user|X|X|X|
|user|/signin|X|Log-in ASSA and get user id|X|X|X|
|user|/signout|Log-out ASSA|X|X|X|X|
|user|/verify/:token|Verify and activate account|X|X|X|X|
|user|/user|Get a user information|X|Change personal user data|X|X|
|user_relationship|/user/friend|Get information of user's friends|X|X|X|X|
|user_relationship|/user/friend/:id|Get a friends detailed information|Accept a new friend|X|Delete a friend|X|
|user_relationship|/user/friend/request|Get request list|Accept a new request|X|Delete a request|X|
|user_time_preference|/pref/time|Get a user's time preference|X|Change user's time preference|X|X|
|user_course_preference|/pref/course|Get a user's course preference|X|Change user's course preference|X|X|
|timetable|/timetable|Get all of user's timetables|Create new timetable|X|X|X|
|timetable|/timetable/main|Get main timetable|X|Change main timetable|X|X|
|timetable|/timetable/:id|Get specific timetable|X|Change specific timetable|X|X|
|course|/course|Get courses that meet criteria|X|X|X|X|

## Implementation Plan

|Page|Feature|Difficulties|Time(days)|Sprints|Requirements|Assignee|
|--|-------|--|----------|-------|------------|--------|
|Login|Signing up ASSA|2|2|3|Find out how to verify email|김현수|
|Login|Log-in ASSA|2|1|2||정재윤|
|Login|Log-out ASSA|1|2|3,4,5||김영찬|
|Main|Show timetable and friend list|2|1|2,3||구준서|
|Timetable-management|Checking specific timetable|2|2|3|Requires DB of SNU courses|구준서|
|Timetable-management|Creating an empty timetable|2|2|3||김현수|
|Timetable-management|Deleting the timetable|1|1|3||정재윤|
|Timetable-management|Adding specific subjects to the timetable|1|2|3||김영찬, 김현수|
|Timetable-management|Set a timetable as main timetable|1|1|3||정재윤|
|Timetable-recommendation|Get timetable recommendations|3|4|5|Requires ML implementation|전부|
|Timetable-recommendation|Save recommended timetables|1|1|5||김영찬|
|Friend-request|Checking a friend request|1|1|4||김영찬|
|Friend-request|Sending a friend request|1|1|4||구준서|
|Friend-request|Accept a friend request|1|1|4||정재윤|
|Friend-request|Checking friend's status|1|1|4||김현수|
|CSS|Make view beautiful|1|12|3-5||전부|


## Testing Plan

### Unit testing
Every unit of frontend (action creator, reducer, component, container) will be tested with jest and enzyme. Backend Django part will be tested with Python unit testing tool. We will manage our code coverage above 70% in any case.

### Functional testing
Every APIs will be covered in functional testing. The tools for functional testing will be same with unit testing - frontend part will be tested with jest / enzyme, backend part will be tested with Python unit testing tool. Functional testing would be started when every implementation and unit testing is done. It will be done by following user stories written in our requirement and specification document. 

### Integration testing
We will use travis CI for integration test.