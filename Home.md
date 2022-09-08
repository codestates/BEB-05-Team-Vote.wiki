## <API 명세서>

### 1. 로그인

**Request**

POST /user/login

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|user_network|문자열|유저의 네트워크 정보|필수|

**Response**

응답은 다음과 같습니다.

1) 새로운 지갑 주소, 네트워크 정보로 연결했을 경우

```
{
    "data": [
        {
            "user_id": 4,
            "user_address": "test_address",
            "user_network": "testnet",
            "user_nickname": "test_address",
            "user_introduction": "",
            "created_at": "2022-09-08T16:29:03.969Z",
            "updated_at": "2022-09-08T16:29:03.970Z"
        }
    ],
    "message": "로그인에 성공하였습니다."
}
```

2) 등록된 지갑 주소, 네트워크 정보로 연결했을 경우

```
{
    "data": [
        {
            "id": 5,
            "user_address": "test_address22344",
            "user_network": "testnet",
            "user_nickname": "test_address22344",
            "user_introduction": "",
            "created_at": "2022-09-08T09:21:02.201Z",
            "updated_at": "2022-09-08T09:21:02.202Z"
        }
    ],
    "message": "로그인에 성공하였습니다."
}
```

### 2. 로그아웃

**Request**

POST /logout

**Response**

응답은 다음과 같습니다.

1) session에 저장된 정보가 없을 때
상태코드 400과 "not authorized" 메시지로 응답합니다.

2) session에 저장된 정보가 있을 때
상태코드 200과 "로그아웃" 메시지로 응답합니다.

### 3. 프로필 수정하기

**Request**

PUT /profile

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|user_network|문자열|유저의 네트워크 정보|필수|
|user_nickname|문자열|유저의 닉네임|필수|
|user_introduction|문자열|유저의 자기소개|필수|

**Response**

상태코드 201과 "edit profile success" 메시지로 응답합니다.

### 4. 커뮤니티 글 올리기

**Request**

POST /aritcle

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|article_content|문자열|게시글 내용|필수|

**Response**

응답은 다음과 같습니다.

1) 글 등록에 성공하면 상태코드 201과 "post article success" 메시지로 응답합니다.

2) 글 등록에 실패하면 상태코드 500과 "Server Error" 메시지로 응답합니다.

### 5. 커뮤니티 글 불러오기

**Request**

1) 최신 순
GET /aritcle/recent

2) 추천 순
GET /aritcle/like

**Response**

1) 최신 순 응답은 다음과 같습니다. (created_at 최신 순 정렬)

```
[
    {
        "article_id": 10,
        "article_content": "테스트 게시글",
        "comment_count": 0,
        "like_count": 0,
        "user_address": "test_address",
        "created_at": "2022-09-07T06:59:52.638Z",
        "updated_at": "2022-09-07T06:59:52.639Z"
    },
    {
        "article_id": 9,
        "article_content": "blockchain engineer",
        "comment_count": 0,
        "like_count": 0,
        "user_address": "test2_address",
        "created_at": "2022-09-06T12:16:18.580Z",
        "updated_at": "2022-09-06T12:16:18.581Z"
    },
    {
        "article_id": 8,
        "article_content": "hello world",
        "comment_count": 3,
        "like_count": 0,
        "user_address": "test2_address",
        "created_at": "2022-09-06T12:16:06.351Z",
        "updated_at": "2022-09-06T12:21:34.605Z"
    },
    {
        "article_id": 7,
        "article_content": "test article",
        "comment_count": 0,
        "like_count": 0,
        "user_address": "test_address",
        "created_at": "2022-09-06T12:15:51.800Z",
        "updated_at": "2022-09-06T12:15:51.801Z"
    },
]
```

2) 추천 순 응답은 다음과 같습니다. (like_count 높은 순 정렬)

