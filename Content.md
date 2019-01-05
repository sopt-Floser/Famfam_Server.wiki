# Content



## 모든 컨텐츠 조회

| 메소드 | 경로                                      | 설명             |
| ------ | ----------------------------------------- | ---------------- |
| GET    | /contents?page={page_no}&size={page_size} | 모든 컨텐츠 조회 |

##### Parameters

| 필드 | 타입 | 필수여부 | 설명                                     |
| ---- | ---- | -------- | ---------------------------------------- |
| page | int  | Optional | 조회 페이지 번호(0 ~ Limit), Default : 0 |
| size | int  | Optional | 페이지당 객체 수, Default : 5            |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 모든 컨텐츠 조회 성공

```json
{
    "status": 200,
    "message": "게시글 조회 성공",
    "data": {
        "contents": [
            {
                "photos": [
                    {
                        "photoIdx": 2,
                        "photoName": "https://s3.ap-northeast-2.amazonaws.com/testfamfam/origin/5974051899414560b85638dc6c0abb7c.png",
                        "createdDate": "2019-01-04T21:53:29",
                        "contentIdx": 2,
                        "userIdx": 1
                    },
                    {
                        "photoIdx": 3,
                        "photoName": "https://s3.ap-northeast-2.amazonaws.com/testfamfam/origin/8964521dcfb94e1caa6b5b8c85a455d7.png",
                        "createdDate": "2019-01-04T21:53:30",
                        "contentIdx": 2,
                        "userIdx": 1
                    }
                ],
                "content": {
                    "contentIdx": 2,
                    "content": "내용2",
                    "createdDate": "2019-01-04T21:53:29",
                    "commentCount": 0,
                    "userIdx": 1,
                    "groupIdx": 2
                }
            },
            {
                "photos": [
                    {
                        "photoIdx": 1,
                        "photoName": "https://s3.ap-northeast-2.amazonaws.com/testfamfam/origin/5b97761273b043d8a26027c59d64fe59.png",
                        "createdDate": "2019-01-04T17:48:45",
                        "contentIdx": 1,
                        "userIdx": 1
                    }
                ],
                "content": {
                    "contentIdx": 1,
                    "content": "내용1",
                    "createdDate": "2019-01-04T17:48:45",
                    "commentCount": 0,
                    "userIdx": 1,
                    "groupIdx": 2
                }
            }
        ],
        "totalPage": 1
    }
}
```

#### 모든 컨텐츠 조회 실패

```json
{
    "status": 400,
    "message": "모든 컨텐츠 조회 실패",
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





## 해당 컨텐츠 조회

| 메소드 | 경로                   | 설명             |
| ------ | ---------------------- | ---------------- |
| GET    | /contents/{contentIdx} | 해당 컨텐츠 조회 |

##### Parameters

| 필드       | 타입 | 필수여부 | 설명             |
| ---------- | ---- | -------- | ---------------- |
| contentIdx | int  | Required | 게시글 고유 번호 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 해당 컨텐츠 조회 성공

```json
{
    "status": 200,
    "message": "게시글 조회 성공",
    "data": {
        "photos": [
            {
                "photoIdx": 2,
                "photoName": "https://s3.ap-northeast-2.amazonaws.com/testfamfam/origin/5974051899414560b85638dc6c0abb7c.png",
                "createdDate": "2019-01-04T21:53:29",
                "contentIdx": 2,
                "userIdx": 1
            },
            {
                "photoIdx": 3,
                "photoName": "https://s3.ap-northeast-2.amazonaws.com/testfamfam/origin/8964521dcfb94e1caa6b5b8c85a455d7.png",
                "createdDate": "2019-01-04T21:53:30",
                "contentIdx": 2,
                "userIdx": 1
            }
        ],
        "content": {
            "contentIdx": 2,
            "content": "내용2",
            "createdDate": "2019-01-04T21:53:29",
            "commentCount": 0,
            "userIdx": 1,
            "groupIdx": 2
        }
    }
}
```

#### 해당 컨텐츠 조회 실패

```json
{
    "status": 400,
    "message": "게시글 조회 실패",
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





## 이번주 컨텐츠  수 조회

| 메소드 | 경로                 | 설명                  |
| ------ | -------------------- | --------------------- |
| GET    | /contents/count/week | 이번주 컨텐츠 수 조회 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 해당 컨텐츠 조회 성공

```json
{
    "status": 200,
    "message": "게시글 조회 성공",
    "data": {
        "count": 2
    }
}
```

#### 해당 컨텐츠 조회 실패

```json
{
    "status": 400,
    "message": "게시글 조회 실패",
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





## 컨텐츠 작성

| 메소드 | 경로      | 설명        |
| ------ | --------- | ----------- |
| POST   | /contents | 컨텐츠 작성 |



### 요청헤더

```http
Authorization: token
Content-Type : multipart/form-data
```

### 요청 바디 

```json
{
    "content": "내용",
    "photos": files
}
```

##### Parameters

| 필드    | 타입   | 필수여부 | 설명                |
| ------- | ------ | -------- | ------------------- |
| content | String | Required | 내용                |
| photos  | File   | Optional | 사진 파일(5개 이하) |



### 응답 바디 

#### 해당 컨텐츠 작성 성공

```json
{
    "status": 201,
    "message": "게시글 업로드 성공",
    "data": null
}
```

#### 해당 컨텐츠 작성 실패

```json
{
    "status": 400,
    "message": "게시글 업로드 실패",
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





## 해당 컨텐츠 수정

| 메소드 | 경로                   | 설명             |
| ------ | ---------------------- | ---------------- |
| PUT    | /contents/{contentIdx} | 해당 컨텐츠 수정 |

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
    "content": "내용"
}
```

##### Parameters

| 필드    | 타입   | 필수여부 | 설명            |
| ------- | ------ | -------- | --------------- |
| content | String | Required | 수정 내용(전문) |



### 응답 바디 

#### 해당 컨텐츠 수정 성공

```json
{
    "status": 200,
    "message": "게시글 수정 성공",
    "data": null
}
```

#### 해당 컨텐츠 수정 실패

```json
{
    "status": 400,
    "message": "게시글 수정 실패",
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





## 해당 컨텐츠 삭제

| 메소드 | 경로                   | 설명             |
| ------ | ---------------------- | ---------------- |
| DELTE  | /contents/{contentIdx} | 해당 컨텐츠 삭제 |

##### Parameters

| 필드       | 타입 | 필수여부 | 설명             |
| ---------- | ---- | -------- | ---------------- |
| contentIdx | int  | Required | 게시글 고유 번호 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 해당 컨텐츠 삭제 성공

```json
{
    "status": 200,
    "message": "게시글 삭제 성공",
    "data": null
}
```

#### 해당 컨텐츠 삭제 실패

```json
{
    "status": 400,
    "message": "게시글 삭제 실패",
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