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
    "birthday":"1995-05-31T00:00",
    "sexType":0
}       
```

| 필드      | 타입          | 필수여부 | 설명            |
| :-------- | ------------- | -------- | --------------- |
| userName  | String        | Required | 이름            |
| userId    | String        | Required | 아이디          |
| userPw    | Stirng        | Required | 비밀번호        |
| userPhone | String        | Required | 연락처          |
| birthday  | LocalDatetime | Required | 생일            |
| sexType   | Int           | Required | 여자 0 / 남자 1 |



### 응답 바디

#### 회원 가입 성공

```json
{
    "status": 201,
    "message": "회원 가입 성공",
    "data": {
        "userId": "tnwjddl",
        "userName": "sujung",
        "userPhone": "01062975008",
        "birthday": "1995-05-31T00:00:00",
        "sexType": 0,
        "statusMessage": "상태메세지를 등록하세요.",
        "profilePhoto": null,
        "backPhoto": null
    }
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
    "userPw": "rnrn45"
}

```

| 필드   | 타입   | 필수여부 | 설명     |
| ------ | ------ | -------- | -------- |
| userId | String | Required | 아이디   |
| userPw | String | Required | 비밀번호 |



### 응답 바디 

#### 로그인 성공

```json
{
    "status": 200,
    "message": "로그인 성공",
    "data": {
        "user": {
            "userId": "tnwjddl",
            "userName": "sujung",
            "userPhone": "01062975008",
            "birthday": "1995-05-31T00:00:00",
            "sexType": 0,
            "statusMessage": "상태메세지를 등록하세요.",
            "profilePhoto": null,
            "backPhoto": null
        },
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJGQU1GQU0iLCJ1c2VyX2lkeCI6MX0.Xtx9V21WOrpU6N4uwyRxEaCXPGJYPYgDPa3Agt2250E"
    }
}

```

| 필드  | 타입   | 필수여부 | 설명                          |
| ----- | ------ | -------- | ----------------------------- |
| token | String | Required | Authentication JSON WEB TOKEN |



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
        "user": {
            "userId": "tnwjddl",
            "userName": "sujung",
            "userPhone": "01062975008",
            "birthday": "1995-05-31T00:00:00",
            "sexType": 0,
            "statusMessage": "상태메세지를 등록하세요.",
            "profilePhoto": null,
            "backPhoto": null
        },
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJGQU1GQU0iLCJ1c2VyX2lkeCI6MX0.Xtx9V21WOrpU6N4uwyRxEaCXPGJYPYgDPa3Agt2250E"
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
        "backPhoto": null

    }
}

```

| 필드          | 타입          | 필수여부 | 설명            |
| :------------ | ------------- | -------- | --------------- |
| userName      | String        | Required | 이름            |
| userId        | String        | Required | 아이디          |
| userPhone     | String        | Required | 연락처          |
| birthday      | LocalDatetime | Required | 생일            |
| sexType       | Int           | Required | 여자 0 / 남자 1 |
| statusMessage | String        | Optional | 상태메세지      |
| profilePhoto  | String        | Optional | 프로필 사진 url |
| backPhoto     | String        | Optional | 배경 사진  url  |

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



## 그룹 회원 조회 

| 메소드 | 경로                   | 설명                |
| ------ | ---------------------- | ------------------- |
| GET    | /users/groups/groupIdx | 그룹 회원 정보 조회 |

### 요청헤더

```http
Content-Type : application/json
Authorization: token
```



### 응답 바디 

#### 그룹 회원 조회 성공

```json
{
    "status": 200,
    "message": "그룹 회원 조회 성공",
    "data": [
        {
            "userIdx": 3,
            "userId": "jby",
            "userPw": "e3e36f9a00dd9a42a7f18a2824f395786398553d01378e05f4321110cb14357b",
            "userName": "jack",
            "userPhone": "01038903616",
            "birthday": "1993-11-07T00:00:00",
            "sexType": 1,
            "statusMessage": null,
            "profilePhoto": null,
            "backPhoto": null,
            "groupIdx": -1
        },
        {
            "userIdx": 4,
            "userId": "bnnbgt",
            "userPw": "246954e31bac5dea1aa9712058e77bbb26486ae3e3769b153b4752300733c672",
            "userName": "yeeun",
            "userPhone": "01095212318",
            "birthday": "1995-02-02T00:00:00",
            "sexType": 0,
            "statusMessage": null,
            "profilePhoto": null,
            "backPhoto": null,
            "groupIdx": -1
        },
        {
            "userIdx": 5,
            "userId": "hater",
            "userPw": "c13b0c8d56c24816cfd20d94a37c9dd2ec28b80fd0f4921c226bbc86bdf00315",
            "userName": "yoori",
            "userPhone": "01027835088",
            "birthday": "1991-08-19T00:00:00",
            "sexType": 0,
            "statusMessage": null,
            "profilePhoto": null,
            "backPhoto": null,
            "groupIdx": -1
        }
    ]
}

```

#### 그룹 조회 실패

```json
{
 	"status": 404,
    "message": "그룹이 존재하지 않습니다.",
    "data": null
}
```

#### 인증 실패

```
{
    "status": 401,
    "message": "인증 실패",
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
    "birthday":"1995-05-31T00:00",
    "sextype":0,
    "statusMessage":"Hi",
    "profilePhoto":file,
    "backPhoto":file  
    
}

```

| 필드          | 타입          | 필수여부 | 설명                   |
| :------------ | ------------- | -------- | ---------------------- |
| userName      | String        | Optional | 새로운 이름            |
| birthday      | LocalDatetime | Optional | 새로운 생일            |
| sexType       | Int           | Optional | 여자 0 / 남자 1        |
| statusMessage | String        | Optional | 새로운 상태메세지      |
| profilePhoto  | String        | Optional | 새로운 프로필 사진 url |
| backPhoto     | String        | Optional | 새로운 배경 사진  url  |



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

| 필드   | 타입   | 필수여부 | 설명           |
| ------ | ------ | -------- | -------------- |
| userPw | String | Required | 기존  비밀번호 |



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

| 필드   | 타입   | 필수여부 | 설명            |
| ------ | ------ | -------- | --------------- |
| userPw | String | Required | 새로운 비밀번호 |



### 응답 바디

#### 비밀번호 수정 성공

```json
{
  	"status":200,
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
    "status": 200,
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