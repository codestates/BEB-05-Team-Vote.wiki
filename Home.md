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
|user_nickname|문자열|유저의 닉네임|필수|
|user_introduction|문자열|유저의 자기소개|필수|

**Response**

응답은 다음과 같습니다.

```
{
    "user_nickname": "dao",
    "user_introduction": "hello vote"
}
```

### 4. 유저 정보 불러오기

**Request**

GET /user/userinfo

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|

ex) /user/userinfo?user_id=6

**Response**

응답은 다음과 같습니다.

```
[
    {
        "user_id": 6,
        "user_address": "0xe8cf73e4e60c7fbc60a7d5931009abbae21b8465",
        "user_network": "1001",
        "user_nickname": "0xe8cf73e4e60c7fbc60a7d5931009abbae21b8465",
        "user_introduction": "",
        "user_point": 8,
        "created_at": "2022-09-19T06:24:11.365Z",
        "updated_at": "2022-09-20T13:57:04.772Z"
    }
]
```

### 5. 커뮤니티 글 올리기

**Request**

POST /article

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|article_content|문자열|게시글 내용|필수|

**Response**

응답은 다음과 같습니다.

1) 글 등록에 성공하면 상태코드 201과 "post article success" 메시지로 응답합니다.

2) 글 등록에 실패하면 상태코드 500과 "Server Error" 메시지로 응답합니다.

### 6. 커뮤니티 글 불러오기

**Request**

1) 최신 순
GET /article/recent

2) 추천 순
GET /article/like

**Response**

1) 최신 순 응답은 다음과 같습니다. (created_at 최신 순 정렬)

```
[
    {
        "article_id": 3,
        "article_content": "vote",
        "comment_count": 3,
        "like_count": 0,
        "user_id": 5,
        "created_at": "2022-09-08T16:54:51.700Z",
        "updated_at": "2022-09-08T18:03:29.412Z",
        "user": {
            "user_id": 5,
            "user_address": "test_address",
            "user_network": "testnet111",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:30:43.527Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    },
    {
        "article_id": 2,
        "article_content": "test world",
        "comment_count": 0,
        "like_count": 0,
        "user_id": 4,
        "created_at": "2022-09-08T16:54:37.780Z",
        "updated_at": "2022-09-08T16:54:37.781Z",
        "user": {
            "user_id": 4,
            "user_address": "test_address",
            "user_network": "testnet",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:29:03.969Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    },
]
```

2) 추천 순 응답은 다음과 같습니다. (like_count 높은 순 정렬)

```
[
    {
        "article_id": 2,
        "article_content": "test world",
        "comment_count": 0,
        "like_count": 1,
        "user_id": 4,
        "created_at": "2022-09-08T16:54:37.780Z",
        "updated_at": "2022-09-08T23:30:19.985Z",
        "user": {
            "user_id": 4,
            "user_address": "test_address",
            "user_network": "testnet",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:29:03.969Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    },
    {
        "article_id": 3,
        "article_content": "vote",
        "comment_count": 3,
        "like_count": 0,
        "user_id": 5,
        "created_at": "2022-09-08T16:54:51.700Z",
        "updated_at": "2022-09-08T18:03:29.412Z",
        "user": {
            "user_id": 5,
            "user_address": "test_address",
            "user_network": "testnet111",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:30:43.527Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    },
]
```

### 7. 개별 게시글 불러오기

**Request**

GET /article/select

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|article_id|숫자|게시글 id|필수|

ex) /article/select?article_id=1

**Response**

응답은 다음과 같습니다.

