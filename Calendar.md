# Calendar

## 월별 일정 조회

| 메소드 | 경로                                | 설명           |
| ------ | ----------------------------------- | -------------- |
| GET    | /calendar?year={year}&month={month} | 월별 일정 조회 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 월별 일정 조회 성공

```json
{
    "status":200,
    "message": "월별 일정 조회 성공",
    "data":null
}
```

#### 해당 컨텐츠 작성 실패

```json
{
  "status":400,
  "message": "월별 일정 조회 실패",
  "data": null
}
```

#### DB 에러

```json
{
  "status":600,
  "message": "데이터베이스 에러",
  "data": null
}
```

#### INTERNAL SERVER ERROR

```
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



## 하루의 일정 목록 조회

| 메소드 | 경로                                            | 설명                  |
| ------ | ----------------------------------------------- | --------------------- |
| GET    | /calendar?year={year}&month={month}&date={date} | 하루의 일정 목록 조회 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 하루의 일정 목록 조회 성공

```json
{
    "status":200,
    "message": "하루의 일정 목록 조회 성공 ",
    "data":null
}
```

#### 하루의 일정 목록 조회 실패

```json
{
  "status":400,
  "message": "하루의 일정 목록 조회 실패",
  "data": null
}
```

#### DB 에러

```json
{
  "status":600,
  "message": "데이터베이스 에러",
  "data": null
}
```

#### INTERNAL SERVER ERROR

```
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



## 개인/ 가족 일정 추가

| 메소드 | 경로             | 설명                                  |
| ------ | ---------------- | ------------------------------------- |
| POST   | /calendar/{type} | 개인/가족 일정 추가 (type값으로 구분) |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
    "startDate":12/31,
    "endDate":1/1,
    "content":"내용",
    "returningTime":"10:30",
    "dinner":0
}
```



### 응답 바디 

#### 일정 추가 성공

```json
{
    "status":201,
    "message": "일정 추가 성공 ",
    "data":null
}
```

#### 일정 추가 실패

```json
{
  "status":400,
  "message": "일정 추가 실패",
  "data": null
}
```

#### DB 에러

```json
{
  "status":600,
  "message": "데이터베이스 에러",
  "data": null
}
```

#### INTERNAL SERVER ERROR

```
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



## 개인 일정 수정

| 메소드 | 경로                                         | 설명           |
| ------ | -------------------------------------------- | -------------- |
| PUT    | /calendar/individual/{individualCalendarIdx} | 개인 일정 수정 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
    "startDate":12/31,
    "endDate":1/1,
    "content":"내용",
    "returningTime":"10:30",
    "dinner":0
}
```



### 응답 바디 

#### 개인 일정 수정 성공

```json
{
    "status":201,
    "message": "개인 일정 수정 성공 ",
    "data":null
}
```

#### 개인 일정 수정 실패

```json
{
  "status":400,
  "message": "개인 일정 수정 실패",
  "data": null
}
```

#### DB 에러

```json
{
  "status":600,
  "message": "데이터베이스 에러",
  "data": null
}
```

#### INTERNAL SERVER ERROR

```
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



## 개인 일정 삭제 

| 메소드 | 경로                                         | 설명           |
| ------ | -------------------------------------------- | -------------- |
| DELETE | /calendar/individual/{individualCalendarIdx} | 개인 일정 삭제 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 개인 일정 삭제 성공

```json
{
    "status":200,
    "message": "개인 일정 삭제 성공 ",
    "data":null
}
```

#### 개인 일정 삭제 실패

```json
{
  "status":400,
  "message": "개인 일정 삭제 실패",
  "data": null
}
```

#### DB 에러

```json
{
  "status":600,
  "message": "데이터베이스 에러",
  "data": null
}
```

#### INTERNAL SERVER ERROR

```
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



## 가족 일정 수정

| 메소드 | 경로                                 | 설명           |
| ------ | ------------------------------------ | -------------- |
| PUT    | /calendar/family/{familyCalendarIdx} | 가족 일정 수정 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
    "startDate":12/31,
    "endDate":1/1,
    "content":"내용"
}
```



### 응답 바디 

#### 가족 일정 수정 성공

```json
{
    "status":201,
    "message": "가족 일정 수정 성공 ",
    "data":null
}
```

#### 가족 일정 수정 실패

```json
{
  "status":400,
  "message": "가족 일정 수정 실패",
  "data": null
}
```

#### DB 에러

```json
{
  "status":600,
  "message": "데이터베이스 에러",
  "data": null
}
```

#### INTERNAL SERVER ERROR

```
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



| 메소드 | 경로                                 | 설명           |
| ------ | ------------------------------------ | -------------- |
| DELETE | /calendar/family/{familyCalendarIdx} | 가족 일정 삭제 |



## 가족 일정 삭제 

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 가족 일정 삭제 성공

```json
{
    "status":200,
    "message": "가족 일정 삭제 성공 ",
    "data":null
}
```

#### 가족 일정 삭제  실패

```json
{
  "status":400,
  "message": "가족 일정 삭제 실패",
  "data": null
}
```

#### DB 에러

```json
{
  "status":600,
  "message": "데이터베이스 에러",
  "data": null
}
```

#### INTERNAL SERVER ERROR

```
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```

