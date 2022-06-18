# 피드 수정 `PUT /feeds/{feedId}`

## Request

### URL

```http
POST /feeds/{feedId} HTTP/1.1
Host: api.outstagram.com
Authorization: Bearer ${ACCESS_TOKEN}
```

### Path Variable

Name | Type | Description | Required
--|--|--|--
content | String | 내용 | O
position | String | 위치 | X
tag | String | 사용자 태그 | X

## Response

Name | Type | Description | Required
--|--|--|--
