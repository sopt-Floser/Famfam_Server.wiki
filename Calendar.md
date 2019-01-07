# Calendar

## 월별 일정 조회

| 메소드 | 경로                      | 설명           |
| ------ | ------------------------- | -------------- |
| GET    | /calendar/month/{dateStr} | 월별 일정 조회 |

##### Parameters

| 필드    | 타입   | 필수여부 | 설명                            |
| ------- | ------ | -------- | ------------------------------- |
| dateStr | String | Required | 일정 날짜<br />YYYY-MM-01T00:00 |



### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 월별 일정 조회 성공

```json
{
    "status": 200,
    "message": "일정 조회 성공",
    "data": {
        "individual": [
            {
                "calendarIdx": 1,
                "startDate": "2018-12-29T00:00:00",
                "endDate": "2018-12-29T00:00:00",
                "allDate": "[2018-12-29T00:00]",
                "content": "개인 일정 Test",
                "returningTime": 1,
                "dinner": 1,
                "userIdx": 1
            }
        ],
        "family": [
            {
                "calendarIdx": 1,
                "startDate": "2018-12-29T00:00:00",
                "endDate": "2019-01-04T00:00:00",
                "allDate": "[2018-12-29T00:00, 2018-12-30T00:00, 2018-12-31T00:00, 2019-01-01T00:00, 2019-01-02T00:00, 2019-01-03T00:00, 2019-01-04T00:00]",
                "content": "가족 일정 Test",
                "userIdx": 1
            }
        ],
        "anniversary": [
            {
                "anniversaryIdx": 1,
                "content": "막내 생일",
                "date": "2018-12-09T00:00:00",
                "anniversaryType": 0,
                "groupIdx": 1
            }
        ]
    }
}
```

##### Parameters

| 필드            | 타입          | 필수여부 | 설명                                                         |
| --------------- | ------------- | -------- | ------------------------------------------------------------ |
| calendarIdx     | Int           | Required | 개인/가족 캘린더 고유 번호                                   |
| startDate       | LocalDateTime | Required | 개인/가족 일정 시작일                                        |
| endDate         | LocalDateTime | Required | 개인/가족 일정 종료일                                        |
| allDate         | String        | Required | 개인/가족 일정 모든 날짜                                     |
| content         | String        | Required | 개인/가족 일정, 기념일 내용                                  |
| returningTime   | Int           | Optional | 개인 일정 귀가 시간<br />10시 이전 1 / 10시~12시 2 / <br />12시 이후 3 / 미설정 0 |
| dinner          | Int           | Optional | 개인 일정 저녁 식사 여부<br />함께 식사 1 / 따로 식사 2 / 미설정 0 |
| userIdx         | Int           | Required | 개인/가족 일정 회원 고유번호                                 |
| anniversaryIdx  | Int           | Required | 기념일 고유 번호                                             |
| date            | LocalDateTime | Required | 기념일 날짜                                                  |
| anniversaryType | Int           | Required | 기념일 타입<br />기본정보 생일 0 / 추가 생일 1 / <br />결혼기념일 2 / 기타  3 |
| groupIdx        | Int           | Required | 그룹 고유 번호                                               |

#### DB 에러

```json
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```



## 일별 일정 조회

| 메소드 | 경로                       | 설명           |
| ------ | -------------------------- | -------------- |
| GET    | /calendar/oneday/{dateStr} | 일별 일정 조회 |

##### Parameters

| 필드    | 타입   | 필수여부 | 설명                            |
| ------- | ------ | -------- | ------------------------------- |
| dateStr | String | Required | 일정 날짜<br />YYYY-MM-DDT00:00 |



### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 일별 일정 조회 성공

```json
{
    "status": 200,
    "message": "일정 조회 성공",
    "data": {
        "individual": [],
        "family": [
            {
                "calendarIdx": 1,
                "startDate": "2018-12-29T00:00:00",
                "endDate": "2019-01-04T00:00:00",
                "allDate": "[2018-12-29T00:00, 2018-12-30T00:00, 2018-12-31T00:00, 2019-01-01T00:00, 2019-01-02T00:00, 2019-01-03T00:00, 2019-01-04T00:00]",
                "content": "가족 일정 Test",
                "userIdx": 1
            }
        ],
        "anniversary": []
    }
}
```

#### DB 에러

```json
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```



## 일정 검색

| 메소드 | 경로             | 설명      |
| ------ | ---------------- | --------- |
| GET    | /calendar/search | 일정 검색 |



### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
	"content": "Test"
}
```

##### Parameters

| 필드    | 타입   | 필수여부 | 설명                        |
| ------- | ------ | -------- | --------------------------- |
| content | String | Required | 개인/가족 일정, 기념일 내용 |



### 응답 바디 

#### 일정 검색 성공

```json
{
    "status": 200,
    "message": "일정 검색 성공",
    "data": {
        "individual": [
            {
                "calendarIdx": 1,
                "startDate": "2018-12-29T00:00:00",
                "endDate": "2018-12-29T00:00:00",
                "allDate": "[2018-12-29T00:00]",
                "content": "개인 일정 Test",
                "returningTime": 1,
                "dinner": 1,
                "userIdx": 1
            }
        ],
        "family": [
            {
                "calendarIdx": 1,
                "startDate": "2018-12-29T00:00:00",
                "endDate": "2019-01-04T00:00:00",
                "allDate": "[2018-12-29T00:00, 2018-12-30T00:00, 2018-12-31T00:00, 2019-01-01T00:00, 2019-01-02T00:00, 2019-01-03T00:00, 2019-01-04T00:00]",
                "content": "가족 일정 Test",
                "userIdx": 1
            }
        ],
        "anniversary": []
    }
}
```

#### DB 에러

```json
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```



## 개인/ 가족 일정 추가

| 메소드 | 경로                     | 설명                |
| ------ | ------------------------ | ------------------- |
| POST   | /calendar/{calendarType} | 개인/가족 일정 추가 |

##### Parameters

| 필드         | 타입 | 필수여부 | 설명                             |
| ------------ | ---- | -------- | -------------------------------- |
| calendarType | Int  | Required | 캘린더 타입<br />개인 1 / 가족 2 |



### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

- 가족 일정의 경우 returningTime, dinner 생략

```json
{
	"startDate": "2018-12-31T00:00",
	"endDate": "2019-01-01T00:00",
	"content": "새해복 많이 받으세요.",
	"returningTime": 2,
	"dinner": 1
}
```

##### Parameters

| 필드          | 타입   | 필수여부 | 설명                                                         |
| ------------- | ------ | -------- | ------------------------------------------------------------ |
| startDate     | String | Required | 개인/가족 일정 시작일                                        |
| endDate       | String | Required | 개인/가족 일정 종료일                                        |
| content       | String | Required | 개인/가족 일정 내용                                          |
| returningTime | Int    | Optional | 개인 일정 귀가 시간<br />10시 이전 1 / 10시~12시 2 / <br />12시 이후 3 / 미설정 0 |
| dinner        | Int    | Optional | 개인 일정 저녁 식사 여부<br />함께 식사 1 / 따로 식사 2 / 미설정 0 |



### 응답 바디 

#### 일정 추가 성공

```json
{
    "status": 200,
    "message": "일정 추가 성공",
    "data": null
}
```

#### 잘못된 일정 타입

```json
{
    "status": 404,
    "message": "잘못된 일정 타입입니다.",
    "data": null
}
```

#### 유효하지 않은 회원의 접근

```json
{
    "status": 404,
    "message": "회원을 찾을 수 없습니다.",
    "data": null
}
```

#### DB 에러

```json
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```



## 개인/가족 일정 수정

| 메소드 | 경로                                   | 설명                |
| ------ | -------------------------------------- | ------------------- |
| PUT    | /calendar/{calendarType}/{calendarIdx} | 개인/가족 일정 수정 |

##### Parameters

| 필드         | 타입 | 필수여부 | 설명                             |
| ------------ | ---- | -------- | -------------------------------- |
| calendarType | Int  | Required | 캘린더 타입<br />개인 1 / 가족 2 |
| calendarIdx  | Int  | Required | 개인/가족 캘린더 고유 번호       |



### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

- 가족 일정의 경우 returningTime, dinner 생략
- 요청하지 않은 값은 자동으로 이전 값으로 반영

```json
{
	"startDate": "2018-12-31T00:00",
	"endDate": "2019-01-01T00:00",
	"content": "새해복 많이 받으세요.",
	"returningTime": 2,
	"dinner": 1
}
```

##### Parameters

| 필드          | 타입   | 필수여부 | 설명                                                         |
| ------------- | ------ | -------- | ------------------------------------------------------------ |
| startDate     | String | Required | 개인/가족 일정 시작일                                        |
| endDate       | String | Required | 개인/가족 일정 종료일                                        |
| content       | String | Required | 개인/가족 일정 내용                                          |
| returningTime | Int    | Optional | 개인 일정 귀가 시간<br />10시 이전 1 / 10시~12시 2 / <br />12시 이후 3 / 미설정 0 |
| dinner        | Int    | Optional | 개인 일정 저녁 식사 여부<br />함께 식사 1 / 따로 식사 2 / 미설정 0 |



### 응답 바디 

#### 일정 수정 성공

```json
{
    "status": 200,
    "message": "일정 수정 성공",
    "data": null
}
```

#### 잘못된 일정 타입

```json
{
    "status": 404,
    "message": "잘못된 일정 타입입니다.",
    "data": null
}
```

#### 존재하지 않는 일정

```json
{
    "status": 404,
    "message": "일정을 찾을 수 없습니다.",
    "data": null
}
```

#### DB 에러

```json
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```



## 개인/가족 일정 삭제 

| 메소드 | 경로                                   | 설명                |
| ------ | -------------------------------------- | ------------------- |
| DELETE | /calendar/{calendarType}/{calendarIdx} | 개인/가족 일정 삭제 |

##### Parameters

| 필드         | 타입 | 필수여부 | 설명                             |
| ------------ | ---- | -------- | -------------------------------- |
| calendarType | Int  | Required | 캘린더 타입<br />개인 1 / 가족 2 |
| calendarIdx  | Int  | Required | 개인/가족 캘린더 고유 번호       |



### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 일정 삭제 성공

```json
{
    "status": 200,
    "message": "일정 삭제 성공",
    "data": null
}
```

#### 잘못된 일정 타입

```json
{
    "status": 404,
    "message": "잘못된 일정 타입입니다.",
    "data": null
}
```

#### 존재하지 않는 일정

```json
{
    "status": 404,
    "message": "일정을 찾을 수 없습니다.",
    "data": null
}
```

#### DB 에러

```json
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```