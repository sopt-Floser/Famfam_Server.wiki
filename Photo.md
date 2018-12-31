# Photo

## 사진첩 조회

| 메소드 | 경로                                                     | 설명        |
| ------ | -------------------------------------------------------- | ----------- |
| GET    | photos?userIdx={userIdx}&page={page_no}&size={page_size} | 사진첩 조회 |

### 요청헤더

```http
Content-Type :application/json
Authorization: token
```



### 응답 바디 

#### 사진첩 조회 성공

```json
{
    "status":200,
    "message":"사진첩 조회성공",
    "data":{[
            {
                "photoIdx":"1",
                "photoName":"URL",
                "contentIdx":"1",
                "userIdx":"1"
            },
            {
                "photoIdx":"2",
                "photoName":"URL",
                "contentIdx":"2",
                "userIdx":"1"
            },
            {
                "photoIdx":"3",
                "photoName":"URL",
                "contentIdx":"3",
                "userIdx":"1"
            }
            ]
    }
}
```

#### 사진첩 조회 실패

```json
{
  "status":404,
  "message": "사진첩 조회 실패",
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
