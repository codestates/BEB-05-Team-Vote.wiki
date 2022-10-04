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
            "user_id": 6,
            "user_address": "0xe8cf73e4e60c7fbc60a7d5931009abbae21b8465",
            "user_nickname": "Sam Yoon",
            "user_introduction": "I'm Sam Yoon!"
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
            "user_id": 6,
            "user_address": "0xe8cf73e4e60c7fbc60a7d5931009abbae21b8465",
            "user_nickname": "Sam Yoon",
            "user_introduction": "I'm Sam Yoon!"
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
        "user_nickname": "Sam Yoon",
        "user_introduction": "I'm Sam Yoon!"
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
        "article_id": 155,
        "user_id": 5,
        "article_content": "ㄴㅇㅁㅇ",
        "comment_count": 1,
        "like_count": 0,
        "created_at": "2022-09-30T16:53:47.226Z",
        "user": {
            "user_nickname": "코린이"
        }
    },
    {
        "article_id": 118,
        "user_id": 6,
        "article_content": "온라인으로 코딩테스트 스터디 같이 하실 분 계신가요?",
        "comment_count": 0,
        "like_count": 3,
        "created_at": "2022-09-28T18:42:49.154Z",
        "user": {
            "user_nickname": "Sam Yoon"
        }
    },
    {
        "article_id": 113,
        "user_id": 8,
        "article_content": "플러터에 관심이 많이 생겼는데, 플러터 강의도 있었으면 좋겠네요. 혹시 강의 계획 있으신 분 있나요? 만들어주세요! 강의 나오면 제가 수강합니다. 🔥🔥🔥",
        "comment_count": 0,
        "like_count": 3,
        "created_at": "2022-09-27T14:21:39.015Z",
        "user": {
            "user_nickname": "월터"
        }
    },
    {
        "article_id": 112,
        "user_id": 5,
        "article_content": "10월 부터 8주 동안 '클린코드' 책 같이 읽어봐요 📖 사놓고 읽지 않아서 책장에만 있던 클린코드 책..\n8주동안 같이 읽어봐요!",
        "comment_count": 0,
        "like_count": 3,
        "created_at": "2022-09-27T13:01:01.769Z",
        "user": {
            "user_nickname": "코린이"
        }
    },
    {
        "article_id": 111,
        "user_id": 5,
        "article_content": "안녕하세요 :)\n강남역 근처에서 함께 스터디(모각코)할 스터디원을 추가 모집합니다.\n현재 6주 동안 진행하였고 함께 했던 스터디원이 이직에 성공하시면서 공석이 생겨 추가 모집을 하게 되었습니다. 참여를 원하신다면 아래 이메일로 연락주세요!\nabc@havruta.guru",
        "comment_count": 1,
        "like_count": 2,
        "created_at": "2022-09-27T13:00:39.919Z",
        "user": {
            "user_nickname": "코린이"
        }
    },
    {
        "article_id": 110,
        "user_id": 5,
        "article_content": "무료 강의 감사합니다! 채고에요!! 이해 쏙쏙 👍👍👍",
        "comment_count": 1,
        "like_count": 1,
        "created_at": "2022-09-27T12:59:12.034Z",
        "user": {
            "user_nickname": "코린이"
        }
    },
    {
        "article_id": 109,
        "user_id": 5,
        "article_content": "너무 좋은강의 입니다. 옛날에 잠시 배운 웹공부인데 안드로이드에서도 udf가 점점 도입되고있어서 다시 들으러 왔네요 너무 명강의라 참고하기 너무 좋습니다 감사합니다",
        "comment_count": 0,
        "like_count": 1,
        "created_at": "2022-09-27T12:58:40.142Z",
        "user": {
            "user_nickname": "코린이"
        }
    }
]
```

2) 추천 순 응답은 다음과 같습니다. (like_count 높은 순 정렬)

```
[
    {
        "article_id": 118,
        "user_id": 6,
        "article_content": "온라인으로 코딩테스트 스터디 같이 하실 분 계신가요?",
        "comment_count": 0,
        "like_count": 3,
        "created_at": "2022-09-28T18:42:49.154Z",
        "user": {
            "user_nickname": "Sam Yoon"
        }
    },
    {
        "article_id": 113,
        "user_id": 8,
        "article_content": "플러터에 관심이 많이 생겼는데, 플러터 강의도 있었으면 좋겠네요. 혹시 강의 계획 있으신 분 있나요? 만들어주세요! 강의 나오면 제가 수강합니다. 🔥🔥🔥",
        "comment_count": 0,
        "like_count": 3,
        "created_at": "2022-09-27T14:21:39.015Z",
        "user": {
            "user_nickname": "월터"
        }
    },
    {
        "article_id": 112,
        "user_id": 5,
        "article_content": "10월 부터 8주 동안 '클린코드' 책 같이 읽어봐요 📖 사놓고 읽지 않아서 책장에만 있던 클린코드 책..\n8주동안 같이 읽어봐요!",
        "comment_count": 0,
        "like_count": 3,
        "created_at": "2022-09-27T13:01:01.769Z",
        "user": {
            "user_nickname": "코린이"
        }
    },
    {
        "article_id": 111,
        "user_id": 5,
        "article_content": "안녕하세요 :)\n강남역 근처에서 함께 스터디(모각코)할 스터디원을 추가 모집합니다.\n현재 6주 동안 진행하였고 함께 했던 스터디원이 이직에 성공하시면서 공석이 생겨 추가 모집을 하게 되었습니다. 참여를 원하신다면 아래 이메일로 연락주세요!\nabc@havruta.guru",
        "comment_count": 1,
        "like_count": 2,
        "created_at": "2022-09-27T13:00:39.919Z",
        "user": {
            "user_nickname": "코린이"
        }
    },
    {
        "article_id": 110,
        "user_id": 5,
        "article_content": "무료 강의 감사합니다! 채고에요!! 이해 쏙쏙 👍👍👍",
        "comment_count": 1,
        "like_count": 1,
        "created_at": "2022-09-27T12:59:12.034Z",
        "user": {
            "user_nickname": "코린이"
        }
    },
    {
        "article_id": 109,
        "user_id": 5,
        "article_content": "너무 좋은강의 입니다. 옛날에 잠시 배운 웹공부인데 안드로이드에서도 udf가 점점 도입되고있어서 다시 들으러 왔네요 너무 명강의라 참고하기 너무 좋습니다 감사합니다",
        "comment_count": 0,
        "like_count": 1,
        "created_at": "2022-09-27T12:58:40.142Z",
        "user": {
            "user_nickname": "코린이"
        }
    },
    {
        "article_id": 155,
        "user_id": 5,
        "article_content": "ㄴㅇㅁㅇ",
        "comment_count": 1,
        "like_count": 0,
        "created_at": "2022-09-30T16:53:47.226Z",
        "user": {
            "user_nickname": "코린이"
        }
    }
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
        "article_id": 155,
        "user_id": 5,
        "article_content": "ㄴㅇㅁㅇ",
        "comment_count": 1,
        "like_count": 0,
        "created_at": "2022-09-30T16:53:47.226Z",
        "user": {
            "user_nickname": "코린이"
        },
        "comments": [
            {
                "id": 113,
                "comment_content": "ㄴㅁㅇㄴㅁ",
                "created_at": "2022-09-30T16:53:50.847Z",
                "user": {
                    "user_id": 5,
                    "user_nickname": "코린이"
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
        "id": 113,
        "article_id": 155,
        "user_id": 5,
        "comment_content": "ㄴㅁㅇㄴㅁ",
        "created_at": "2022-09-30T16:53:50.847Z",
        "user": {
            "user_nickname": "코린이"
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
        "lecture_id": 35,
        "lecture_title": "하브루타 DAO 시연 영상",
        "lecture_image": "http://img.youtube.com/vi/JYMnGRqSQsM/maxresdefault.jpg",
        "lecture_price": 0,
        "user": {
            "user_id": 14,
            "user_nickname": "Jaden1"
        }
    },
    {
        "lecture_id": 34,
        "lecture_title": "하브루타 DAO 발표 영상",
        "lecture_image": "http://img.youtube.com/vi/A3ZG5HiVyUU/maxresdefault.jpg",
        "lecture_price": 10,
        "user": {
            "user_id": 14,
            "user_nickname": "Jaden1"
        }
    },
    {
        "lecture_id": 33,
        "lecture_title": "블록체인 기술이 꿈꾸는 미래 시장 거래 시스템의 변화",
        "lecture_image": "http://img.youtube.com/vi/W-ZARauLKc8/maxresdefault.jpg",
        "lecture_price": 0,
        "user": {
            "user_id": 1,
            "user_nickname": "Jaden"
        }
    },
    {
        "lecture_id": 32,
        "lecture_title": "토스ㅣSLASH 21 - 프론트엔드 웹 서비스에서 우아하게 비동기 처리하기",
        "lecture_image": "http://img.youtube.com/vi/FvRtoViujGg/maxresdefault.jpg",
        "lecture_price": 10,
        "user": {
            "user_id": 6,
            "user_nickname": "Sam Yoon"
        }
    },
    {
        "lecture_id": 31,
        "lecture_title": "NFT가 미래를 바꿀 방법, DAO에 있다? 기업의 미래, DAO 총정리!",
        "lecture_image": "http://img.youtube.com/vi/GNIH44WC-ao/maxresdefault.jpg",
        "lecture_price": 15,
        "user": {
            "user_id": 1,
            "user_nickname": "Jaden"
        }
    },
    {
        "lecture_id": 30,
        "lecture_title": "[블파스] 투자 DAO | 한서희",
        "lecture_image": "http://img.youtube.com/vi/asPEIhl8_R8/maxresdefault.jpg",
        "lecture_price": 3,
        "user": {
            "user_id": 1,
            "user_nickname": "Jaden"
        }
    },
    {
        "lecture_id": 29,
        "lecture_title": "AI가 나 대신 코딩을? 깃헙 'Copilot' 을 사용해봤다!",
        "lecture_image": "http://img.youtube.com/vi/x_Yw2f161CU/maxresdefault.jpg",
        "lecture_price": 0,
        "user": {
            "user_id": 1,
            "user_nickname": "Jaden"
        }
    },
    {
        "lecture_id": 28,
        "lecture_title": "코딩접어야겠습니다 만원짜리 AI가 더 코딩 잘함",
        "lecture_image": "http://img.youtube.com/vi/R-lIeSR8-hE/maxresdefault.jpg",
        "lecture_price": 8,
        "user": {
            "user_id": 1,
            "user_nickname": "Jaden"
        }
    },
    {
        "lecture_id": 27,
        "lecture_title": "위 수식이 틀린 이유를 설명해보십쇼 (개발면접타임)",
        "lecture_image": "http://img.youtube.com/vi/-GsrYvZoAdA/maxresdefault.jpg",
        "lecture_price": 12,
        "user": {
            "user_id": 1,
            "user_nickname": "Jaden"
        }
    },
    {
        "lecture_id": 26,
        "lecture_title": "효율적인 테스트 코드 작성법",
        "lecture_image": "http://img.youtube.com/vi/gs1qM1TF5zA/maxresdefault.jpg",
        "lecture_price": 10,
        "user": {
            "user_id": 1,
            "user_nickname": "Jaden"
        }
    },
    {
        "lecture_id": 25,
        "lecture_title": "React Query와 상태관리 :: 2월 우아한테크세미나",
        "lecture_image": "http://img.youtube.com/vi/MArE6Hy371c/maxresdefault.jpg",
        "lecture_price": 20,
        "user": {
            "user_id": 6,
            "user_nickname": "Sam Yoon"
        }
    },
    {
        "lecture_id": 24,
        "lecture_title": "토스ㅣSLASH 21 - 실무에서 바로 쓰는 Frontend Clean Code",
        "lecture_image": "http://img.youtube.com/vi/edWbHp_k_9Y/maxresdefault.jpg",
        "lecture_price": 0,
        "user": {
            "user_id": 1,
            "user_nickname": "Jaden"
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
        "lecture_id": 35,
        "lecture_title": "하브루타 DAO 시연 영상",
        "lecture_image": "http://img.youtube.com/vi/JYMnGRqSQsM/maxresdefault.jpg",
        "lecture_price": 0,
        "user": {
            "user_id": 14,
            "user_nickname": "Jaden1"
        }
    },
    {
        "lecture_id": 34,
        "lecture_title": "하브루타 DAO 발표 영상",
        "lecture_image": "http://img.youtube.com/vi/A3ZG5HiVyUU/maxresdefault.jpg",
        "lecture_price": 10,
        "user": {
            "user_id": 14,
            "user_nickname": "Jaden1"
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
        "lecture_id": 35,
        "user_id": 14,
        "lecture_title": "하브루타 DAO 시연 영상",
        "lecture_summary": "코드스테이츠 BEB 5기  파이널 프로젝트  7팀 Team Vote 하브루타 DAO 시연 영상  자막을 켜고 시청해 주세요.",
        "lecture_introduction": "코드스테이츠 BEB 5기 \n파이널 프로젝트  7팀 Team Vote 하브루타 DAO 시연 영상\n\n자막을 켜고 시청해 주세요.",
        "instructor_introduction": "코드스테이츠 BEB 5기 \n파이널 프로젝트  7팀 Team Vote",
        "lecture_url": "https://youtu.be/JYMnGRqSQsM",
        "lecture_image": "http://img.youtube.com/vi/JYMnGRqSQsM/maxresdefault.jpg",
        "lecture_price": 0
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


### 21. 내가 쓴 게시글 목록 최신순으로 불러오기 

**Request**

GET: user/userarticle

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|

ex)/user/userarticle?user_id=14

**Response**

응답은 다음과 같습니다.

```
[
    {
        "article_id": 118,
        "user_id": 6,
        "article_content": "온라인으로 코딩테스트 스터디 같이 하실 분 계신가요?",
        "comment_count": 0,
        "like_count": 3,
        "created_at": "2022-09-28T18:42:49.154Z"
    }
]
```

### 22. 내가 쓴 댓글 목록 최신순으로 불러오기 

GET: user/usercomment

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|

ex)/user/usercomment?user_id=14

**Response**

응답은 다음과 같습니다.

```
[
    {
        "id": 96,
        "article_id": 110,
        "user_id": 6,
        "comment_content": "최고!!👍",
        "created_at": "2022-09-27T13:05:14.103Z"
    }
]
```

### 23. 내가 등록한 강의목록 불러오기 

GET: user/userlecture

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_id|숫자|User 테이블 user_id|필수|

ex)/user/userlecture?user_id=12

**Response**

응답은 다음과 같습니다.

```
[
    {
        "lecture_id": 32,
        "lecture_image": "http://img.youtube.com/vi/FvRtoViujGg/maxresdefault.jpg",
        "lecture_title": "토스ㅣSLASH 21 - 프론트엔드 웹 서비스에서 우아하게 비동기 처리하기",
        "lecture_price": 10
    },
    {
        "lecture_id": 25,
        "lecture_image": "http://img.youtube.com/vi/MArE6Hy371c/maxresdefault.jpg",
        "lecture_title": "React Query와 상태관리 :: 2월 우아한테크세미나",
        "lecture_price": 20
    }
]
```

### 24. nft 민팅

**Request**

POST /nft

Body

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|recipient|문자열|nft 받을 계정 주소|필수|

**Response**

응답은 다음과 같습니다.

1) 토큰 잔액이 충분해서 nft 민팅에 성공했을 경우
상태코드 201과 "mint nft success" 메시지로 응답합니다.

2) 토큰 잔액이 부족할 경우
상태코드 403과 "insufficient token balance" 메시지로 응답합니다.

### 25. 유저가 수강신청한 강의 목록 가져오기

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
        "lecture": {
            "lecture_id": 33,
            "lecture_image": "http://img.youtube.com/vi/W-ZARauLKc8/maxresdefault.jpg",
            "lecture_title": "블록체인 기술이 꿈꾸는 미래 시장 거래 시스템의 변화",
            "lecture_price": 0
        }
    },
    {
        "lecture": {
            "lecture_id": 32,
            "lecture_image": "http://img.youtube.com/vi/FvRtoViujGg/maxresdefault.jpg",
            "lecture_title": "토스ㅣSLASH 21 - 프론트엔드 웹 서비스에서 우아하게 비동기 처리하기",
            "lecture_price": 10
        }
    }
]
```

### 26. 유저의 nft balance 조회하기

**Request**

GET /nft

Parameter

|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_address|문자열|유저의 지갑 주소|필수|

ex) /nft?user_address=0x...

**Response**

응답은 다음과 같습니다.

```
16
```