```
[
    {
        "article_id": 8,
        "article_content": "havrutaDaoss",
        "comment_count": 2,
        "like_count": 0,
        "user_id": 7,
        "created_at": "2022-09-10T00:17:46.548Z",
        "updated_at": "2022-09-14T11:13:50.433Z",
        "user": {
            "user_id": 7,
            "user_address": "test_address1",
            "user_network": "testnet1114243",
            "user_nickname": "testbot",
            "user_introduction": "hi",
            "created_at": "2022-09-08T16:40:59.533Z",
            "updated_at": "2022-09-08T23:24:40.338Z"
        },
        "comments": [
            {
                "id": 4,
                "user_id": 10,
                "article_id": 8,
                "comment_content": "hello",
                "created_at": "2022-09-14T11:13:20.254Z",
                "updated_at": "2022-09-14T11:13:20.256Z",
                "user": {
                    "user_id": 10,
                    "user_address": "0xae88dfee2da3d2a46b2dafee0de2ee97dc8fa1b5",
                    "user_network": "8217",
                    "user_nickname": "띠용",
                    "user_introduction": "",
                    "created_at": "2022-09-09T21:50:48.017Z",
                    "updated_at": "2022-09-14T08:12:38.177Z"
                }
            },
            {
                "id": 5,
                "user_id": 11,
                "article_id": 8,
                "comment_content": "wow",
                "created_at": "2022-09-14T11:13:48.876Z",
                "updated_at": "2022-09-14T11:13:48.876Z",
                "user": {
                    "user_id": 11,
                    "user_address": "0x8f06fe2c39bd3655027f4331c7dc6d6660b1fa68",
                    "user_network": "8217",
                    "user_nickname": "0x8f06fe2c39bd3655027f4331c7dc6d6660b1fa68",
                    "user_introduction": "",
                    "created_at": "2022-09-09T23:54:07.676Z",
                    "updated_at": "2022-09-09T23:54:07.676Z"
                }
            }
        ]
    }
]
```

### 8. 커뮤니티 글 수정하기

**Request**

PUT /article

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|article_id|숫자|게시글 id|필수|
|article_content|문자열|게시글 내용|필수|

**Response**

응답은 다음과 같습니다.

1) 글 작성자가 요청을 보냈을 경우
상태코드 201과 "edit article success" 메시지로 응답합니다.

2) 글 작성자가 아닌 사람이 요청을 보냈을 경우
상태코드 403과 "you're not the author" 메시지로 응답합니다.

### 9. 커뮤니티 글 삭제하기

**Request**

DELETE /article

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|article_id|숫자|게시글 id|필수|

**Response**

응답은 다음과 같습니다.

1) 글 작성자가 요청을 보냈을 경우
상태코드 201과 "delete article success" 메시지로 응답합니다.

2) 글 작성자가 아닌 사람이 요청을 보냈을 경우
상태코드 403과 "you're not the author" 메시지로 응답합니다.

### 10. 커뮤니티 글 댓글 달기

**Request**

POST /comment

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|article_id|숫자|게시글 id|필수|
|comment_content|문자열|게시글 내용|필수|

**Response**

응답은 다음과 같습니다.

1) 댓글 등록에 성공하면 상태코드 201과 "post comment success" 메시지로 응답합니다.

2) 댓글 등록에 실패하면 상태코드 500과 "Server Error" 메시지로 응답합니다.

