# Anniversary

## 기념일 전체 목록 조회

| 메소드 | 경로         | 설명                  |
| ------ | ------------ | --------------------- |
| GET    | /anniversary | 기념일 전체 목록 조회 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 기념일 전체 목록 조회 성공

```json
{
    "status":200,
    "message": "기념일 전체 목록 조회 성공",
    "data":null
}
```

#### 기념일 전체 목록 조회 실패

```json
{
  "status":400,
  "message": "기념일 전체 목록 조회 실패",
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



## 기념일 상세 조회

| 메소드 | 경로                          | 설명             |
| ------ | ----------------------------- | ---------------- |
| GET    | /anniversary/{anniversaryIdx} | 기념일 상세 조회 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 기념일 상세 조회 성공

```json
{
    "status":200,
    "message": "기념일 상세 조회 성공 ",
    "data":null
}
```

#### 기념일 상세 조회 실패

```json
{
  "status":400,
  "message": "기념일 상세 조회  실패",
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



## 기념일 추가

| 메소드 | 경로         | 설명        |
| ------ | ------------ | ----------- |
| POST   | /anniversary | 기념일 추가 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
    "groupIdx":1
    "type":0,
    "anniversaryName":"강아지생일",
    "date":12/31
}
```



### 응답 바디 

#### 기념일 추가 성공

```json
{
    "status":201,
    "message": "기념일 추가 성공 ",
    "data":null
}
```

#### 기념일 추가실패

```json
{
  "status":400,
  "message": "기념일 추가 실패",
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



## 기념일 삭제

| 메소드 | 경로                          | 설명        |
| ------ | ----------------------------- | ----------- |
| DELETE | /anniversary/{anniversaryIdx} | 기념일 삭제 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```



### 응답 바디 

#### 기념일 삭제 성공

```json
{
    "status":200,
    "message": "기념일 삭제 성공 ",
    "data":null
}
```

#### 기념일 추가실패

```json
{
  "status":400,
  "message": "기념일 삭제 실패",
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



