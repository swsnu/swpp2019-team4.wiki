## Document Revision History

## System Architecture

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