```
[
    {
        "article_id": 8,
        "article_content": "hello world",
        "comment_count": 3,
        "like_count": 2,
        "user_address": "test2_address",
        "created_at": "2022-09-06T12:16:06.351Z",
        "updated_at": "2022-09-07T07:05:30.263Z"
    },
    {
        "article_id": 3,
        "article_content": "codestates is good",
        "comment_count": 2,
        "like_count": 1,
        "user_address": "test2_address",
        "created_at": "2022-09-06T08:39:27.318Z",
        "updated_at": "2022-09-06T12:04:31.702Z"
    },
    {
        "article_id": 10,
        "article_content": "테스트 게시글",
        "comment_count": 0,
        "like_count": 0,
        "user_address": "test_address",
        "created_at": "2022-09-07T06:59:52.638Z",
        "updated_at": "2022-09-07T06:59:52.639Z"
    },
    {
        "article_id": 9,
        "article_content": "blockchain engineer",
        "comment_count": 0,
        "like_count": 0,
        "user_address": "test2_address",
        "created_at": "2022-09-06T12:16:18.580Z",
        "updated_at": "2022-09-06T12:16:18.581Z"
    },
]
```

### 6. 커뮤니티 글 수정하기

**Request**

PUT /aritcle

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|article_id|숫자|게시글 id|필수|
|article_content|문자열|게시글 내용|필수|

**Response**

응답은 다음과 같습니다.

1) 글 작성자가 요청을 보냈을 경우
상태코드 201과 "edit article success" 메시지로 응답합니다.

2) 글 작성자가 아닌 사람이 요청을 보냈을 경우
상태코드 403과 "you're not the author" 메시지로 응답합니다.

### 7. 커뮤니티 글 삭제하기

**Request**

DELETE /aritcle

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|article_id|숫자|게시글 id|필수|

**Response**

응답은 다음과 같습니다.

1) 글 작성자가 요청을 보냈을 경우
상태코드 201과 "delete article success" 메시지로 응답합니다.

2) 글 작성자가 아닌 사람이 요청을 보냈을 경우
상태코드 403과 "you're not the author" 메시지로 응답합니다.

### 8. 커뮤니티 글 댓글 달기

**Request**

POST /comment

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|article_id|숫자|게시글 id|필수|
|comment_content|문자열|게시글 내용|필수|

**Response**

응답은 다음과 같습니다.

1) 댓글 등록에 성공하면 상태코드 201과 "post comment success" 메시지로 응답합니다.

2) 댓글 등록에 실패하면 상태코드 500과 "Server Error" 메시지로 응답합니다.

### 9. 커뮤니티 글 댓글 불러오기

**Request**

GET /comment

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|article_id|숫자|게시글 id|필수|

ex) /comment?article_id=1

**Response**

응답은 다음과 같습니다. (댓글 최신 순 정렬)

```
[
    {
        "id": 7,
        "user_address": "test_address",
        "article_id": 8,
        "comment_content": "wow",
        "created_at": "2022-09-07T07:13:38.205Z",
        "updated_at": "2022-09-07T07:13:38.206Z"
    },
    {
        "id": 6,
        "user_address": "test_address",
        "article_id": 8,
        "comment_content": "nice to meet you",
        "created_at": "2022-09-06T12:19:19.346Z",
        "updated_at": "2022-09-06T12:19:19.347Z"
    },
    {
        "id": 5,
        "user_address": "test2_address",
        "article_id": 8,
        "comment_content": "hi",
        "created_at": "2022-09-06T12:18:37.529Z",
        "updated_at": "2022-09-06T12:18:37.530Z"
    },
    {
        "id": 4,
        "user_address": "test_address",
        "article_id": 8,
        "comment_content": "hello",
        "created_at": "2022-09-06T12:18:21.386Z",
        "updated_at": "2022-09-06T12:18:21.386Z"
    }
]
```

### 10. 커뮤니티 글 추천

**Request**

POST /like

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|article_id|숫자|게시글 id|필수|

**Response**

응답은 다음과 같습니다.

1) 해당 글에 추천을 누른 적이 없을 경우
상태코드 201과 "post like success" 메시지로 응답합니다.

2) 해당 글에 추천을 누른 적이 있을 경우
상태코드 201과 "delete like success" 메시지로 응답합니다.

### 11. 강의 등록

**Request**

