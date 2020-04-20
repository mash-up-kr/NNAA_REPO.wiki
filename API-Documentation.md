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
| `/user/bookmark` | GET    | 즐겨찾기한 질문들 보여주기                              |

Request
```json
{
    "templates": [
    {
        “organisation_name”:  <string>,
        “organisation_id”:    <integer>,
        "is_funder":          <boolean>,
        “organisation_templates”: [
        {
            “title”:        <string>,
            “id”:           <integer>,
            "description":  <string>,
        },
        {...},
        ],
        "customized_templates": [
        {
            "title":             <string>,
            "id":                <integer>,
            "customization_of":  <integer>,
            "description":       <string>,
        },
        {...},
        ],
    }, 
    {...}
    ]
}
```
Response
```json
{
    "guidance_groups": [
    {
        "name":  <string>,
        "id":    <integer>,
        "optional":  <boolean>,
        "updated":   <datetime>,
        "guidances": [
        {
            "text":  <string>,
            "updated":  <datetime>,
            "themes": [
            {
                "title": <string>
            },
            {...}
            ]
        },
        {...}
        ]
    },
    {...}
    ]
}
```

## Plans
```json
[
  {
    "id": 71,
    "title": "Sample plan",
    "grant_number": null,
    "last_updated": "2019-10-15 22:30:42 UTC",
    "creation_date": "2019-10-02 22:21:30 UTC",
    "template": {
      "title": "NSF-GEN: Generic",
      "id": 187
    },
    "funder": {
      "name": "National Science Foundation (NSF)"
    },
    "principal_investigator": {
      "name": null,
      "email": null,
      "phone": null
    },
    "data_contact": {
      "name": null,
      "email": null,
      "phone": null
    },
    "users": [
      {
        "email": "tester@example.org"
      }
    ],
    "description": null,
    "plan_content": [
      {
        "title": "Data Management Plan",
        "description": null,
        "sections": [
          {
            "title": "Types of data produced",
            "description": null,
            "number": 1,
            "questions": [
              {
                "text": "<p>Types of data, samples, physical collections, software, curriculum materials, and other materials to be produced in the course of the project.</p>",
                "number": 1,
                "format": "Text area",
                "option_based": false,
                "themes": [
                  {
                    "theme": "Data collection"
                  }
                ],
                "answered": true,
                "answer": {
                  "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed fringilla ante eget lacus semper nec fermentum dolor lacinia. Cras ac risus sit amet eros faucibus fermentum nec at leo? Cras metus augue, vestibulum sit amet interdum in, semper in augue. Etiam nec laoreet dolor! Proin congue risus id leo vehicula semper. Suspendisse congue lectus ac libero condimentum pharetra? Etiam tortor nulla; bibendum condimentum ultrices vel, lacinia id nibh. Duis varius bibendum nisl, ut dictum odio hendrerit nec. In est ligula, egestas eu pretium id; euismod vel enim. Donec dapibus laoreet magna at euismod. Curabitur ipsum quam, placerat vel convallis id, ultrices eget enim. Phasellus ipsum lacus; placerat tincidunt dignissim ut, vulputate vel felis. Donec libero enim, lacinia faucibus adipiscing non; fermentum vitae turpis. Phasellus sed feugiat nisi?"
                }
              }
            ]
          },
          {
            "title": "Data and metadata standards ",
            "description": null,
            "number": 2,
            "questions": [
              {
                "text": "<p>Standards to be used for data and metadata format and content (where existing standards are absent or deemed inadequate, this should be documented along with any proposed solutions or remedies).</p>",
                "number": 1,
                "format": "Text area",
                "option_based": false,
                "themes": [
                  {
                    "theme": "Data format"
                  },
                  {
                    "theme": "Metadata & documentation"
                  }
                ],
                "answered": true,
                "answer": {
                  "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed fringilla ante eget lacus semper nec fermentum dolor lacinia. Cras ac risus sit amet eros faucibus fermentum nec at leo? Cras metus augue, vestibulum sit amet interdum in, semper in augue. Etiam nec laoreet dolor! Proin congue risus id leo vehicula semper. Suspendisse congue lectus ac libero condimentum pharetra? Etiam tortor nulla; bibendum condimentum ultrices vel, lacinia id nibh. Duis varius bibendum nisl, ut dictum odio hendrerit nec. In est ligula, egestas eu pretium id; euismod vel enim. Donec dapibus laoreet magna at euismod. Curabitur ipsum quam, placerat vel convallis id, ultrices eget enim. Phasellus ipsum lacus; placerat tincidunt dignissim ut, vulputate vel felis. Donec libero enim, lacinia faucibus adipiscing non; fermentum vitae turpis. Phasellus sed feugiat nisi?"
                }
              }
            ]
          }
        ]
      }
    ]
  }
]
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

