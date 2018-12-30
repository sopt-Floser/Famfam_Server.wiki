# Feel

## 감정표현 

| 메소드 | 경로                               | 설명      |
| ------ | ---------------------------------- | --------- |
| POST   | /feel/{type}/contents/{contentIdx} | 감정 표현 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```



### 응답 바디 

#### 감정 표현  성공

```json
{
    "status":201,
    "message": "감정 표현 성공 ",
    "data":null
}
```

#### 감정 표현  실패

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

```
{
    "status":500,
    "message":"서버 내부 에러",
    "data": null
}
```

