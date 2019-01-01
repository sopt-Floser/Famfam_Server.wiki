# Content

## 모든 컨텐츠 조회

| 메소드 | 경로                                         | 설명             |
| ------ | -------------------------------------------- | ---------------- |
| GET    | /contents?offset={page_no}&limit={page_size} | 모든 컨텐츠 조회 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```

### 응답 바디 

#### 모든 컨텐츠 조회 성공

```json
{
    "status":200,
    "message": "모든 컨텐츠 조회 성공 ",
    "data":{[
            {
        "contentIdx":1,
        "content":"hello",
        "createdDate":"2018-12-31T00:00",
        "commentCount":3,
        "feelCount":3,
        "userIdx":1,
        "groupIdx":1
    },
            {
        "contentIdx":2,
        "content":"hello1",
        "createdDate":"2018-12-31T00:00",
        "commentCount":3,
        "feelCount":3,
        "userIdx":1,
        "groupIdx":1
    },
            {
        "contentIdx":3,
        "content":"hello2",
        "createdDate":"2018-12-31T00:00",
        "commentCount":3,
        "feelCount":3,
        "userIdx":1,
        "groupIdx":1
    }
            ]
    }
}
```

#### 모든 컨텐츠 조회 실패

```json
{
  "status":400,
  "message": "모든 컨텐츠 조회 실패",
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



## 해당 컨텐츠 조회

| 메소드 | 경로                   | 설명             |
| ------ | ---------------------- | ---------------- |
| GET    | /contents/{contentIdx} | 해당 컨텐츠 조회 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```

### 응답 바디 

#### 해당 컨텐츠 조회 성공

```json
{
    "status":200,
    "message": "해당 컨텐츠 조회 성공 성공 ",
    "data":{
        "contentIdx":1,
        "content":"hello",
        "createdDate":"2018-12-31T00:00",
        "commentCount":3,
        "feelCount":3,
        "userIdx":1,
        "groupIdx":1
    }
}
```

#### 해당 컨텐츠 조회 성공 실패

```json
{
  "status":400,
  "message": "해당 컨텐츠 조회 성공 실패",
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


## 이번주 컨텐츠  수 조회

| 메소드 | 경로                 | 설명                  |
| ------ | -------------------- | --------------------- |
| GET    | /contents/count/week | 이번주 컨텐츠 수 조회 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```

### 응답 바디 

#### 해당 컨텐츠 조회 성공

```json
{
    "status":200,
    "message": "컨텐츠 조회 성공 ",
    "data":{
        "count":1
    }
}
```

#### 해당 컨텐츠 조회 성공 실패

```json
{
  "status":400,
  "message": "컨텐츠 조회 실패",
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


## 해당 컨텐츠 작성

| 메소드 | 경로      | 설명             |
| ------ | --------- | ---------------- |
| POST   | /contents | 해당 컨텐츠 작성 |

### 요청헤더

```http
Content-Type :multipart/form
Authorization: token
```

### 요청 바디 

```json
{
    "groupIdx":1,
    "content":"내용",
    "photos":file
}
```



### 응답 바디 

#### 해당 컨텐츠 작성 성공

```json
{
    "status":201,
    "message": "해당 컨텐츠 작성 성공 ",
    "data":null
}
```

#### 해당 컨텐츠 작성 실패

```json
{
  "status":400,
  "message": "해당 컨텐츠 작성 실패",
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



## 해당 컨텐츠 수정

| 메소드 | 경로                   | 설명             |
| ------ | ---------------------- | ---------------- |
| PUT    | /contents/{contentIdx} | 해당 컨텐츠 수정 |

### 요청헤더

```http
Content-Type : multipart/form
Authorization: token
```

### 요청 바디 

```json
{
    "content":"내용"
}
```



### 응답 바디 

#### 해당 컨텐츠 수정 성공

```json
{
    "status":201,
    "message": "해당 컨텐츠 수정 성공 ",
    "data":null
}
```

#### 해당 컨텐츠 수정 실패

```json
{
  "status":400,
  "message": "해당 컨텐츠 수정 실패",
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



## 해당 컨텐츠 삭제

| 메소드 | 경로                   | 설명             |
| ------ | ---------------------- | ---------------- |
| DELTE  | /contents/{contentIdx} | 해당 컨텐츠 삭제 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```



### 응답 바디 

#### 해당 컨텐츠 삭제 성공

```json
{
    "status":200,
    "message": "해당 컨텐츠 삭제 성공 ",
    "data":null
}
```

#### 해당 컨텐츠 삭제 실패

```json
{
  "status":400,
  "message": "해당 컨텐츠 삭제 실패",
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



## 사진첩에서 게시글 조회

| 메소드 | 경로                        | 설명                   |
| ------ | --------------------------- | ---------------------- |
| GET    | /contents/photos/{photoIdx} | 사진첩에서 게시글 조회 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```



### 응답 바디 

#### 사진첩에서 게시글 조회 성공

```json
{
    "status":200,
    "message": "사진첩에서 게시글 조회 성공 ",
    "data":{
        "contentIdx":1,
        "content":"hello",
        "createdDate":"2018-12-31T00:00",
        "commentCount":3,
        "feelCount":3,
        "userIdx":1,
        "groupIdx":1
    }
}
```

#### 사진첩에서 게시글 조회 실패

```json
{
  "status":400,
  "message": "사진첩에서 게시글 조회 실패",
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