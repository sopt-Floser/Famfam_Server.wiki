# Calendar

## 월별 일정 조회

| 메소드 | 경로                      | 설명           |
| ------ | ------------------------- | -------------- |
| GET    | /calendar/month/{dateStr} | 월별 일정 조회 |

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
                "content": "막내님의 생일",
                "date": "2018-12-09T00:00:00",
                "anniversaryType": 1,
                "groupIdx": 1
            }
        ]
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



## 일별 일정 조회

| 메소드 | 경로                       | 설명           |
| ------ | -------------------------- | -------------- |
| GET    | /calendar/oneday/{dateStr} | 일별 일정 조회 |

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

| 메소드 | 경로                     | 설명                                          |
| ------ | ------------------------ | --------------------------------------------- |
| POST   | /calendar/{calendarType} | 개인/가족 일정 추가 (calendarType값으로 구분) |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
	"startDate": "2018-12-31T00:00",
	"endDate": "2019-01-01T00:00",
	"content": "새해복 많이 받으세요.",
	"returningTime": 2,
	"dinner": 1
}
```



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

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
	"startDate": "2018-12-31T00:00",
	"endDate": "2019-01-01T00:00",
	"content": "새해복 많이 받으세요.",
	"returningTime": 2,
	"dinner": 1
}
```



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