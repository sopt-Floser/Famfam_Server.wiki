# Feel



## 감정표현 조회 

| 메소드 | 경로                         | 설명                           |
| ------ | ---------------------------- | ------------------------------ |
| GET    | /feels/contents/{contentIdx} | 해당 게시글 모든 감정표현 조회 |

##### Parameters

| 필드       | 타입 | 필수여부 | 설명             |
| ---------- | ---- | -------- | ---------------- |
| contentIdx | int  | Required | 게시글 고유 번호 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 감정표현  조회 성공

```json
{
    "status": 200,
    "message": "감정표현 조회 성공",
    "data": {
        "types": [
            {
                "feelIdx": 1,
                "type": 2,
                "createdDate": "2019-01-05T00:16:04",
                "userIdx": 1,
                "contentIdx": 2
            }
        ],
        "firstUserName": "1",
        "feelCount": 1
    }
}
```

#### 감정표현  조회 실패

```json
{
  	"status": 400,
  	"message": "감정표현 조회 실패",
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





## 이번 주 감정표현 수 조회 

| 메소드 | 경로                        | 설명           |
| ------ | --------------------------- | -------------- |
| GET    | /feels/count/week | 이번 주 감정표현 수 조회 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 이번 주 감정표현 수 조회 성공

```json
{
    "status": 200,
    "message": "감정표현 조회 성공",
    "data": {
        "count": 1
    }
}
```

#### 이번 주 감정표현 수 조회 실패

```json
{
  	"status": 400,
  	"message": "감정표현 조회 실패",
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





## 감정표현 추가/수정

| 메소드 | 경로                         | 설명               |
| ------ | ---------------------------- | ------------------ |
| POST   | /feels/contents/{contentIdx} | 감정표현 추가/수정 |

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
	"type" : 1
}
```

##### Parameters

| 필드 | 타입 | 필수여부 | 설명          |
| ---- | ---- | -------- | ------------- |
| type | int  | Required | 감정표현 타입 |

```java
switch(type) {
    case 0 : return "웃음";
    case 1 : return "반짝";
    case 2 : return "슬픔";
    case 3 : return "하트";
    default : return "??";
}
```



### 응답 바디 

#### 감정표현  추가 성공

```json
{
    "status": 201,
    "message": "감정표현 추가 성공",
    "data": null
}
```

#### 감정표현  수정 성공

```json
{
    "status": 200,
    "message": "감정표현 수정 성공",
    "data": null
}
```

#### 감정표현  추가 실패

```json
{
  	"status": 400,
  	"message": "감정표현 추가 실패",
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





## 감정표현 삭제

| 메소드 | 경로                         | 설명          |
| ------ | ---------------------------- | ------------- |
| DELETE | /feels/contents/{contentIdx} | 감정표현 삭제 |

##### Parameters

| 필드       | 타입 | 필수여부 | 설명             |
| ---------- | ---- | -------- | ---------------- |
| contentIdx | int  | Required | 게시글 고유 번호 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 감정표현  삭제 성공

```json
{
    "status": 200,
    "message": "감정표현 삭제 성공",
    "data": null
}
```

#### 감정표현 삭제 실패

```json
{
  	"status": 400,
  	"message": "감정표현 삭제 실패",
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
