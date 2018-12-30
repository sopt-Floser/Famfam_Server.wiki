# Photo

## 사진첩 조회

| 메소드 | 경로                                                      | 설명        |
| ------ | --------------------------------------------------------- | ----------- |
| GET    | photos/users/{user_id}?offset={page_no}&limit={page_size} | 사진첩 조회 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```



### 응답 바디 

#### 사진첩 조회 성공

```json
{
    "status":200,
    "message": "사진첩 조회성공 ",
    "data":null
}
```

#### 댓글 등록 실패

```json
{
  "status":400,
  "message": "사진첩 조회 실패",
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



## 나의 사진첩 조회

| 메소드 | 경로                                      | 설명             |
| ------ | ----------------------------------------- | ---------------- |
| GET    | photos?offset={page_no}&limit={page_size} | 나의 사진첩 조회 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```



### 응답 바디 

#### 나의 사진첩 조회 성공

```json
{
    "status":200,
    "message": "나의 사진첩 조회 성공",
    "data":null
}
```

#### 나의 사진첩 조회 실패

```json
{
  "status":400,
  "message": "나의 사진첩 조회 실패",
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