### 11. 커뮤니티 글 댓글 불러오기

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
        "id": 3,
        "user_id": 7,
        "article_id": 3,
        "comment_content": "vote3",
        "created_at": "2022-09-08T17:59:46.642Z",
        "updated_at": "2022-09-08T17:59:46.643Z",
        "user": {
            "user_id": 7,
            "user_address": "test_address1",
            "user_network": "testnet1114243",
            "user_nickname": "testbot",
            "user_introduction": "hi",
            "created_at": "2022-09-08T16:40:59.533Z",
            "updated_at": "2022-09-08T23:24:40.338Z"
        }
    },
    {
        "id": 2,
        "user_id": 5,
        "article_id": 3,
        "comment_content": "vote2",
        "created_at": "2022-09-08T17:59:33.214Z",
        "updated_at": "2022-09-08T17:59:33.215Z",
        "user": {
            "user_id": 5,
            "user_address": "test_address",
            "user_network": "testnet111",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:30:43.527Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    },
    {
        "id": 1,
        "user_id": 4,
        "article_id": 3,
        "comment_content": "vote1",
        "created_at": "2022-09-08T17:59:18.234Z",
        "updated_at": "2022-09-08T17:59:18.234Z",
        "user": {
            "user_id": 4,
            "user_address": "test_address",
            "user_network": "testnet",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:29:03.969Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    }
]
```

### 12. 커뮤니티 글 댓글 삭제하기

**Request**

Delete /comment

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|comment_id|숫자|Comment 테이블 id|필수|

**Response**

응답은 다음과 같습니다.

1) 댓글 작성자가 요청을 보냈을 경우
상태코드 201과 "delete comment success" 메시지로 응답합니다.

2) 댓글 작성자가 아닌 사람이 요청을 보냈을 경우
상태코드 403과 "you're not the author" 메시지로 응답합니다.

### 13. 커뮤니티 글 좋아요 누르기

**Request**

POST /like

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|article_id|숫자|게시글 id|필수|

**Response**

응답은 다음과 같습니다.

1) 해당 글에 추천을 누른 적이 없을 경우
상태코드 201과 "post like success" 메시지로 응답합니다.

2) 해당 글에 추천을 누른 적이 있을 경우
상태코드 201과 "delete like success" 메시지로 응답합니다.

### 14. 강의 등록하기

**Request**

POST /lecture

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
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

### 15. 강의 목록 가져오기

**Request**

GET /lecture

**Response**

응답은 다음과 같습니다.

```
[
    {
        "user_id": 5,
        "lecture_title": "solidity",
        "lecture_image": "no image",
        "lecture_price": 3,
        "user": {
            "user_id": 5,
            "user_address": "test_address",
            "user_network": "testnet111",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:30:43.527Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    },
    {
        "user_id": 4,
        "lecture_title": "javascript2",
        "lecture_image": "no image",
        "lecture_price": 3,
        "user": {
            "user_id": 4,
            "user_address": "test_address",
            "user_network": "testnet",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:29:03.969Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    },
    {
        "user_id": 4,
        "lecture_title": "javascript",
        "lecture_image": "no image",
        "lecture_price": 3,
        "user": {
            "user_id": 4,
            "user_address": "test_address",
            "user_network": "testnet",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:29:03.969Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    }
]
```

### 16. 강의 목록 최신 순으로 원하는 개수만큼 가져오기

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
        "lecture_id": 3,
        "user_id": 5,
        "lecture_title": "solidity",
        "lecture_summary": "learn solidity",
        "lecture_introduction": "learning solidity",
        "instructor_introduction": "good at solidity",
        "lecture_url": "https://www.youtube.com/watch?v=4_WLS9Lj6n4&t=1s",
        "lecture_image": "no image",
        "lecture_price": 3,
        "created_at": "2022-09-08T18:12:59.680Z",
        "updated_at": "2022-09-08T18:12:59.680Z",
        "user": {
            "user_id": 5,
            "user_address": "test_address",
            "user_network": "testnet111",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:30:43.527Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    },
    {
        "lecture_id": 2,
        "user_id": 4,
        "lecture_title": "javascript2",
        "lecture_summary": "learn javascript",
        "lecture_introduction": "learning javascript",
        "instructor_introduction": "good at javascript",
        "lecture_url": "https://www.youtube.com/watch?v=4_WLS9Lj6n4&t=1s",
        "lecture_image": "no image",
        "lecture_price": 3,
        "created_at": "2022-09-08T18:12:31.452Z",
        "updated_at": "2022-09-08T18:12:31.453Z",
        "user": {
            "user_id": 4,
            "user_address": "test_address",
            "user_network": "testnet",
            "user_nickname": "havruta",
            "user_introduction": "dao",
            "created_at": "2022-09-08T16:29:03.969Z",
            "updated_at": "2022-09-08T23:25:10.805Z"
        }
    }
]
```

### 17. 강의 삭제하기

**Request**

Delete /lecture

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|lecture_id|숫자|Lecture 테이블 lecture_id|필수|

**Response**

응답은 다음과 같습니다.

1) 강의 등록한 사람이 요청을 보냈을 경우
상태코드 201과 "delete lecture success" 메시지로 응답합니다.

2) 강의 등록하지 않은 사람이 요청을 보냈을 경우
상태코드 403과 "you're not the author" 메시지로 응답합니다.

### 18. 강의 상세 정보 가져오기

**Request**

GET /lecture/detail

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|lecture_id|숫자|강의 제목|필수|

ex) /lecture/detail?lecture_id=1

**Response**

응답은 다음과 같습니다.

```
[
    {
        "lecture_id": 5,
        "user_id": 1,
        "lecture_title": "에피소드1.5: 거래 덩어리?! 비트코인 거래의 모든것 2장",
        "lecture_summary": "비트코인, 블록체인과 금융의 혁신 2장 👉",
        "lecture_introduction": "비트코인, 블록체인과 금융의 혁신 2장 \n발표자료 👉https://www.slideshare.net/secret/fJa...",
        "instructor_introduction": "noncenoncenoncenoncenoncenonce",
        "lecture_url": "https://youtu.be/icoQ7uJTGbU",
        "lecture_image": "http://img.youtube.com/vi/icoQ7uJTGbU/maxresdefault.jpg",
        "lecture_price": 10,
        "created_at": "2022-09-19T06:21:18.184Z",
        "updated_at": "2022-09-19T06:21:18.184Z",
        "user": {
            "user_id": 1,
            "user_address": "0xae88dfee2da3d2a46b2dafee0de2ee97dc8fa1b5",
            "user_network": "1001",
            "user_nickname": "문제",
            "user_introduction": "",
            "user_point": 5,
            "created_at": "2022-09-15T17:05:38.458Z",
            "updated_at": "2022-09-22T19:02:26.976Z"
        }
    }
]
```

### 19. 유저 수강 신청하기

**Request**

POST /userlecture

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|lecture_id|숫자|강의 제목|필수|

**Response**

응답은 다음과 같습니다.

상태코드 201과 "post userlecture success" 메시지로 응답합니다.

### 20. 유저가 강의 수강 신청했는지 데이터 불러오기

**Request**

GET /userlecture

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|lecture_id|숫자|강의 제목|필수|

ex)/userlecture?user_id=10&lecture_id=2