POST /lecture

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|lecture_title|문자열|강의 제목|필수|
|lecture_summary|문자열|강의 요약|필수|
|lecture_introduction|문자열|강의 소개|필수|
|insturctor_introduction|문자열|강사 소개|필수|
|lecture_url|문자열|강의 주소|필수|
|lecture_image|문자열|강의 이미지|필수|
|lecture_price|숫자|강의 가격|필수|

**Response**

응답은 다음과 같습니다.

1) 강의 등록에 성공하면 상태코드 201과 "post Lecture success" 메시지로 응답합니다.

2) 강의 등록에 실패하면 상태코드 500과 "Server Error" 메시지로 응답합니다.

### 12. 강의 목록 가져오기

**Request**

GET /lecture

**Response**

응답은 다음과 같습니다.

```
[
    {
        "user_address": "test_address",
        "lecture_title": "typescript 1",
        "lecture_image": "no image",
        "lecture_price": 5
    },
    {
        "user_address": "test_address",
        "lecture_title": "javascript intermediate",
        "lecture_image": "no image",
        "lecture_price": 2
    },
    {
        "user_address": "test_address",
        "lecture_title": "javascript basic",
        "lecture_image": "no image",
        "lecture_price": 1
    }
]
```

### 13. 강의 목록 최신 순으로 원하는 개수만큼 가져오기

**Request**

GET /lecture/limit

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|limit|숫자|원하는 강의 개수|필수|

ex)/lecture/limit?limit=2

**Response**

응답은 다음과 같습니다.

```
[
    {
        "lecture_id": 5,
        "user_address": "test_address",
        "lecture_title": "typescript 2",
        "lecture_summary": "learn typescript",
        "lecture_introduction": "typescript is so good",
        "instructor_introduction": "good at typescript",
        "lecture_url": "https://youtu.be/5oGAkQsGWkc",
        "lecture_image": "no image",
        "lecture_price": 5,
        "created_at": "2022-09-07T13:09:07.195Z",
        "updated_at": "2022-09-07T13:09:07.196Z"
    },
    {
        "lecture_id": 3,
        "user_address": "test_address",
        "lecture_title": "typescript 1",
        "lecture_summary": "learn typescript",
        "lecture_introduction": "typescript is so good",
        "instructor_introduction": "good at typescript",
        "lecture_url": "https://youtu.be/5oGAkQsGWkc",
        "lecture_image": "no image",
        "lecture_price": 5,
        "created_at": "2022-09-07T07:26:28.544Z",
        "updated_at": "2022-09-07T07:26:28.545Z"
    }
]
```

### 14. 강의 상세 정보 가져오기

**Request**

GET /lecture/detail

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|lecture_title|문자열|강의 제목|필수|

ex) /lecture?user_address=0x...&lecture_title=javascript

**Response**

응답은 다음과 같습니다.

```
{
    "lecture_id": 1,
    "user_address": "test_address",
    "lecture_title": "javascript basic",
    "lecture_summary": "learn javascript",
    "lecture_introduction": "javascript is good",
    "instructor_introduction": "good at javascript",
    "lecture_url": "https://youtu.be/KF6t61yuPCY",
    "lecture_image": "no image",
    "lecture_price": 1,
    "created_at": "2022-09-07T05:31:07.822Z",
    "updated_at": "2022-09-07T05:31:07.824Z"
}
```

### 15. 유저 수강 신청

**Request**

POST /userlecture

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|lecture_title|문자열|강의 제목|필수|

**Response**

응답은 다음과 같습니다.

상태코드 201과 "post userlecture success" 메시지로 응답합니다.

### 16. 유저가 강의 수강 신청했는지 데이터 불러오기

**Request**

GET /userlecture

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|
|lecture_title|문자열|강의 제목|필수|

ex)/userlecture?user_address=test_address&lecture_title=typescript 1

**Response**

응답은 다음과 같습니다.

1) 수강 신청한 기록이 있을 경우

```
[
    {
        "id": 2,
        "user_address": "test_address",
        "lecture_title": "typescript 1",
        "created_at": "2022-09-08T05:03:19.407Z",
        "updated_at": "2022-09-08T05:03:19.408Z"
    }
]
```

2) 수강 신청한 기록이 없을 경우

```
[]
```