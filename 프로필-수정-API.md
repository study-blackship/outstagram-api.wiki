# 프로필 조회 `GET /users/{userId}`

## Request

### URL

```http
GET /users/{userId} HTTP/1.1
Host: api.outstagram.com
Authorization: Bearer ${ACCESS_TOKEN}
```

### Path Variable

Name | Type | Description | Required
--|--|--|--
userId | String | 사용자 ID | O

### Request Body

Name | Type | Description | Required
--|--|--|--
userImageUrl | String | 프로필 사진 | X
name | String | 사용자 이름 | O
website | String | 웹 사이트 | X
description | String | 소개글 | X
email | String | 이메일 | X
phone | String | 전화번호 | X
gender | String | 성별 (F: 여성, M: 남성, E: 그외) | X

## Response

Name | Type | Description | Required
--|--|--|--
