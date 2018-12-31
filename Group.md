# Group 

## 그룹 생성

| 메소드 | 경로    | 설명      |
| ------ | ------- | --------- |
| POST   | /groups | 그룹 생성 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```



### 응답 바디 

#### 그룹 생성 성공

```json
{
    "status":201,
    "message": "그룹 생성 성공 ",
    "data":null
}
```

#### 그룹 생성 실패

```json
{
  "status":400,
  "message": "그룹 생성 실패",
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

```json
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



## 그룹 참여

| 메소드 | 경로               | 설명      |
| ------ | ------------------ | --------- |
| POST   | /groups/{groupIdx} | 그룹 참여 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```

### 요청 바디 

```json
{
    "code":12345
}
```



### 응답 바디 

#### 그룹 참여 성공

```json
{
    "status":200,
    "message": "그룹 참여 성공 ",
    "data":null
}
```

####  그룹 참여 실패

```json
{
  "status":400,
  "message": "그룹 참여 실패",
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

```json
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



## 그룹 수정

| 메소드 | 경로    | 설명      |
| ------ | ------- | --------- |
| PUT    | /groups | 그룹 수정 |

### 요청헤더

```http
Content-Type : multipart/form-data
Authorization: token
```

### 요청 바디 

```json
{
    "homePhoto":file
}
```



### 응답 바디 

#### 그룹 수정 성공

```json
{
    "status":201,
    "message": "그룹 수정 성공 ",
    "data":null
}
```

#### 그룹 수정 실패

```json
{
  "status":400,
  "message": "그룹 수정 실패",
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

```json
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```



## 그룹 삭제

| 메소드 | 경로               | 설명      |
| ------ | ------------------ | --------- |
| DELETE | /groups/{groupIdx} | 그룹 삭제 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```



### 응답 바디 

#### 그룹 삭제 성공

```json
{
    "status":200,
    "message": "그룹 삭제 성공 ",
    "data":null
}
```

#### 그룹 삭제 실패

```json
{
  "status":400,
  "message": "그룹 삭제 실패",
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

```json
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```


## 그룹 초대 코드

| 메소드 | 경로    | 설명           |
| ------ | ------- | -------------- |
| GET    | /groups | 그룹 초대 코드 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```



### 응답 바디 

#### 그룹 초대 코드 생성 성공

```json
{
    "status":201,
    "message": "그룹 삭제 성공 ",
    "data":{
        "code":"123412341234",
        "groupIdx":1,
        "created":"2018-12-31T12:12:12.12",
        "expired":"2018-12-31T12:22:12.12"
    }
}
```

#### 그룹 삭제 실패

```json
{
  "status":400,
  "message": "그룹 초대 코드 생성 실패",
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

```json
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```
