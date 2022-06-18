# 피드 그리드 조회 `GET /feeds/grid`

## Request

### URL

```http
GET /feeds/grid HTTP/1.1
Host: api.outstagram.com
Authorization: Bearer ${ACCESS_TOKEN}
```

### Path Variable

Name | Type | Description | Required
--|--|--|--

## Response

Name | Type | Description | Required
--|--|--|--
images | List<Image> | 이미지 | O

**Image**

Name | Type | Description | Required
--|--|--|--
width | Integer | 가로 픽셀 수 | O
height | Integer | 세로 픽셀 수 | O
url | String | 이미지 URL | O



