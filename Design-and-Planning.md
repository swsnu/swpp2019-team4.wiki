## Document Revision History

## System Architecture
### Model
### View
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
    - There are many pages which get information from users, and there is a page which make timetable for user.
    - 아 쓸거 겁내 많아서 못 쓰겠다 그리고 대표설정 어디서 하지.
    - \(‘∇’\) (/’∇’)/(둠칫둠칫)


## Design Details

[STORE]

* 유저
  * ID
  * Password (Hash)
  * Email
  * 이름
  * 학년
  * 학과
  * 대표 시간표 ID
  * 시간표 ID list
  * 친구 (유저 ID list)
  * 친구 요청 보낸 유저 (유저 ID list)
  * 친구 요청 받은 유저 (유저 ID list)
  * 로그인 여부
  * 이메일 인증 여부

  /* recommendation */
  * 선호 과목 (강의 ID list)
  * 불호 과목 (강의 ID list)
  * 선호 시간 list
  * 수업 일수
  * 최소 학점
  * 최대 학점

* 시간표
  * ID
  * 학기
  * 시간표 이름
  * 강의 (강의 ID list)

* 강의
  * ID
  * 학기
  * 강의명
  * 교수
  * 색상
  * 시간 list
  * 학점
  * 분류
  * 강좌번호
  * 분반번호
  * 비고

* 강의 검색 결과 (management page) (강의 ID list)
* 강의 검색 결과 (recommendation page) (강의 ID list)

* 시간표 제작(추천) 결과 (시간표 ID list)

[ACTION]

[API]

/user
/api/

[VIEW]

UI / UX 이용하기

[DISPATCHER]

STATE, ACTION.TYPE + ACTION.SOMETHING => NEXT_STATE

## Implementation Plan

## Testing Plan