# 로그아웃 `POST /logout`

## Request

### URL

```http
POST /logout HTTP/1.1
Host: api.outstagram.com
Authorization: Bearer ${ACCESS_TOKEN}
```

### Request Body

Name | Type | Description | Required
--|--|--|--
userId | String | 사용자 ID | O

## Response

Name | Type | Description | Required
--|--|--|--
status | Integer | HTTP 상태코드 | O
message | String | HTTP 요청에 대한 처리 결과 메시지 | O
data | Object | 응답 데이터 | X