**Response**

응답은 다음과 같습니다.

1) 수강 신청한 기록이 있을 경우

```
[
    {
        "id": 3,
        "user_id": 10,
        "lecture_id": 2,
        "created_at": "2022-09-13T10:14:06.559Z",
        "updated_at": "2022-09-13T10:14:06.560Z"
    }
]
```

2) 수강 신청한 기록이 없을 경우

```
[]
```


### 21 마이페이지 

1. user 정보 불러오기 

GET: user/userinfo

Body

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|user_address|문자열|유저의 지갑 주소|필수|

ex)/user/userinfo?user_id=12

**Response**

응답은 다음과 같습니다.

```
[
{
"user_id": 11,
"user_address": "0x8f06fe2c39bd3655027f4331c7dc6d6660b1fa68",
"user_network": "8217",
"user_nickname": "0x8f06fe2c39bd3655027f4331c7dc6d6660b1fa68",
"user_introduction": "",
"created_at": "2022-09-09T23:54:07.676Z",
"updated_at": "2022-09-09T23:54:07.676Z"
}
]
```


2. 내가 쓴 게시글 목록 최신순으로 불러오기 

GET: user/userarticle

Body

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|article_id|숫자|게시글 id|필수|
|article_content|문자열|게시글 내용|필수|

ex)/user/userarticle?user_id=14

**Response**

응답은 다음과 같습니다.

```
[
{
"article_id": 56,
"article_content": "되나요?",
"comment_count": 0,
"like_count": 0,
"user_id": 14,
"created_at": "2022-09-17T21:58:02.737Z",
"updated_at": "2022-09-17T21:58:02.738Z",
"user": {
"user_id": 14,
"user_address": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_network": "8217",
"user_nickname": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_introduction": "",
"created_at": "2022-09-13T14:37:04.594Z",
"updated_at": "2022-09-20T13:54:16.006Z"
}
},
{
"article_id": 55,
"article_content": "된다!!!",
"comment_count": 2,
"like_count": 0,
"user_id": 14,
"created_at": "2022-09-15T11:58:37.230Z",
"updated_at": "2022-09-15T12:17:03.795Z",
"user": {
"user_id": 14,
"user_address": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_network": "8217",
"user_nickname": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_introduction": "",
"created_at": "2022-09-13T14:37:04.594Z",
"updated_at": "2022-09-20T13:54:16.006Z"
}
},
]
```

3. 내가 쓴 댓글 목록 최신순으로 불러오기 

GET: user/usercomment

Body

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|comment_content|문자열|게시글 내용|필수|

ex)/user/usercomment?user_id=14

**Response**

응답은 다음과 같습니다.

