# ASSA (Auto Scheduling & Sharing App)

## Project Abstract

A system that recommends optimal timetables can help many university students who struggle with making a timetable. The students can save some time because they only need to consider the small number of good timetables recommended by the system instead of considering a large number of combinations. The system can also provide a suitable combination that the user may not have thought of.

 A system that shares timetables also has some advantages, too. In the early stage of organizing your timetable, we can use the timetable shared by other students to build a better timetable. After constructing the timetable, we can use the timetable information of close friends to search for friends to have lunch with or find friends to play with.

 Therefore, we want to create a useful service that can recommend suitable timetables to users and can help users to share the timetable with others. Our timetable recommendation part will contain a user interface that allows users to construct their own timetable and a recommendation tool that makes optimal timetables that satisfies the user specification. Our timetable sharing part will allow you to manage your friends list, and keeps track of your friends' timetables and current status.

## Customer

시간표를 추천받고 만든 시간표를 동기들과 공유해서 모임을 가지고 싶은 대학생

시간표를 대략적으로 채워넣고 나머지 부분에서 추천받고 싶은 대학생이나, 완전히 새로운 시간표를 추천받고 싶은 대학생이 사용할 수 있다. 그리고 공강 시간에 같이 모임을 가지기 위해서 친구들의 상태를 바로바로 확인하려는 목적으로 사용할 수 있다. 

## Competitive Landscape

**SNUTT** is a timetable app that allows you to search for lectures at Seoul National University and add them to your timetable. The beauty of SNUTT is that you can search for the lessons you want and add them to the timetable and have a clear view of the finished timetable. In other words, the problem is that you have to create a timetable app but rely only on the lecture search function. The ASSA differentiated itself by recommending a timetable that suits them with information such as their preferred subject and time zone. In addition, SNUTT will make plans to use the completed timetable by sharing the timetable that does not exist with friends, checking the timetable of the shared friend, and summarizing whether the friend is currently taking a class in the friend window.

**Everytime** supports the university community and timetable services. Among the functions related to the timetable, there is a function of checking and registering lecture evaluation, creating and sharing a timetable. There is also a feature that allows you to combine timetables using the wizard function when creating a timetable. This function contains 1-10 subjects in each group and then selects one subject from each group to show the timetable of all possible cases. However, since the brute-force method is used, the number of groups and subjects that can be selected is limited, and it is difficult to find an optimal timetable according to the user's preference among numerous timetables. In contrast, ASSA can use ML to more efficiently find subjects and timetables that meet the user's preferences.


In **SNULife Class+**, you can see how many subjects people rated. People's grades give you an indirect recommendation of courses to determine which subjects will be included in the timetable. However, not all subjects are written, and they are very subjective because people have to write their own scores. Unlike Classroom +, ASSA is already scored for all subjects and provides timetables for each individual, with the best possible subjectivity.


## User Stories

* List of Features
  * 선호 스펙으로부터 시간표 생성
    * 선호 시간대 및 특징(학점 수, 주 n회 등) 설정
    * 과목의 선호도 (반드시 수강할 과목, 수강하지 않을 과목, 그 외) 설정
  * 친구 등록
  * 친구 리스트 및 현재 상태 확인
  * 친구 시간표 조회

---

> * Feature:[name]
>   * As a [kind of actor (who)]
>   * I want to [do some task (what)]
>   * So that [I can achieve some goal (why)]

* Feature: Build a timetable
  * As a SNU student
  * I want to fill the form and request a timetable
  * So that I can build a timetable for the next semester

* Feature: Check friend's schedule
  * As a SNU student
  * I want to check my friend's timetable
  * So that I can refer to my friend's schedule for my schedule making

* Feature: Check friend's status
  * As a SNU student
  * I want to check my friend's status from friend list
  * So that I can contact my friends

## User Interface Requirements

