# Comment



## 댓글 조회

| 메소드 | 경로                            | 설명                       |
| ------ | ------------------------------- | -------------------------- |
| GET    | /comments/contents/{contentIdx} | 해당 게시글 모든 댓글 조회 |

##### Parameters

| 필드       | 타입 | 필수여부 | 설명             |
| ---------- | ---- | -------- | ---------------- |
| contentIdx | int  | Required | 게시글 고유 번호 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 모든 댓글 조회 성공

```json
{
    "status": 200,
    "message": "댓글 조회 성공",
    "data": [
        {
            "commentIdx": 1,
            "content": "댓글내용1",
            "createdDate": "2019-01-04T22:44:27",
            "contentIdx": 2,
            "userIdx": 1
        },
        {
            "commentIdx": 2,
            "content": "댓글내용2",
            "createdDate": "2019-01-04T22:45:53",
            "contentIdx": 2,
            "userIdx": 1
        }
    ]
}
```

#### 모든 댓글 조회 실패

```json
{
    "status": 400,
    "message": "댓글 조회 실패",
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





## 이번주 댓글 수 조회

| 메소드 | 경로                 | 설명                 |
| ------ | -------------------- | -------------------- |
| GET    | /comments/count/week | 이번 주 댓글 수 조회 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 이번주  댓글 수 조회 성공

```json
{
    "status": 200,
    "message": "댓글 조회 성공",
    "data": {
        "count": 1
    }
}
```

#### 이번주  댓글 수 조회 실패

```json
{
    "status": 400,
    "message": "댓글 조회 실패",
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





## 댓글 등록

| 메소드 | 경로                            | 설명      |
| ------ | ------------------------------- | --------- |
| POST   | /comments/contents/{contentIdx} | 댓글 등록 |

##### Parameters

| 필드       | 타입 | 필수여부 | 설명             |
| ---------- | ---- | -------- | ---------------- |
| contentIdx | int  | Required | 게시글 고유 번호 |



### 요청헤더

```http
Authorization: token
Content-Type :application/json
```

### 요청 바디 

```json
{
    "content": "내용"
}
```

##### Parameters

| 필드    | 타입   | 필수여부 | 설명 |
| ------- | ------ | -------- | ---- |
| content | String | Required | 내용 |



### 응답 바디 

#### 댓글 등록 성공

```json
{
    "status": 201,
    "message": "댓글 등록 성공",
    "data": null
}
```

#### 댓글 등록 실패

```json
{
    "status": 400,
    "message": "댓글 등록 실패",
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





## 댓글 수정

| 메소드 | 경로                   | 설명      |
| ------ | ---------------------- | --------- |
| PUT    | /comments/{commentIdx} | 댓글 수정 |

##### Parameters

| 필드       | 타입 | 필수여부 | 설명           |
| ---------- | ---- | -------- | -------------- |
| commentIdx | int  | Required | 댓글 고유 번호 |



### 요청헤더

```http
Authorization: token
Content-Type :application/json
```

### 요청 바디 

```json
{
    "content": "내용"
}
```

##### Parameters

| 필드    | 타입   | 필수여부 | 설명            |
| ------- | ------ | -------- | --------------- |
| content | String | Required | 수정 내용(전문) |



### 응답 바디 

#### 댓글 수정 성공

```json
{
    "status": 200,
    "message": "댓글 수정 성공",
    "data": null
}
```

#### 댓글 수정 실패

```json
{
    "status": 400,
    "message": "댓글 수정 실패",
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





## 댓글 삭제 

| 메소드 | 경로                   | 설명      |
| ------ | ---------------------- | --------- |
| DELTE  | /comments/{commentIdx} | 댓글 삭제 |

##### Parameters

| 필드       | 타입 | 필수여부 | 설명           |
| ---------- | ---- | -------- | -------------- |
| commentIdx | int  | Required | 댓글 고유 번호 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 댓글 삭제  성공

```json
{
    "status": 200,
    "message": "댓글 삭제 성공",
    "data": null
}
```

#### 댓글 삭제  실패

```json
{
    "status": 400,
    "message": "댓글 삭제 실패",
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