```
[
{
"id": 36,
"user_id": 14,
"article_id": 55,
"comment_content": "된다!!!!!",
"created_at": "2022-09-15T11:59:09.218Z",
"updated_at": "2022-09-15T11:59:09.218Z",
"user": {
"user_id": 14,
"user_address": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_network": "8217",
"user_nickname": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_introduction": "",
"created_at": "2022-09-13T14:37:04.594Z",
"updated_at": "2022-09-20T13:54:16.006Z"
}
},
{
"id": 35,
"user_id": 14,
"article_id": 55,
"comment_content": "댓글도 여전히 될까?",
"created_at": "2022-09-15T11:59:02.454Z",
"updated_at": "2022-09-15T11:59:02.455Z",
"user": {
"user_id": 14,
"user_address": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_network": "8217",
"user_nickname": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_introduction": "",
"created_at": "2022-09-13T14:37:04.594Z",
"updated_at": "2022-09-20T13:54:16.006Z"
}
},
{
"id": 34,
"user_id": 14,
"article_id": 35,
"comment_content": "아 조건문 어떻게 하냐고!",
"created_at": "2022-09-15T09:22:50.100Z",
"updated_at": "2022-09-15T09:22:50.101Z",
"user": {
"user_id": 14,
"user_address": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_network": "8217",
"user_nickname": "0x1327570966b080467d59ca8a41245211247f8e26",
"user_introduction": "",
"created_at": "2022-09-13T14:37:04.594Z",
"updated_at": "2022-09-20T13:54:16.006Z"
}
},
]
```

4. 내가 신청한 강의목록 불러오기 

GET: user/userlecture

Body

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|
|lecture_id|숫자|강의 제목|필수|
|lecture_url|문자열|강의 주소|필수|


ex)/user/userlecture?user_id=12

**Response**

응답은 다음과 같습니다.

```
[
{
"lecture_id": 35,
"user_id": 12,
"lecture_title": "eweeweeweeweeweeweeweewe",
"lecture_summary": "eweeweeweeweeweeweeweeweeweeweewe",
"lecture_introduction": "eweeweeweeweeweeweeweeweeweewe",
"instructor_introduction": "eweeweeweeweeweeweeweeweeweeweeweeweeweeweeweeweeweeweeweewe",
"lecture_url": "https://youtu.be/woXdiyezCPA",
"lecture_image": "http://img.youtube.com/vi/woXdiyezCPA/maxresdefault.jpg",
"lecture_price": 343,
"created_at": "2022-09-14T07:45:19.436Z",
"updated_at": "2022-09-14T07:45:19.437Z",
"user": {
"user_id": 12,
"user_address": "0xae88dfee2da3d2a46b2dafee0de2ee97dc8fa1b5",
"user_network": "1001",
"user_nickname": "띠용",
"user_introduction": "",
"created_at": "2022-09-09T23:55:36.480Z",
"updated_at": "2022-09-15T16:56:55.338Z"
}
},
{
"lecture_id": 34,
"user_id": 12,
"lecture_title": "ddddddddddddddddd",
"lecture_summary": "ddddddddddddddddd",
"lecture_introduction": "ddddddddddddddddddddddddddddddddddddddddddddddddddd",
"instructor_introduction": "ddddddddddddddddddddddddddddddddddddddddddddddddddd",
"lecture_url": "https://youtu.be/woXdiyezCPA",
"lecture_image": "http://img.youtube.com/vi/woXdiyezCPA/maxresdefault.jpg",
"lecture_price": 3333,
"created_at": "2022-09-14T07:44:41.518Z",
"updated_at": "2022-09-14T07:44:41.519Z",
"user": {
"user_id": 12,
"user_address": "0xae88dfee2da3d2a46b2dafee0de2ee97dc8fa1b5",
"user_network": "1001",
"user_nickname": "띠용",
"user_introduction": "",
"created_at": "2022-09-09T23:55:36.480Z",
"updated_at": "2022-09-15T16:56:55.338Z"
}
},
]
```

### 22. nft 민팅

**Request**

POST /nft

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|recipient|문자열|nft 받을 계정 주소|필수|
|nft_price|숫자|nft 가격|필수|

**Response**

응답은 다음과 같습니다.

