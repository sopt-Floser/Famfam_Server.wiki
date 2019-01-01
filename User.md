# User

## 회원 가입 

| 메소드 | 경로   | 설명      |
| ------ | ------ | --------- |
| POST   | /users | 회원 가입 |

### 요청헤더

```http
Content-Type : application/json
```

### 요청 바디 

```json
{
    "userName":"sj",
    "userId":"tnwjddl1258",
    "userPw":"rnrn45",
    "userPhone":"01062975008",
    "birthday":"1995-05-31T00:00",
    "sexType":0
}
```



### 응답 바디

#### 회원 가입 성공

```json
{
  "status":201,
  "message": "회원 가입 성공",
  "data":null
}
```

#### 회원 가입 실패

```json
{
  "status":400,
  "message": "아이디 중복",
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



## 로그인

| 메소드 | 경로   | 설명   |
| ------ | ------ | ------ |
| POST   | /login | 로그인 |

### 요청헤더

```http
Content-Type : application/json
```

### 요청 바디 

```json
{
    "userId": "tnwjddl1258",
    "userPw":"rnrn45"
}
```



### 응답 바디 

#### 로그인 성공

```json
{
     "status": 200,
    "message": "로그인 성공",
    "data": {
        "token": 			"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJGQU1GQU0iLCJ1c2VyX2lkeCI6Mn0.QkVY44N7FqZPWFZ5Ovoj3Qc3c8bmPB8HFJfCTlM1-SA"
    }
}
```

#### 로그인 실패

```json
{
    "timestamp": "2018-12-31T17:05:05.247+0000",
    "status": 415,
    "error": "Unsupported Media Type",
    "message": "Content type 'application/x-www-form-urlencoded;charset=UTF-8' not supported",
    "path": "/login"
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

```
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```





## 회원 조회 

| 메소드 | 경로   | 설명           |
| ------ | ------ | -------------- |
| GET    | /users | 회원 정보 조회 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```

### 응답 바디 

#### 회원 조회(자기 자신이 조회 했을 경우)

```json
{
    "status":200,
    "message": "회원 정보 조회 성공 ",
    "data":{
        "u_id": 2,
        "u_name": "sj",
        "u_phone":"01062975008",
        "u_birthday":"1995-05-31T00:00",
        "u_status":"Hi",
        "u_profile": "",
        "u_back":"",
        "auth": true

    }
}
```

#### 회원 조회 실패

```json
{
  "status":401,
  "message": "인증실패",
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



## 회원정보 수정

| 메소드 | 경로             | 설명           |
| ------ | ---------------- | -------------- |
| PUT    | /users/{userIdx} | 회원 정보 수정 |



### 요청헤더

```http
Content-type: multipart/form
Authorization: token
```

### 요청 바디 

- 요청하지 않은 값은 자동으로 이전 값으로 반영 

```json
{
    "userName":"ksj",
    "birthday":1995-05-31T00:00,
    "userPhone":"01062975008",
    "sextype":0,
    "statusMessage":"Hi",
    "profilePhoto":file,
    "backPhoto":file  
    
}
```

### 응답 바디

#### 회원 정보 수정 성공

```json
{
  "status":200,
  "message": "회원 정보 수정 성공",
    "data": {
        "u_id": 2,
        "u_name": "ksj",
        "u_phone":"01062975008",
        "u_birthday":"1995-05-31T00:00",
       	"u_status":"Hi",
        "u_profile": "",
        "u_back":""
        "auth": true
    }
}
```

#### 회원 정보 수정 실패

```json
{
  "status":400,
  "message": "회원 정보 수정 실패",
  "data": null
}
```

#### 인증 실패

```json
{
  "status":401,
  "message": "인증 실패",
  "data": null
}
```

#### DB에러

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



## 회원 탈퇴

| 메소드 | 경로             | 설명      |
| ------ | ---------------- | --------- |
| DELETE | /users/{userIdx} | 회원 탈퇴 |



### 요청헤더

```http
Content-type: application/json
Authorization: token
```

### 응답 바디 

#### 회원 탈퇴 성공

```json
{
    "status": 204,
    "message": "회원 탈퇴 성공",
    "data": null
}
```

#### 회원 조회 실패 

```json
{
    "status": 404,
    "message": "회원을 찾을 수 없습니다.",
    "data": null
}
```

#### 인증 실패

```json
{
  "status":401,
  "message": "인증 실패",
  "data": null
}
```

#### DB에러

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