# 피드 생성 `POST /feeds`

## Request

### URL

```http
POST /feeds HTTP/1.1
Host: api.outstagram.com
Authorization: Bearer ${ACCESS_TOKEN}
```

### Path Variable

Name | Type | Description | Required
--|--|--|--
imageUrl | String | 이미지 URL | O
content | String | 내용 | O
position | String | 위치 | X
tag | String | 사용자 태그 | X

## Response

Name | Type | Description | Required
--|--|--|--
