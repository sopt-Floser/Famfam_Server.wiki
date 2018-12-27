[TOC]

# FAMFAM URI



## User

| 메소드 | 경로    | 설명           |
| ------ | ------- | -------------- |
| GET    | /users  | 회원 정보 조회 |
| POST   | /users  | 회원가입       |
| POST   | /logout | 로그아웃 *     |
| PUT    | /users  | 회원 정보 수정 |
| DELETE | /users  | 회원 삭제      |



## 로그인

| 메소드 | 경로   | 설명   |
| ------ | ------ | ------ |
| POST   | /login | 로그인 |



## Group

| 메소드 | 경로               | 설명      |
| ------ | ------------------ | --------- |
| POST   | /groups            | 그룹 생성 |
| POST   | /groups/{gorupIdx} | 그룹 참여 |
| PUT    | /groups            | 그룹 수정 |
| DELTE  | /gorups            | 그룹 삭제 |



## Content

| 메소드 | 경로                                         | 설명                   |
| ------ | -------------------------------------------- | ---------------------- |
| GET    | /contents?offset={page_no}&limit={page_size} | 모든 컨텐츠 조회       |
| GET    | /contents/{contentIdx}                       | 해당 컨텐츠 조회       |
| POST   | /contents                                    | 해당 컨텐츠 작성       |
| PUT    | /contents/{contentIdx}                       | 해당 컨텐츠 수정       |
| DELTE  | /contents/{contentIdx}                       | 해당 컨텐츠 삭제       |
| GET    | /contents/photos/{photoIdx}                  | 사진첩에서 게시글 조회 |



## Comment

| 메소드 | 경로                            | 설명          |
| ------ | ------------------------------- | ------------- |
| GET    | /comments/contents/{contentIdx} | 모든 댓글조회 |
| POST   | /comments/contents/{contentIdx} | 댓글 등록     |
| PUT    | /comments/{commentIdx}          | 댓글 수정     |
| DELTE  | /comments/{commentIdx}          | 댓글 삭제     |



## Photo

| 메소드 | 경로                                                      | 설명             |
| ------ | --------------------------------------------------------- | ---------------- |
| GET    | photos/users/{user_id}?offset={page_no}&limit={page_size} | 사진첩 조회      |
| GET    | photos?offset={page_no}&limit={page_size}                 | 나의 사진첩 조회 |



## Feel

| 메소드 | 경로                               | 설명      |
| ------ | ---------------------------------- | --------- |
| POST   | /feel/{type}/contents/{contentIdx} | 감정 표현 |



## Calendar

| 메소드 | 경로                                            | 설명                                  |
| ------ | ----------------------------------------------- | ------------------------------------- |
| GET    | /calendar?year={year}&month={month}             | 월별 일정 조회                        |
| GET    | /calendar?year={year}&month={month}&date={date} | 하루의 일정 목록 조회                 |
| POST   | /calendar/{type}                                | 개인/가족 일정 추가 (type값으로 구분) |
| PUT    | /calendar/individual/{individualCalendarIdx}    | 개인 일정 수정                        |
| DELETE | /calendar/individual/{individualCalendarIdx}    | 개인 일정 삭제                        |
| PUT    | /calendar/family/{familyCalendarIdx}            | 가족 일정 수정                        |
| DELETE | /calendar/family/{familyCalendarIdx}            | 가족 일정 삭제                        |



## Anniversary

| 메소드 | 경로                          | 설명                  |
| ------ | ----------------------------- | --------------------- |
| GET    | /anniversary                  | 기념일 전체 목록 조회 |
| GET    | /anniversary/{anniversaryIdx} | 기념일 상세 조회      |
| POST   | /anniversary                  | 기념일 추가           |
| PUT    | /anniversary/{anniversaryIdx} | 기념일 수정           |
| DELETE | /anniversary/{anniversaryIdx} | 기념일 삭제           |
