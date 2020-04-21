# 너나알아 API 명세

## Table of Contents
0. [SHARED HEADERS](#shared-headers)

1. [USER](#user)
2. [QUESTION](#question)
3. [QUESTIONNAIRE](#questionnaire)
4. [FRIEND](#friend)

## Shared Headers
로그인 없이 이용할 수 있는 API : 넣어줄 헤더값 없음.
- POST /user/email/sign_in 로그인(이메일)
- GET /user/social 소셜로그인(카카오/페이스북)
- POST /user/email/sign_up 회원가입(이메일)
- GET /user/password/email 비밀번호 재설정 이메일 보내기
- POST /user/password/email 재설정 이메일을 거쳐온 후 비번 재설정

그 외 로그인한 유저만 이용할 수 있는 API : 아래값들을 필수로 넣어주어야 함.
 - "id=<USER_ID>"
 - "token=<API_TOKEN>"

## User
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/user/bookmark` | GET    | 즐겨찾기한 질문들 보여주기                                            |

Response
```json
[
    {
        "id": "1156013062",
        "content": "가장 좋아하는 음식이 뭐야?",
        "category": "연인",
        "type": "주관식",
        "choices": null
    },
    {
        "id": "2091105911",
        "content": "사전투표했니?",
        "category": "친구",
        "type": "OX",
        "choices": null
    }
]
```
## Question
| Path    | Method | Description      |                                                                  |
|---------|--------|------------------|------------------------------------------------------------------|
| `/question/random` | GET   | 기본 세팅될 질문들    | default size=10 |

Request
```json
QueryParameter

?category=아빠&size=4
```

Response
```json
[
    {
        "id": null,
        "type": "주관식",
        "content": "절대로 되풀이하고 싶지 않은 일이 있어요?",
        "choices": null,
        "isBookmarked": false
    },
    {
        "id": null,
        "type": "주관식",
        "content": "아빠가 가장 인상깊게 본 영화는 무엇인가요?",
        "choices": null,
        "isBookmarked": false
    },
    {
        "id": null,
        "type": "주관식",
        "content": "즐겨 듣는 음악은 뭐에요?",
        "choices": null,
        "isBookmarked": false
    },
    {
        "id": null,
        "type": "주관식",
        "content": "어린시절 아빠의 별명은 무엇이 었나요?",
        "choices": null,
        "isBookmarked": false
    }
]
```

## Questionnaire
- completeFlag : 문제지 첫 생성시 false. 유저가 등록한 답변이 문제의 개수와 일치하게 되면 true 로 바뀜
- createdAt: 문제지 생성한 날짜
- updatedAt: 유저가 답변을 등록한 가장 최근의 날짜
- answeredAt: 문제지 답변을 완료하여 전송을 누른 날짜
(답변을 모두 해야만 전송할 수 있는지에 대해서는 미정)

| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/questionnaire` | POST   | 질문지 보내기                                          |

Request
```json
{
  "category": "동생",
  "createdAt": "2020-04-17T05:14:43.856Z",
  "questions": {
      "1": {
	  "type": "OX",
	  "content": "엄마가 아빠보다 더 좋다"
      },
      "2": {
	  "type": "주관식",
	  "content": "요새 제일 큰 고민이 뭐야?"
      },
      "3": {
	  "type": "객관식",
	  "content": "내가 선물을 준다면 가장 받고 싶은 선물은?",
	  "choices": {
	      "a": "명품",
	      "b": "현금",
	      "c": "내가 쓴 손편지",
	      "d": "나의 진실한 마음"
	  }
      }
  },
  "receiverId": "5e993a2e91b0386c2dab9807"
}
```

Response
```json
{
  "id": "string",
  "category": "동생",
  "createUserId": "5e99327591b0386c2dab9800",
  "createUserName": "테스트1",
  "receiverId": "5e993a2e91b0386c2dab9807",
  "receiverName": "테스트2",
  "createdAt": "2020-04-17T05:14:43.856Z",
  "questions": {
    "1": {
      "id": null,
      "type": "OX",
      "content": "엄마가 아빠보다 더 좋다",
      "choices": null,
      "isBookmarked": false
    },
    "2": {
      "id": "string",
      "type": "주관식",
      "content": "요새 제일 큰 고민이 뭐야?",
      "choices": null,
      "isBookmarked": true
    },
    "3": {
      "id": "string",
      "type": "객관식",
      "content": "내가 선물을 준다면 가장 받고 싶은 선물은?",
      "choices": {
        "a": "명품",
	"b": "현금",
	"c": "내가 쓴 손편지",
	"d": "나의 진실한 마음"
      },
      "isBookmarked": true
    }
  },
  "answers": null,
  "completeFlag": false,
  "updatedAt": null,
  "answeredAt": null
}
```
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/questionnaire/{questionnaireId}` | PUT    | 질문지에 답변하기                              |

Request
```json
{
  "answers": {
    "1": "O",
    "2": "고민고민"
  },
  "updatedAt": "2020-04-21T01:08:25.446Z"
}
```
Response
```json
{
  "id": "string",
  "category": "동생",
  "createUserId": "5e99327591b0386c2dab9800",
  "createUserName": "테스트1",
  "receiverId": "5e993a2e91b0386c2dab9807",
  "receiverName": "테스트2",
  "createdAt": "2020-04-17T05:14:43.856Z",
  "questions": {
    "1": {
      "id": null,
      "type": "OX",
      "content": "엄마가 아빠보다 더 좋다",
      "choices": null,
      "isBookmarked": false
    },
    "2": {
      "id": "string",
      "type": "주관식",
      "content": "요새 제일 큰 고민이 뭐야?",
      "choices": null,
      "isBookmarked": true
    },
    "3": {
      "id": "string",
      "type": "객관식",
      "content": "내가 선물을 준다면 가장 받고 싶은 선물은?",
      "choices": {
        "a": "명품",
	"b": "현금",
	"c": "내가 쓴 손편지",
	"d": "나의 진실한 마음"
      },
      "isBookmarked": true
    }
  },
  "answers": {
    "1": "O",
    "2": "고민고민"
  },
  "completeFlag": false,
  "updatedAt": "2020-04-21T01:08:25.446Z",
  "answeredAt": null
}
```
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/questionnaire/{questionnaireId}` | GET    | 질문지 보기                                           |

Response
```json
{
  "id": "string",
  "category": "동생",
  "createUserId": "5e99327591b0386c2dab9800",
  "createUserName": "테스트1",
  "receiverId": "5e993a2e91b0386c2dab9807",
  "receiverName": "테스트2",
  "createdAt": "2020-04-17T05:14:43.856Z",
  "questions": {
    "1": {
      "id": null,
      "type": "OX",
      "content": "엄마가 아빠보다 더 좋다",
      "choices": null,
      "isBookmarked": false
    },
    "2": {
      "id": "string",
      "type": "주관식",
      "content": "요새 제일 큰 고민이 뭐야?",
      "choices": null,
      "isBookmarked": true
    },
    "3": {
      "id": "string",
      "type": "객관식",
      "content": "내가 선물을 준다면 가장 받고 싶은 선물은?",
      "choices": {
        "a": "명품",
	"b": "현금",
	"c": "내가 쓴 손편지",
	"d": "나의 진실한 마음"
      },
      "isBookmarked": true
    }
  },
  "answers": {
    "1": "O",
    "2": "고민고민",
    "3": "2"
  },
  "completeFlag": true,
  "updatedAt": "2020-04-21T01:08:25.446Z",
  "answeredAt": null
}
```

## Statistics
| Command           | Method | Route                                | Description                                |
|-------------------|--------|--------------------------------------|--------------------------------------------|
| users_joined      | GET    | /api/v0/statistics/users_joined      | Number of users who have joined your organisation|
| using_template    | GET    | /api/v0/statistics/using_template    | Number of plans based off of un-customized templates your organisation has created |
| plans_by_template | GET    | /api/v0/statistics/plans_by_template | Number of plans created by your organisation's users, sorted by template|
| plans             | GET    | /api/v0/statistics/plans             | Generic metadata about all plans created by all users from your organisation |

