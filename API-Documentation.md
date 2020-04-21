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
Response
```json

```



## Questionnaire
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/questionnaire` | POST   | 질문지 보내기                                          |
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/questionnaire/{questionnaireId}` | GET    | 질문지 보기                                           |
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/questionnaire/{questionnaireId}` | PUT    | 질문지에 답변하기                                         |



Request
```json
{
    "templates": [

```
Response
```json

```

| Command | Method | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| Create  | POST   | /api/v0/plans    | Allows for the creation of a new plan based on passed parameters |
### Create
A call to this API method will result in the creation of a new plan according to the arguments passed in the request body.  The format of the arguments in the request body is JSON.  The "template_id" field takes in the id of one of the templates, which will be viewable from the Templates/index API method.  The title will be the title given to the plan.  The email passed, if a user exists on the tool with that email, will be used to determine the owner of the newly created plan.  That user must be from the same organisation as the one using the API, or an error will be generated.  If there is no user on the tool with that email, the plan will be created, and and invitation email will be generated and sent to them.  The request body takes the following form:
```javascript
{
    "template_id": <integer>,
    "plan":{
        "title": <string>,
        "email": <string>
    }
}
```
The response to this call will return some metadata about the newly created plan:
```javascript
{
    "plan": {
        "title":       <string>,
        "template":    <string>,
        "created_by":  <string>,
        "id":          <integer>,
        "created_at":  <datetime>
    }
}
```

## Statistics
| Command           | Method | Route                                | Description                                |
|-------------------|--------|--------------------------------------|--------------------------------------------|
| users_joined      | GET    | /api/v0/statistics/users_joined      | Number of users who have joined your organisation|
| using_template    | GET    | /api/v0/statistics/using_template    | Number of plans based off of un-customized templates your organisation has created |
| plans_by_template | GET    | /api/v0/statistics/plans_by_template | Number of plans created by your organisation's users, sorted by template|
| plans             | GET    | /api/v0/statistics/plans             | Generic metadata about all plans created by all users from your organisation |

All methods from the statistics endpoint will take additional arguments as query string in order to limit the dates between which the statistic is calculated.  Two arguments are accepted, both in the format of dates of the form YYYY-MM-DD, for example, 2017-04-01.  Arguments accepted are:
 - start_date
 - end_date

### Users Joined
This API method returns the number of users who have joined your organisation.  Return format is:
```javascript
{
    "users_joined":  <integer>
}
```

### Using Template
This API method returns the number of plans created, by any user of the tool, based on templates created by your organisation.  The return format is:
```javascript
{
    "templates": [
    {
        "template_name":  <string>
        "template_id":    <integer>
        "template_uses":  <integer>
    },
    {...}
    ]
}
```

### Plans By Template
This API method returns the number of plans created, by users of your organisation, ordered by template.  The return format is:
```javascript
{
    "templates": [
    {
        "template_name":  <string>
        "template_id":    <integer>
        "template_uses":  <integer>
    },
    {...}
    ]
}
```

