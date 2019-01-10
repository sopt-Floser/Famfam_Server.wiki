# Mission

## 미션 조회

| 메소드 | 경로     | 설명      |
| ------ | -------- | --------- |
| GET    | /mission | 미션 조회 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 미션 조회 성공

```json
{
    "status": 200,
    "message": "미션 조회 성공",
    "data": {
        "mission": {
            "missionIdx": 3,
            "missionType": 2,
            "suffixType": 1,
            "content": "간단한 요리해주기"
        },
        "target": "김팸팸"
    }
}
```

#### Default 미션

```json
{
    "status": 204,
    "message": "구성원을 초대해보세요!",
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

#### 미션이 존재하지 않음

```json
{
    "status": 404,
    "message": "미션을 찾을 수 없습니다.",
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