1) 토큰 잔액이 충분해서 nft 민팅에 성공했을 경우
상태코드 201과 "mint nft success" 메시지로 응답합니다.

2) 토큰 잔액이 부족할 경우
상태코드 403과 "insufficient token balance" 메시지로 응답합니다.

### 23. 유저가 수강신청한 강의 목록 가져오기

**Request**

GET /user/userclass

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|

ex) /user/userclass?user_id=9

**Response**

응답은 다음과 같습니다.

```
[
    {
        "id": 20,
        "user_id": 9,
        "lecture_id": 14,
        "created_at": "2022-09-26T05:22:59.365Z",
        "updated_at": "2022-09-26T05:22:59.366Z",
        "lecture": {
            "lecture_id": 14,
            "user_id": 1,
            "lecture_title": "Probabilistic Python: An Introduction to Bayesian Modeling with PyM || Chris Fonnesbeck",
            "lecture_summary": "Bayesian statistical methods offer a powerful set of tools to tackle a wide variety of data science problems. In addition,",
            "lecture_introduction": "else {\n      const walletState = window.klaytn.publicConfigStore.getState();\n      if (walletState.isUnlocked === false) {\n        setIsLoading(false);\n        window.klaytn.enable();\n        return notification['info']({\n          message: '지갑이 잠겨있습니다.',\n          description: '이 강의를 수강하시려면 먼저 지갑의 잠금을 해제해주세요.',\n        });\n      }",
            "instructor_introduction": "else {\n      const walletState = window.klaytn.publicConfigStore.getState();\n      if (walletState.isUnlocked === false) {\n        setIsLoading(false);\n        window.klaytn.enable();\n        return notification['info']({\n          message: '지갑이 잠겨있습니다.',\n          description: '이 강의를 수강하시려면 먼저 지갑의 잠금을 해제해주세요.',\n        });\n      }",
            "lecture_url": "https://youtu.be/woXdiyezCPA",
            "lecture_image": "http://img.youtube.com/vi/woXdiyezCPA/maxresdefault.jpg",
            "lecture_price": 0,
            "created_at": "2022-09-23T07:11:47.554Z",
            "updated_at": "2022-09-23T07:11:47.555Z"
        }
    },
    {
        "id": 10,
        "user_id": 9,
        "lecture_id": 6,
        "created_at": "2022-09-22T08:04:56.390Z",
        "updated_at": "2022-09-22T08:04:56.391Z",
        "lecture": {
            "lecture_id": 6,
            "user_id": 6,
            "lecture_title": "코딩으로 게임 만들기 1탄 | 자바스크립트 무료 강의 | 슈팅게임 같이 자바스크립트로 만들어 봐요!",
            "lecture_summary": "게임만들기 자바스크립트~~",
            "lecture_introduction": "딩으로 게임 만들기 1탄 | 자바스크립트 무료 강의 | 슈팅게임 같이 자바스크립트로 만들어 봐요!딩으로 게임 만들기 1탄 | 자바스크립트 무료 강의 | 슈팅게임 같이 자바스크립트로 만들어 봐요!딩으로 게임 만들기 1탄 | 자바스크립트 무료 강의 | 슈팅게임 같이 자바스크립트로 만들어 봐요!",
            "instructor_introduction": "딩으로 게임 만들기 1탄 | 자바스크립트 무료 강의 | 슈팅게임 같이 자바스크립트로 만들어 봐요!딩으로 게임 만들기 1탄 | 자바스크립트 무료 강의 | 슈팅게임 같이 자바스크립트로 만들어 봐요!딩으로 게임 만들기 1탄 | 자바스크립트 무료 강의 | 슈팅게임 같이 자바스크립트로 만들어 봐요!딩으로 게임 만들기 1탄 | 자바스크립트 무료 강의 | 슈팅게임 같이 자바스크립트로 만들어 봐요!",
            "lecture_url": "https://youtu.be/TJmvuyt6tT8",
            "lecture_image": "https://i.ytimg.com/vi/TJmvuyt6tT8/mqdefault.jpg",
            "lecture_price": 10,
            "created_at": "2022-09-19T08:39:34.534Z",
            "updated_at": "2022-09-19T08:39:34.535Z"
        }
    }
]
```