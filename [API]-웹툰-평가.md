## 웹툰 평가

로그인 한 유저는 자신이 본 웹툰에 대해 1~5점 사이로 평가를 남길 수 있습니다.

별을 클릭하면 해당 별에 해당하는 만큼 평가가 되고, 다시 클릭할 시 평가가 수정됩니다.

Access 토큰을 요청 헤더에 담고, 평가 데이터를 위한 정보를 바디에 담아 POST 요청합니다.

### API 정보

```
POST /api/evaluation
Host: https://recommtoon.com
Authorization: Bearer ${ACCESS_TOKEN}
```

## 평가 수 조회

로그인 한 유저는 자신이 평가한 웹툰의 개수에 대한 정보를 조회합니다.

Access 토큰을 요청 헤더에 담아 GET 요청합니다.

### API 정보

```
GET /api/evaluation/count
Host: https://recommtoon.com
Authorization: Bearer ${ACCESS_TOKEN}
```

## 평가 카드 조회

로그인 한 유저는 자신이 이미 평가한 웹툰을 제외하고 다른 평가할 웹툰에 대해 조회합니다.

Access 토큰을 요청 헤더에 담아 GET 요청합니다.

### API 정보

```
GET /api/evaluation/card
Host: https://recommtoon.com
Authorization: Bearer ${ACCESS_TOKEN}
```

```
{
  "totalElements": 0,
  "totalPages": 0,
  "size": 0,
  "content": [
    ${content}
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "unpaged": true,
    "paged": true,
    "pageNumber": 0,
    "pageSize": 0
  },
  "empty": true
}
```
