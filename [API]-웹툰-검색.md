## 전체 웹툰 검색

페이지를 이용하는 모든 유저는 전체 웹툰을 검색할 수 있습니다.

검색어를 포함한 GET 요청 시 검색 결과를 반환합니다.

### API 정보

```
GET /api/webtoons
Host: https://recommtoon.com
```

```
{
  "titleId": "string",
  "imgSrc": "string"
}
```

#### Request

|Name|Type|Description|Required|
|--|--|--|--|
|searchParam|String|검색어|X|

## 친구의 웹툰 검색

이름, 나이, 성별을 조합하여 해당하는 유저들의 평가정보를 볼 수 있습니다.

각 조건을 포함한 GET 요청 시 평가 정보를 점수순으로 나열하여 조회합니다.

### API 정보

```
GET /api/webtoons/friends-webtoon
Host: https://recommtoon.com
```

```
{
  "titleId": "string",
  "imgSrc": "string",
  "avgRating": 0
}
```

#### Request

|Name|Type|Description|Required|
|--|--|--|--|
|name|String|이름|X|
|gender|String|성별|X|
|age|Integer|나이|X|

## MBTI 선호 웹툰

페이지의 홈에서는 각 MBTI별 선호 웹툰을 볼 수 있습니다.

각 MBTI를 담아 GET 요청 시 결과가 반환됩니다.

### API 정보

```
GET /api/mbti/favorite/{mbtiType}
Host: https://recommtoon.com
```

```
{
  "titleId": "string",
  "imgSrc": "string"
}
```

