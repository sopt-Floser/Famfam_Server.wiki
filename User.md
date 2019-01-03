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
    "userName":"sujung",
    "userId":"tnwjddl",
    "userPw":"rnrn45",
    "userPhone":"01062975008",
    "birthday":1995-05-31T00:00,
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
    "userId": "tnwjddl",
    "userPw":""rnrn45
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
    "status": 400,
    "message": "로그인 실패",
    "data":null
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



## 자동 로그인

| 메소드 | 경로   | 설명        |
| ------ | ------ | ----------- |
| POST   | /login | 자동 로그인 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```



### 응답 바디 

#### 로그인 성공

```json
{
     "status": 200,
    "message": "로그인 성공",
    "data": {
        "token": 			"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJGQU1GQU0iLCJ1c2VyX2lkeCI6M30.EOYarH0M2a8G5YnJvN9sDrXHYDlvj9lri81lFOaQ7nY"
        
    }
}
```

#### 로그인 실패

```json
{
    "status": 400,
    "message": "로그인 실패",
    "data":null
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
        "userId": "tnwjddl",
        "userName": "sujung",
        "userPhone": "01062975008",
        "birthday": "1995-05-31T00:00:00",
        "sexType": 0,
        "statusMessage": null,
        "profilePhoto": null,
        "backPhoto": null,
        "groupIdx": 0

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



## 

## 회원정보 수정

| 메소드 | 경로   | 설명           |
| ------ | ------ | -------------- |
| PUT    | /users | 회원 정보 수정 |



### 요청헤더

```http
Content-type: multipart/form
Authorization: token
```

### 요청 바디 

- 요청하지 않은 값은 자동으로 이전 값으로 반영 

```json
{
    "userName":"Kangsujung",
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
  	"status":204,
    "message": "회원 정보 수정 성공",
    "data": null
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



## 비밀번호 확인

| 메소드 | 경로            | 설명          |
| ------ | --------------- | ------------- |
| POST   | /users/password | 비밀번호 확인 |

### 요청헤더

```http
Content-type: application/json
Authorization: token
```

### 요청 바디 

- 요청하지 않은 값은 자동으로 이전 값으로 반영 

```json
{
    "userPw":"rnrn45"
    
}
```

### 응답 바디

#### 비밀번호 일치

```json
{
  	"status":200,
    "message": "비밀번호가 일치합니다.",
    "data": null
}
```

#### 비밀번호 불일치

```json
{
  "status":401,
  "message": "비밀번호가 틀렸습니다.",
  "data": null
}
```

#### 인증 실패

```json
{
  "status":404,
  "message": "회원을 찾을 수 없습니다.",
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



## 비밀번호 수정

| 메소드 | 경로            | 설명          |
| ------ | --------------- | ------------- |
| PUT    | /users/password | 비밀번호 수정 |

### 요청헤더

```http
Content-type: application/json
Authorization: token
```

### 요청 바디 

- 요청하지 않은 값은 자동으로 이전 값으로 반영 

```json
{
    "userPw":"rkdrkd12"
    
}
```

### 응답 바디

#### 비밀번호 수정 성공

```json
{
  	"status":204,
    "message": "비밀번호 수정 성공",
    "data": null
}
```

#### 인증 실패

```json
{
  "status":404,
  "message": "회원을 찾을 수 없습니다.",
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

| 메소드 | 경로   | 설명      |
| ------ | ------ | --------- |
| DELETE | /users | 회원 탈퇴 |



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



## 로그 아웃

| 메소드 | 경로    | 설명       |
| ------ | ------- | ---------- |
| POST   | /logout | 로그아웃 * |

### 요청헤더

```http
Content-type: application/json
Authorization: token
```



### 응답 바디

#### 로그아웃 성공

```json
{
  	"status":200,
    "message":"로그아웃 성공",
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

#### 