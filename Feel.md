# Feel

## 감정표현 조회 

| 메소드 | 경로                        | 설명           |
| ------ | --------------------------- | -------------- |
| GET    | /feel/contents/{contentIdx} | 감정 표현 조회 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```



### 응답 바디 

#### 감정 표현  조회 성공

```json
{
    "status":200,
    "message": "감정 표현 조회 성공 ",
    "data":{
        "types":[1, 2, 3],
        "firstUserName":"김팸팸",
        "feelCount":3
    }
}
```

#### 감정 표현 조회 실패

```json
{
  "status":400,
  "message": "감정 표현 조회 실패",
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

## 이번주 감정표현 수 조회 

| 메소드 | 경로                        | 설명           |
| ------ | --------------------------- | -------------- |
| GET    | /feel/count/week | 이번주 감정표현 수 조회 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```



### 응답 바디 

#### 이번주 감정표현 수  성공

```json
{
    "status":200,
    "message": "감정 표현 성공 ",
    "data":{
    	"count":1
    }
}
```

#### 이번주 감정표현 수  실패

```json
{
  "status":400,
  "message": "감정 표현 실패",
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

## 감정표현 추가

| 메소드 | 경로                               | 설명           |
| ------ | ---------------------------------- | -------------- |
| POST   | /feel/{type}/contents/{contentIdx} | 감정 표현 추가 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```
### 요청 바디 

```json
{
    
}
```



### 응답 바디 

#### 감정 표현  성공

```json
{
    "status":201,
    "message": "감정 표현 추가 성공 ",
    "data":null
}
```

#### 감정 표현  실패

```json
{
  "status":400,
  "message": "감정 표현 추가 실패",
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



## 감정표현 삭제

| 메소드 | 경로            | 설명           |
| ------ | --------------- | -------------- |
| DELETE | /feel/{feelIdx} | 감정 표현 삭제 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```



### 응답 바디 

#### 감정 표현  성공

```json
{
    "status":200,
    "message": "감정 표현 삭제 성공 ",
    "data":null
}
```

#### 감정 표현  실패

```json
{
  "status":400,
  "message": "감정 표현 삭제 실패",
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
