# FAMFAM API
#Uers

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
   	"Id":"",
    "Password":"12345"
}
```



### 응답 바디 

#### 로그인 성공

```json
{
    "status":200,
    "message": "로그인 성공 ",
    "data": {
        "token":""
    }
}
```

#### 로그인 실패

```json
{
  "status":400,
  "message": "로그인 실패",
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
    "data": null
}
```

#### 회원 조회 실패

```json
{
  "status":404,
  "message": "회원을 찾을 수 없습니다.",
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
    "name":"",
   	"Id":"",
    "Password":"12345",
    "Phonenumber":12345,
    "birthday":12345,
    "sextype":0

}
```



### 응답 바디

#### 회원 가입 성공

```json
{
  "status":201,
  "message": "회원 가입 성공",
  "data":
}
```

#### 회원 가입 실패

```json
{
  "status":400,
  "message": "회원 가입 실패",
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

### 



## 회원정보 수정

| 메소드 | 경로             | 설명           |
| ------ | ---------------- | -------------- |
| PUT    | /users/{userIdx} | 회원 정보 수정 |



### 요청헤더

```http
Content-type: multipart/form-data
Authorization: token
```

### 요청 바디 

- 요청하지 않은 값은 자동으로 이전 값으로 반영 

```json
{
    "name":"",
    "birthday":12345,
    "sextype":0,
    "statusMessage":"",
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



