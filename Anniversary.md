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
    "status": 200,
    "message": "기념일 조회 성공",
    "data": [
        {
            "anniversaryIdx": 1,
            "content": "지은님의 생일",
            "date": "1996-09-09T00:00:00",
            "anniversaryType": 1,
            "groupIdx": 2
        },
        {
            "anniversaryIdx": 2,
            "content": "늦둥이님의 생일",
            "date": "2018-12-09T00:00:00",
            "anniversaryType": 1,
            "groupIdx": 2
        }
    ]
}
```

#### 유효하지 않은 회원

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



## 기념일 추가

| 메소드 | 경로                           | 설명        |
| ------ | ------------------------------ | ----------- |
| POST   | /anniversary/{anniversaryType} | 기념일 추가 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
    "content": "댕댕이 생일",
    "dateStr": "2015-09-01T00:00:00"
}
```



### 응답 바디 

#### 기념일 추가 성공

```json
{
    "status": 200,
    "message": "기념일 추가 성공",
    "data": null
}
```

#### 잘못된 기념일 타입

```json
{
    "status": 404,
    "message": "잘못된 기념일 타입입니다.",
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



## 기념일 수정

| 메소드 | 경로                          | 설명        |
| ------ | ----------------------------- | ----------- |
| PUT    | /anniversary/{anniversaryIdx} | 기념일 수정 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
    "dateStr": "2017-09-01T00:00:00"
}
```



### 응답 바디 

#### 기념일 수정 성공

```json
{
    "status": 200,
    "message": "기념일 수정 성공",
    "data": null
}
```

#### 잘못된 기념일 타입

```json
{
    "status": 404,
    "message": "잘못된 기념일 타입입니다.",
    "data": null
}
```

#### 존재하지 않는 기념일

```json
{
    "status": 404,
    "message": "기념일을 찾을 수 없습니다.",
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



## 기념일 삭제

| 메소드 | 경로         | 설명        |
| ------ | ------------ | ----------- |
| DELETE | /anniversary | 기념일 삭제 |

### 요청헤더

```http
Content-Type :application/json 
Authorization: token
```

### 요청 바디

```json
{
	"anniversaryIdx": [8, 12, 15]
}
```



### 응답 바디 

#### 기념일 삭제 성공

```json
{
    "status": 200,
    "message": "기념일 삭제 성공",
    "data": null
}
```

#### 잘못된 기념일 타입

```json
{
    "status": 404,
    "message": "잘못된 기념일 타입입니다.",
    "data": null
}
```

#### 존재하지 않는 기념일

```json
{
    "status": 404,
    "message": "기념일을 찾을 수 없습니다.",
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